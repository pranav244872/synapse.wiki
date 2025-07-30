# High Level Architecture

API is built using Gin, a Go web framework. Key components:

- Handlers take HTTP requests, interact with the database, call token logic or business transactions, and send responses
- Middleware runs before handlers to perform cross-cutting logic (e.g. authentication) {what about in some cases where authentication is not required?}
- A server ties it all together: sets up the router, middleware, handlers, and starts the HTTP server

### auth_handler.go - Login User Flow

```go
type loginUserRequest struct {
    Email    string `json:"email" binding:"required,email"`
    Password string `json:"password" binding:"required,min=6"`
}

type loginUserResponse struct {
    Token string `json:"token"`
}
```

- Defines the expected JSON input and output structures
- binding:”…” tells Gin to validate input automatically

```go
func (server *Server) loginUser(ctx *gin.Context) {
    var req loginUserRequest
    if err := ctx.ShouldBindJSON(&req); err != nil {
        ctx.JSON(http.StatusBadRequest, errorResponse(err))
        return
    }
    // Validate input automatically and return 400 if invalid
```

- ctx.ShouldBindJSON(&req) populates req from incoming JSON and runs validation

```go
    user, err := server.store.GetUserByEmail(ctx, req.Email)
    if err != nil {
        if err == sql.ErrNoRows {
            ctx.JSON(http.StatusNotFound, errorResponse(err))
        } else {
            ctx.JSON(http.StatusInternalServerError, errorResponse(err))
        }
        return
    }
```

- Looks up user by email; handles “not found” vs internal errors

```go
    err = util.CheckPasswordHash(req.Password, user.PasswordHash)
    if err != nil {
        ctx.JSON(http.StatusUnauthorized, errorResponse(err))
        return
    }
```

- Verifies password; returns 401 if wrong

```go
    token, err := server.tokenMaker.CreateToken(user.ID, user.Role, server.config.AccessTokenDuration)
    if err != nil {
        ctx.JSON(http.StatusInternalServerError, errorResponse(err))
        return
    }
    rsp := loginUserResponse{Token: token}
    ctx.JSON(http.StatusOK, rsp)
}
```

- Creates a JWT token and returns it in the response body.

### invitation_handler.go - Invitation Flows

1. createInvitation(Protected Route)
    
    ```go
    type createInvitationRequest struct {
        Email string       `json:"email" binding:"required,email"`
        Role  db.UserRole  `json:"role" binding:"required,oneof=manager engineer"`
    }
    func (server *Server) createInvitation(ctx *gin.Context) {
        var req createInvitationRequest
        if err := ctx.ShouldBindJSON(&req); err != nil {
            ctx.JSON(http.StatusBadRequest, errorResponse(err))
            return
        }
        authPayload, err := getAuthorizationPayload(ctx)
        if err != nil {
            ctx.JSON(http.StatusUnauthorized, errorResponse(err))
            return
        }
        inviterID := int64(authPayload["user_id"].(float64))
        arg := db.CreateInvitationTxParams{...}
        result, err := server.store.CreateInvitationTx(ctx, arg)
        if err != nil {
            ctx.JSON(http.StatusInternalServerError, errorResponse(err))
            return
        }
        ctx.JSON(http.StatusOK, result.Invitation)
    }
    ```
    
    - Validates request body and extracts user_id from JWT payload (via middleware)
    - Calls a transactional DB operation to create an invitation
    - Returns the created Invitation
2. acceptInvitation (Public Route)
    
    ```go
    type acceptInvitationRequest struct { Token, Name, Password, ResumeText string ... }
    type acceptInvitationResponse struct {
        User  db.User `json:"user"`
        Token string  `json:"token"`
    }
    func (server *Server) acceptInvitation(ctx *gin.Context) {
        var req acceptInvitationRequest
        if err := ctx.ShouldBindJSON(&req); err != nil {
            ctx.JSON(http.StatusBadRequest, errorResponse(err))
            return
        }
        invitation, err := server.store.GetInvitationByToken(ctx, req.Token)
        if err != nil {
            // handle not found or internal
            return
        }
        if invitation.Status != "pending" || time.Now().After(invitation.ExpiresAt.Time) {
            ctx.JSON(http.StatusBadRequest, gin.H{"error": "invitation invalid or expired"})
            return
        }
        hashedPassword, err := util.HashPassword(req.Password)
        if err != nil {
            ctx.JSON(http.StatusInternalServerError, errorResponse(err))
            return
        }
        normalizedSkills, err := server.skillzProcessor.ExtractAndNormalize(ctx, req.ResumeText)
        // optional proficiency extraction
        onboardParams := db.OnboardNewUserTxParams{...}
        onboardResult, err := server.store.OnboardNewUserWithSkills(ctx, onboardParams)
        if err != nil {
            ctx.JSON(http.StatusInternalServerError, errorResponse(err))
            return
        }
        server.store.UpdateInvitationStatus(...)
        token, err := server.tokenMaker.CreateToken(onboardResult.User.ID, onboardResult.User.Role, server.config.AccessTokenDuration)
        if err != nil {
            ctx.JSON(http.StatusInternalServerError, errorResponse(err))
            return
        }
        rsp := acceptInvitationResponse{User: onboardResult.User, Token: token}
        ctx.JSON(http.StatusOK, rsp)
    }
    ```
    
    - Validates invite token and expiration
    - Hashes password, extracts skills and proficiencies from resume text
    - Onboards user with skills in a transaction
    - Marks Invitation as accepted
    - Issues JWT token and returns user + token
    

