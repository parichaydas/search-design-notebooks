# Qdrant Search Design Series

Three Google Colab notebooks on the decisions that come before tuning search in [Qdrant](https://qdrant.tech): which embedding model to use, how to split documents, and how to filter. Each one takes a page of the [Qdrant documentation](https://qdrant.tech/documentation/) and tests its advice on public data.

| # | Notebook | Description | Link |
|---|---|---|---|
| 1 | **Choose an Embedding Model** | Compares five models on the same labeled questions, on other languages, and on speed and storage, then adds the winner to a live collection. | [Open in Colab](https://bit.ly/4k5YZpB) |
| 2 | **Chunking** | Runs seven text splitters over the same articles with an equal text budget and checks which ones keep the answer in one piece. | [Open in Colab](https://bit.ly/4BVxy7O) |
| 3 | **Vector Search Filtering** | Shows how a filtered search can silently miss good results in a real product catalog, then fixes it. | [Open in Colab](https://bit.ly/4h0oA0S) |

## How to run

1. Open a notebook from the table.
2. Choose **Runtime > Run all**. The default CPU runtime is enough.

You need a Google account to run cells in Colab. You don't need a Qdrant account, an API key or Docker, because each notebook downloads Qdrant and runs it inside the Colab runtime. Allow several minutes for each run.

## Versions and data

- Qdrant server 1.21.0, `qdrant-client` 1.21.0, `fastembed` 0.10.0
- Datasets: [SciFact](https://huggingface.co/datasets/BeIR/scifact), [XQuAD](https://huggingface.co/datasets/google/xquad), [SQuAD](https://huggingface.co/datasets/rajpurkar/squad) and [WANDS with embeddings](https://huggingface.co/datasets/Qdrant/wands-polaris-embed-base-en-v1-embeddings). Check each dataset's license before reusing it.
