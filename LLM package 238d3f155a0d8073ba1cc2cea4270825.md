# LLM package

## 📦 Package `skillz`

The `skillz` package provides intelligent utilities for **extracting** and **normalizing technical skills** from raw text (e.g., resumes or job descriptions) using a pluggable **LLM (Large Language Model)** client. It also estimates **proficiency levels** for recognized skills based on contextual evidence.

---

## Interfaces

### `type Processor`

```go
type Processor interface {
	ExtractAndNormalize(ctx context.Context, text string) ([]string, error)
	ExtractProficiencies(ctx context.Context, text string, knownSkills []string) (map[string]string, error)
}

```

Defines a high-level interface for extracting and normalizing skills, as well as estimating proficiencies.

---

### `type LLMClient`

```go
type LLMClient interface {
	CallLLM(ctx context.Context, prompt string) (string, error)
}

```

Abstracts interaction with any LLM backend (e.g., Gemini, OpenAI). All implementations must return raw model output from a text prompt.

---

## Structs

### `type LLMProcessor`

```go
type LLMProcessor struct {
	aliasMap  map[string]string
	caser     cases.Caser
	llmClient LLMClient
}

```

An LLM-based `Processor` that:

- Builds prompts to extract and interpret skills
- Sends them to the LLM
- Normalizes raw skill outputs using aliases and Unicode-safe title casing
- Validates and classifies proficiencies

### Constructor

```go
func NewLLMProcessor(aliasMap map[string]string, llmClient LLMClient) Processor

```

---

### `type GeminiLLMClient`

```go
type GeminiLLMClient struct {
	apiKey string
	url    string
	client *http.Client
}

```

Concrete implementation of `LLMClient` for Google Gemini. Sends requests to a custom Gemini API endpoint.

### Constructor

```go
func NewGeminiLLMClient(apiKey string, url string, client *http.Client) LLMClient

```

---

## Constants

| Constant | Description |
| --- | --- |
| `skillExtractionPrompt` | Structured prompt for extracting granular, resume-relevant technical skills |
| `proficiencyExtractionPrompt` | Prompt template for mapping each skill to `beginner`, `intermediate`, or `expert` |

---

## Public Methods

| Method | Receiver | Description |
| --- | --- | --- |
| `ExtractAndNormalize(ctx, text)` | `*LLMProcessor` | Extracts and normalizes granular skill names from unstructured text |
| `ExtractProficiencies(ctx, text, knownSkills)` | `*LLMProcessor` | Estimates skill proficiency levels for known skills in context |
| `CallLLM(ctx, prompt)` | `*GeminiLLMClient` | Sends prompt to Gemini API and returns the model’s raw string response |

---

## Private Helpers

| Method | Description |
| --- | --- |
| `normalize(rawSkills)` | Applies alias resolution and Unicode-safe title casing to deduplicate skills |
| `validateProficiencies(map)` | Ensures proficiencies are `beginner`, `intermediate`, or `expert`; defaults invalid ones |
| `stripCodeFences(string)` | Removes Markdown-style ``` code fences around JSON from LLM responses |

---

## Example Usage

```go
aliasMap := map[string]string{
    "golang": "Go",
    "js":     "JavaScript",
    "ts":     "TypeScript",
}

llmClient := NewGeminiLLMClient(
    "your-api-key",
    "https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent",
    &http.Client{},
)

processor := NewLLMProcessor(aliasMap, llmClient)

ctx := context.Background()
text := `Worked on scalable APIs in Golang and deployed via Docker. Optimized PostgreSQL queries. Used React.`

skills, err := processor.ExtractAndNormalize(ctx, text)
// Output: []string{"Go", "Docker", "PostgreSQL", "React"}

proficiencies, err := processor.ExtractProficiencies(ctx, text, skills)
// Output: map[string]string{"Go": "expert", "Docker": "intermediate", "PostgreSQL": "expert", "React": "intermediate"}

```

---

## Improvements from Implementation

✅ Enhanced prompts clarify what constitutes a valid skill

✅ `stripCodeFences` handles unexpected formatting from LLM

✅ Skills normalized using both alias maps and Unicode-safe casing

✅ LLM responses validated before parsing into JSON

✅ Invalid proficiencies gracefully downgraded to `beginner`

✅ Fully decoupled for testability and alternative LLM backends