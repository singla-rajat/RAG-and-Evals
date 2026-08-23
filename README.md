# RAG and Evals — Interactive Simulators

Three browser-based simulators that show how Retrieval-Augmented Generation actually works: how documents get indexed, how a query retrieves against them, and how you measure whether any of it is working.

**▶ Live site: https://singla-rajat.github.io/RAG-and-Evals/**

Everything runs in the browser. No API key, no server, no build step, no network calls.

---

## Why this exists

Most RAG explanations stop at a diagram. A diagram cannot show you what happens when you set the overlap to zero, or why a system answers a question its documents cannot support.

These simulators run real arithmetic — genuine cosine similarity, genuine keyword scoring — and expose the cost behind every control. Each one includes at least one failure case, because the failure is where the understanding shows.

---

## The three simulators

### 1. Chunking and Indexing
[Open](https://singla-rajat.github.io/RAG-and-Evals/chunking-simulator.html)

Paste any document, choose a splitting strategy, set chunk size and overlap, and watch the text become rows in a vector store.

- Three strategies: fixed window, sentence-aware, structure-aware
- Overlap is drawn as duplicated text, with a live storage-overhead figure
- A broken-sentence counter that jumps from 0 to 3 the moment you switch to a fixed window
- The store row shown as three separate things: vector, text, and metadata

### 2. Query and Retrieval
[Open](https://singla-rajat.github.io/RAG-and-Evals/retrieval-simulator.html)

Ask a question and step through all eight stages, from raw query to grounded answer.

- The query is embedded and scored against every document, live
- Hybrid search blends keyword overlap with vector score and shows the rank shift
- Metadata filters you can toggle to watch the shortlist change
- The assembled prompt, colour-coded into system, context, and question

### 3. Evals
[Open](https://singla-rajat.github.io/RAG-and-Evals/evals-simulator.html)

Ten labelled test cases, five scored criteria, a pass mark, and a critical-failure gate.

- Two cases are unanswerable on purpose. With the threshold off, both get confidently answered.
- Half the rubric needs no model at all — retrieval scoring is arithmetic, and it is free
- Failure attribution names the stage that broke: indexing, retrieval, guardrail, or generation
- A regression view against a saved baseline shows what a fix quietly broke

---

## Four things that are easy to get wrong

These are the corrections that changed how I think about the pipeline. Each one is demonstrated in a simulator rather than asserted.

| The intuition | What actually happens |
|---|---|
| The query gets wrapped in a prompt, and the prompt fetches the chunks. | Retrieval runs first, and no LLM is involved in it. The query is embedded, cosine similarity picks the chunks, and only then are chunks, query, and system prompt assembled. That assembly is the **A** in RAG. |
| The vector store holds embeddings. | A row is three things. The vector is only the lookup key. The text is what reaches the LLM. The metadata is what filters run on. |
| "Give me my top ten tickets from last week" is a RAG query. | That is tool calling. "Last week" and "top ten" have no meaningful vector representation. RAG is for unstructured text where you do not know which document holds the answer. |
| Retrieval returns the relevant chunks. | Retrieval returns the top k chunks, relevant or not. Cosine similarity has no concept of "nothing here fits". Without a similarity threshold, the system answers questions the corpus cannot support. |

---

## How it is built

Plain HTML, CSS, and JavaScript in four self-contained files. No framework, no dependencies beyond Google Fonts.

Embeddings use **feature hashing** — a real technique, but far smaller and cruder than a transformer embedding model. It was chosen so the vector maths stays genuine and inspectable without an API key. All three simulators share the same `embed()` function, so numbers are comparable across them.

Generation is templated, not a live model call, and is labelled as such wherever it appears.

## What this cannot show

The evals simulator documents three limits of its own harness, and that section is the part worth reading:

1. **Groundedness cannot fail here.** The answer is stitched verbatim from retrieved chunks, so it is grounded by construction. Against a real LLM this is the criterion that catches invented figures.
2. **The hybrid slider does not show the real case for vector search.** A 24-dimension feature hash matches tokens, not meaning. A transformer embedding behaves the opposite way on paraphrases.
3. **Ten cases and nine documents** is enough to catch a regression, nowhere near enough to trust a pass rate.

A test suite that does not state its limits is not worth trusting.
