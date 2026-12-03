# Research Assistant and Agent Workflow Experiments

A learning repository exploring document retrieval and tool-using research assistants, alongside a roadmap from basic LLM calls to agent orchestration.

## What is implemented

- `RA_langchain/main.py`: loads PDFs, splits them into chunks, builds a vector store, and retrieves relevant passages for a query.
- `RA_langchain/rag/`: document loading, chunking, embedding, vector-store, and retrieval components.
- `RA_langchain/agent.py` and `tools/`: a draft LangChain research-agent integration.
- `complete_agentic_ai_learning_workflow.md`: learning roadmap; its stages are goals, not a list of completed features.
- `autonomus_company_RA/`: a work-in-progress scaffold, with several empty configuration and setup files.

## Current limitations

The terminal query loop sends the `messages` field, prints the final response content, skips blank input, and accepts `exit` regardless of case or surrounding whitespace. EOF and Ctrl+C at the input prompt also exit cleanly. Each query is independent; conversation memory is not implemented.

A complete agent-runtime dependency specification and end-to-end retrieval/model verification are still needed. API-backed components require separately configured credentials and may incur provider charges. The offline tests below verify terminal-loop behavior and retrieval wiring with test doubles; they do not establish that the full research assistant is ready to run.

Keep local credentials in environment variables or an ignored `.env` file. Do not add credentials to source code or notebooks.

## Document paths

Both research entry points call `load_documents()` to locate the bundled `RA_langchain/knowledge/` directory relative to the loader file, independent of the terminal’s current directory. For a custom location, call `load_documents(path)`; explicit relative paths remain relative to the caller’s working directory. The loader reads top-level `.pdf` files case-insensitively in deterministic sorted order and preserves page metadata while labeling each source with its filename.

Missing directories, paths that are files, directories without PDFs, and PDFs yielding no pages raise clear errors before the embedding/vector-store steps. The optional integration suite verifies parsing an original text-PDF fixture; the bundled research PDFs and complete model pipeline still need end-to-end verification.

## Offline regression tests

GitHub Actions runs the dependency-free suite and compiles the Python sources on pushes to `main`, pull requests, and manual dispatch. The job uses read-only repository permissions and does not persist checkout credentials. The optional integration suite below is not run in CI.

From the repository root, run:

```sh
python -m unittest discover -s tests -v
```

The seventeen tests use fake agents/retrievers and a fake PDF parser and Python’s standard library, with no API keys, network requests, model downloads, or LangChain installation. They cover the request schema, displayed answers, multiple independent queries, blank input, exit variants, and terminal closure. Framework and retrieval imports are deferred until `build_agent()` is called so the terminal loop can be tested independently. Retrieval tests also check import safety, top-five configuration, source/page formatting, missing metadata, empty results, and blank-query handling. Loader tests cover default paths from another working directory, custom directories, case-insensitive extension matching, file ordering, metadata, and invalid/empty input. The LangChain tool decorator and PDF parser are replaced with test doubles; framework schema validation and actual PDF/vector search are not covered.

Retrieval modules define factories without executing example queries at import time. The research tool trims surrounding whitespace and returns a prompt for blank queries without invoking embeddings or search. Call `create_retriever(vector_store)` and `create_research_tool(retriever)` with initialized dependencies before searching.

## Real offline integration checks

A separate optional suite uses the actual `PyPDFLoader`/pypdf parser, FAISS CPU index, LangChain retriever, and tool decorator. Two checks generate an original one-page text PDF, verify extracted text and source/page metadata, and pass that evidence through the real tool wrapper with a local fake retriever. Three additional checks build a real FAISS index with deterministic numeric vectors, verify query-dependent distance ordering and the five-result limit, handle a corpus smaller than five documents, and preserve source/page labels through the tool wrapper.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-integration.txt
python -m pip check
LANGSMITH_TRACING=false LANGCHAIN_TRACING_V2=false python -m unittest discover -s tests/integration -v
```

Validated on Python 3.13 with the direct dependency versions pinned in `requirements-integration.txt`. Transitive dependencies are resolved by pip; this is not a complete environment lock or the full assistant runtime. Package installation requires network access; the five tests themselves need no credentials, learned embedding models, or API calls and reject socket connections during test execution. On Windows, activate `.venv\Scripts\activate` and set the two tracing environment variables to `false` before running the Python test command.

The default `tests/` discovery above deliberately remains dependency-free; run the integration command separately. The vector tests use explicit numeric coordinates so expected nearest neighbors are known. They validate index/retriever wiring, not semantic relevance or embedding quality. These checks do not validate arbitrary scanned PDFs/OCR, the bundled research corpus, or model-generated answers.

## Next milestones

1. Validate the complete agent setup, including chunking and the runtime dependency environment.
2. Document and pin a verified dependency environment.
3. Add a small retrieval evaluation set and cite source passages in responses.
4. Separate completed examples from planned orchestration experiments.
