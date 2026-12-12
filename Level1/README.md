# Level 1 — Language-Specific Prompt Engineering

Level 1 mein hum **existing Claude Code ya Codex ko Go-specific instructions dekar specialize karenge.** Koi MCP server, RAG, fine-tuning ya additional API nahi hogi.

## 1. Architecture

```text
         User Requirement
                 ↓
       Go-Specific Instructions
                 ↓
       Claude Code / Codex
                 ↓
          Code Generation
                 ↓
       Built-in Tools & Testing
                 ↓
            Final Code
```

## 2. Implementation

Dono coding agents persistent project-level instructions support karte hain.

| Coding agent | Configuration file |
|---|---|
| Claude Code | `CLAUDE.md` |
| Codex | `AGENTS.md` |

In files ko project root mein rakhne se coding agent automatically relevant instructions apne context mein include karta hai. [Claude](https://code.claude.com/docs/en/overview?_rsc=1w3nc\&utm_source=chatgpt.com)

```text
go-project/
├── CLAUDE.md
├── AGENTS.md
├── go.mod
├── main.go
└── internal/
```

## 3. Prompt engineering ke components

Ek comprehensive Go-specific prompt mein ye instruction categories hongi:

| Component | Instructions |
|---|---|
| Role definition | Senior Golang software engineer |
| Language fundamentals | Idiomatic Go, interfaces, structs, generics |
| Coding standards | Effective Go, naming conventions |
| Error handling | Error wrapping, propagation, recovery |
| Concurrency | Goroutines, channels, mutexes |
| Memory management | Allocations, escape analysis |
| Context management | Cancellation, deadlines, propagation |
| Architecture | Package boundaries, dependency management |
| Networking | HTTP, gRPC, TCP |
| Distributed systems | Idempotency, retries, consistency |
| Security | Input validation, secure dependencies |
| Testing | Table-driven tests, race testing, fuzzing |
| Performance | Benchmarking, profiling |
| Verification | Compile, test and correct |

## 4. Example Level 1 prompt

Same instructions `CLAUDE.md` aur `AGENTS.md` mein rakh sakte hain.

```markdown
# Go Engineering Agent

## Role
You are a senior Go software engineer specializing in
backend systems, concurrency, networking and performance.

## Engineering Rules
- Write idiomatic Go.
- Inspect go.mod before choosing APIs.
- Prefer composition over unnecessary abstractions.
- Avoid unnecessary dependencies.
- Handle and propagate errors explicitly.
- Preserve backward compatibility.

## Concurrency Rules
- Ensure every goroutine has a termination strategy.
- Propagate context cancellation.
- Avoid unsynchronized shared mutable state.
- Define channel ownership and closure responsibilities.
- Prevent deadlocks and goroutine leaks.

## Performance Rules
- Avoid unnecessary memory allocations.
- Consider synchronization contention.
- Benchmark before claiming performance improvements.
- Avoid premature optimization.

## Testing Rules
- Write table-driven tests where appropriate.
- Cover edge cases and failure scenarios.
- Test concurrent behavior.
- Never weaken existing tests to make code pass.

## Verification Workflow
1. Understand requirements.
2. Inspect existing implementation.
3. Identify affected components.
4. Implement changes.
5. Run go fmt.
6. Run go build ./...
7. Run go vet ./...
8. Run go test ./...
9. Run go test -race ./... when relevant.
10. Correct detected failures.
11. Report verification results and limitations.
```

Ye purely instructions hain. Commands execute karne ke liye agent apne existing terminal tools use karega.

## 5. Level 1 mein kitni specialization possible hai?

Prompt engineering ke andar bhi multiple approaches evaluate kar sakte hain.

| Sublevel | Technique | Description |
|---|---|---|
| L1.1 | Role prompting | Act as a senior Go engineer |
| L1.2 | Rule-based prompting | Explicit language-specific rules |
| L1.3 | Few-shot prompting | Correct and incorrect code examples |
| L1.4 | Negative constraints | Common Go antipatterns explicitly prohibit karna |
| L1.5 | Workflow prompting | Defined implementation and verification sequence |
| L1.6 | Domain-specific prompting | Concurrency, networking, distributed systems |
| L1.7 | Self-review prompting | Generated code ka structured review |
| L1.8 | Feedback-driven prompting | Existing compiler errors ke basis par correction |
| L1.9 | Optimized prompting | Benchmark results ke basis par prompt refinement |

## 6. Existing competitors and references

| Competitor / Resource | Relevance |
|---|---|
| Claude Code | Persistent engineering instructions |
| Codex | Repository-level instructions |
| Cursor Rules | Language-specific coding rules |
| Effective Go | Official engineering guidelines |
| Google Go Style Guide | Production coding practices |
| Uber Go Style Guide | Enterprise Go engineering standards |
| Awesome Cursor Rules | Community-generated coding prompts |
| cc-skills-golang | Specialized Go instructions and workflows; extends into Level 2 |

## 7. Improvement opportunities at Level 1

| Opportunity | Potential |
|---|---|
| Comprehensive Go-specific prompt | Low |
| Task-specific prompt templates | Medium |
| Concurrency-specific prompting | Medium |
| Distributed systems prompting | Medium |
| Token-efficient instruction design | Medium |
| Benchmark-driven prompt optimization | High research value |
| Identify instructions that negatively impact correctness | High research value |
| Cross-model prompt effectiveness comparison | High research value |

## 8. How we will measure improvement

Same underlying model aur same coding problems use karenge.

| Experiment | Configuration |
|---|---|
| E1 | Default Claude Code |
| E2 | Basic Go-specific role prompt |
| E3 | Detailed Go engineering rules |
| E4 | Rules + code examples |
| E5 | Rules + structured verification workflow |
| E6 | Optimized comprehensive prompt |

**Evaluation metrics:**

- Compilation success rate
- Hidden test pass rate
- Race conditions detected
- Goroutine leaks
- Code quality
- Token consumption
- Execution time
- Cost per successfully completed task
- Number of correction attempts

## 9. Development requirements

| Requirement | Level 1 |
|---|---|
| Programming required | No |
| MCP server | No |
| Vector database | No |
| RAG | No |
| GPU | No |
| Model training | No |
| Additional API | No |
| Prompt dataset | Yes, for systematic evaluation |
| Benchmarking | Yes |

## 10. Level 1 deliverables

```text
level-1-go-agent/
├── prompts/
│   ├── baseline.md
│   ├── role-based.md
│   ├── rule-based.md
│   ├── few-shot.md
│   ├── concurrency.md
│   ├── distributed-systems.md
│   └── optimized.md
├── integrations/
│   ├── CLAUDE.md
│   └── AGENTS.md
├── benchmarks/
├── evaluation/
└── results/
```

**Level 1 ka actual objective ek aur Go prompt banana nahi, balki scientifically identify karna hai ki existing LLM ko sirf instructions ke through kitna specialize kiya ja sakta hai.**

Ye hamara baseline hoga. Jab Level 2, RAG, MCP aur semantic analysis introduce karenge, tab accurately measure kar payenge ki additional infrastructure se kitna improvement hua versus sirf better prompting.

Abhi proposed prompt aur sublevels define kiye hain; inki effectiveness experimentally validate karna baaki hai.