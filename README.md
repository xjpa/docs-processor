pipeline to prep PDF for RAG

plan

1. get doc input
2. ingest doc, save one .txt per pdf
3. data processing 
4. consolidate text related to one clai: add clear document boundaries
5. clean text: normalize spaces/tabs, reduce blank lines, save cleaned text
6. pipeline orchestrator (paths, run processing, consolidator, cleaner, output)