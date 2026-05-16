# tarkon-book-intelligence-engine

The **Book Intelligence Engine** processes educational textbooks, syllabi, and reference materials to build structured curriculum knowledge, extract key concepts, and generate learning-aligned content.

---

## Responsibilities

- Ingest textbooks (PDF, EPUB, DOCX) and syllabi
- Extract chapter structure, concepts, definitions, examples, and exercises
- Map extracted content to curriculum topics and standards
- Generate semantic embeddings for content search and RAG
- Build curriculum topic trees aligned with `tarkon-knowledge-graph-engine`
- Generate summary notes, flashcards, and practice questions from chapters
- Integration with `tarkon-rag-engine` for curriculum-grounded QA

---

## Tech Stack

| Layer         | Technology                            |
|---------------|---------------------------------------|
| Language      | Python 3.12                           |
| Framework     | FastAPI                               |
| Parsing       | PyMuPDF, ebooklib, python-docx        |
| NLP           | spaCy, Transformers                   |
| Embeddings    | sentence-transformers                 |
| Vector Store  | Qdrant (via tarkon-rag-engine)        |
| LLM           | LiteLLM (content generation)          |
| Async Jobs    | Celery + Redis                        |
| Testing       | pytest                                |

---

## Project Structure

```
src/
  __init__.py
  api.py
  config.py
  ingestors/
    __init__.py
    pdf_ingestor.py
    epub_ingestor.py
    docx_ingestor.py
    syllabus_ingestor.py
  extractors/
    __init__.py
    chapter_extractor.py
    concept_extractor.py
    exercise_extractor.py
    definition_extractor.py
  generators/
    __init__.py
    summary_generator.py
    flashcard_generator.py
    question_generator.py
  embeddings/
    __init__.py
    embedder.py
    indexer.py
  models/
    __init__.py
    book.py
    chapter.py
    concept.py
    exercise.py
  workers/
    __init__.py
    celery_app.py
    tasks.py
  utils/
    __init__.py
tests/
  test_chapter_extractor.py
  test_concept_extractor.py
  test_generators.py
docs/
Dockerfile
```

---

## Quick Start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn src.api:app --reload --port 9019
```

---

## License

MIT
