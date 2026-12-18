# Architecture Patterns: Companion Code

Runnable code for two Medium series by Daniel Stauffer:

- **AI Architecture Patterns**: the structural patterns of systems built around a probabilistic model.
- **Architecture in the Wild**: the pattern catalog for software systems that have to survive failure.

The code is small on purpose. It shows the pattern from the article and runs on your machine. It is not a framework.

## Layout

| Directory | Series | Parts |
|-----------|--------|-------|
| [`ai-architecture/`](ai-architecture/) | AI Architecture Patterns | `part-NN-<slug>/`, one folder per article |
| [`software-architecture/`](software-architecture/) | Architecture in the Wild | `part-NN-<slug>/`, one folder per article |

Only parts whose article says "runnable" get a folder. Articles marked "illustrative sketch" carry code in the article only. A runnable part has tests, and the tests pass on `main`.

## AI Architecture Patterns (`ai-architecture/`)

| Part | Article | Code |
|------|---------|------|
| 1 | [AI Systems Have Their Own Pattern Language](https://levelup.gitconnected.com/ai-systems-have-their-own-pattern-language-6862a5300172) | none (intro) |
| 2 | [Build Your Own RAG System: Architecture, Code, and What to Watch For](https://levelup.gitconnected.com/build-your-own-rag-system-architecture-code-and-what-to-watch-for-1d85c7f2ff1a) | [`part-02-retrieval-augmented-generation/`](ai-architecture/part-02-retrieval-augmented-generation/) |
| 3 to 23 | not yet published | added as each article publishes |
| 24 | not yet published | none (decision framework) |

## Architecture in the Wild (`software-architecture/`)

| Part | Article | Code |
|------|---------|------|
| 0 | [Software Architecture Patterns: The Canon Revisited, 30 Years On](https://medium.com/gitconnected/software-architecture-patterns-the-canon-revisited-30-years-on-01f894cb23a5) | none |
| 2 | Saga and Compensation | not yet published |
| 5 | Deadline Propagation | not yet published |
| 6 | Leases and Fencing Tokens | not yet published |
| 9 | Idempotency Fence | not yet published |
| 11 | Dual-Write Problem | not yet published |
| 16 | Circuit Breaker Hierarchy | not yet published |

Article links are added only when a part is published.

## Running the code

Each part is a standalone project with its own README. That README gives the run command, the pinned language and dependency versions, and the test command.

Typical Python part:

```
cd ai-architecture/part-02-retrieval-augmented-generation
pip install -e ".[dev]"
python -m pytest
```

Parts that call a model read `OPENAI_API_KEY` from the environment. Tests use mock components and run without a key. New AI parts also ship a stub or recorded-response mode so the example runs without one (Part 2 predates this rule: its example still needs a key). A stub run shows the harness works. It says nothing about how a real model behaves.

Never commit API keys.

## License

MIT. See [LICENSE](LICENSE).