### middleware.go - Authentication Middleware

```go
const (
    authorizationHeaderKey  = "authorization"
    authorizationTypeBearer = "bearer"
    authorizationPayloadKey = "authorization_payload"
)

```

- Constants define how to parse the authorization header and where to store the payload data

```go
func authMiddleware(tokenMaker *token.JWTMaker) gin.HandlerFunc {
    return func(ctx *gin.Context) {
        authorizationHeader := ctx.GetHeader(authorizationHeaderKey)
        if len(authorizationHeader) == 0 {
            ctx.AbortWithStatusJSON(http.StatusUnauthorized, errorResponse(errors.New("header missing")))
            return
        }
        fields := strings.Fields(authorizationHeader)
        if len(fields) < 2 {
            ...
        }
        authType := strings.ToLower(fields[0])
        if authType != authorizationTypeBearer {
            ...
        }
        accessToken := fields[1]
        payload, err := tokenMaker.VerifyToken(accessToken)
        if err != nil {
            ctx.AbortWithStatusJSON(http.StatusUnauthorized, errorResponse(err))
            return
        }
        ctx.Set(authorizationPayloadKey, payload)
        ctx.Next()
    }
}

```

- Extracts the authorization header
- Checks format: must be “Bearer <token>”
- Verifies the token using JWTMaker
- Stores the claims in Gin context, then calls the next Handler with ctx.Next()

```go
func getAuthorizationPayload(ctx *gin.Context) (jwt.MapClaims, error) {
    payload, exists := ctx.Get(authorizationPayloadKey)
    if !exists {
        return nil, errors.New("authorization payload not found")
    }
    claims, ok := payload.(jwt.MapClaims)
    if !ok {
        return nil, errors.New("invalid payload type")
    }
    return claims, nil
}
```

- Convenient function for handlers to extract user claims that authMiddleware stored

### server.go - Wiring It all together

```go
type Server struct {
    config          config.Config
    store           db.Store
    tokenMaker      *token.JWTMaker
    skillzProcessor skillz.Processor
    router          *gin.Engine
}

```

- Holds all the dependencies: configuration, data store, token maker, skill extraction engine; and the HTTP router

```go
func NewServer(config config.Config, store db.Store, skillzProcessor skillz.Processor) (*Server, error) {
    tokenMaker, err := token.NewJWTMaker(config.TokenSymmetricKey)
    if err != nil {
        return nil, fmt.Errorf("cannot create token maker: %w", err)
    }
    server := &Server{
        config:          config,
        store:           store,
        tokenMaker:      tokenMaker,
        skillzProcessor: skillzProcessor,
    }
    server.setupRouter()
    return server, nil
}

```

- Creates a Server instance and initializes the JWTMaker.
- Calls setupRouter() to configure all routes and middleware

```go
func (server *Server) setupRouter() {
    router := gin.Default()
    apiV1 := router.Group("/api/v1")
    apiV1.POST("/auth/login", server.loginUser)
    apiV1.POST("/invitations/accept", server.acceptInvitation)
    authRoutes := apiV1.Group("/").Use(authMiddleware(server.tokenMaker))
    authRoutes.POST("/invitations", server.createInvitation)
    server.router = router
}

```

- gin.Default() returns a router with logging and recovery middleware pre-configured
- Sets up:
    - Public routes: login, accept invitation
    - Protected routes: groups that runs authMiddleware first, then createInvitation

```go
func (server *Server) Start(address string) error {
    return server.router.Run(address)
}

```

- Starts the HTTP server on the given address (eg: :8080)

```go
func errorResponse(err error) gin.H {
    return gin.H{"error": err.Error()}
}
```

- Helper to standardize error output in JSON