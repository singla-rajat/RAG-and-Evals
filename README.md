# RAG — Interactive Simulators

Two browser-based simulators that show how Retrieval-Augmented Generation actually works: how documents get indexed into a vector store, and how a question retrieves against them.

**▶ Live site: https://singla-rajat.github.io/RAG-and-Evals/**

Everything runs in the browser. No API key, no server, no build step, no network calls.

---

## Why this exists

Most RAG explanations stop at a diagram. A diagram cannot show you what happens when you set the overlap to zero, or why a system answers a question its documents cannot support.

These simulators run real arithmetic — genuine cosine similarity, genuine keyword scoring — and expose the cost behind every control. Each one includes at least one failure case, because the failure is where the understanding shows.

---

## The two simulators

### 1. Chunking and Indexing
[Open](https://singla-rajat.github.io/RAG-and-Evals/chunking-simulator.html)

**1 · Pick a document → 2 · Set size, overlap and strategy → 3 · Run, then click any stage to inspect it**

This is the step that happens before anyone asks a question. A RAG system cannot search documents directly — they have to be split, embedded and stored first. Paste any document, choose a splitting strategy, set chunk size and overlap, and watch the text become rows in a vector store.

- Three strategies: fixed window, sentence-aware, structure-aware
- Overlap is drawn as duplicated text, with a live storage-overhead figure
- A broken-sentence counter that jumps from 0 to 3 the moment you switch to a fixed window
- The store row shown as three separate things: vector, text, and metadata
- **Show me a failure** — splits on a fixed word count and breaks three sentences in half

### 2. Query and Retrieval
[Open](https://singla-rajat.github.io/RAG-and-Evals/retrieval-simulator.html)

**1 · Type a question, or pick one below → 2 · Run → 3 · Click any of the eight stages to inspect it**

Ask a question and step through all eight stages, from raw query to grounded answer.

- The query is embedded and scored against every document, live
- True hybrid search — vector similarity and BM25 both run over the whole corpus, then merge by Reciprocal Rank Fusion. Ask `What is KYC?` and watch BM25 lift the right chunk from third place to first
- An IDF table showing why BM25 ranked things the way it did: the rarer a term is across the corpus, the more a match on it is worth
- Metadata filters you can toggle to watch the shortlist change
- The assembled prompt, colour-coded into system, context, and question
- **Show me a failure** — asks a question the nine documents cannot answer, and watches the system answer it anyway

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

Plain HTML, CSS, and JavaScript in three self-contained files. No framework, no dependencies beyond Google Fonts.

Embeddings use **feature hashing** — a real technique, but far cruder than a trained embedding model. It was chosen so the vector maths stays genuine and inspectable without an API key. Both simulators share the same `embed()` function, so the numbers are comparable across them.

Generation is templated, not a live model call, and is labelled as such wherever it appears.

## What this cannot show

1. **There is no LLM.** The final answer is the retrieved chunks stitched together, not written. Everything before it — embedding, search, ranking, filtering, building the prompt — is real.
2. **The embedding is a stand-in, not a trained model.** It is enough to show how the maths works and why the pipeline is shaped this way. It cannot show a real model's sense of meaning, so paraphrased questions do worse here than they would in production.

A demo that does not state its limits is not worth trusting.
