# Gemini's File Search tool: chat with your own files

<a href="https://www.youtube.com/watch?v=DlVMMLmmTOA"><img src="https://i.ytimg.com/vi/DlVMMLmmTOA/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** File Search is a tool in the Gemini API that does the whole RAG setup for you. You upload your files, and it handles the splitting, the indexing and the search, then answers questions from your files with citations.

**Who it's for:** teams that want an AI to answer from their own documents (policies, manuals, contracts, notes) without building a search pipeline.

## Why it's different

| The old way | With File Search |
|---|---|
| Split documents into chunks yourself | Done for you |
| Create embeddings and a vector database | Done for you |
| Write the search step | Done for you |
| Add citations yourself | Answers come with citations |

## How it works, in three steps

1. Create a file store.
2. Upload your files to it.
3. Ask questions, and point the model at that store.

## Official links

- [File Search in the Gemini API](https://ai.google.dev/gemini-api/docs/file-search)
