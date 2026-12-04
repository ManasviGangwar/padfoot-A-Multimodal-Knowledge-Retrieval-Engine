# padfoot-A-Multimodal-Knowledge-Retrieval-Engine
# Padfoot: Contextual Multimodal Documentation Assistant

A context-aware, multimodal Retrieval-Augmented Generation (RAG) system designed for technical documentation and institutional knowledge bases.

Padfoot goes beyond conventional text-only RAG systems by connecting written documentation with embedded screenshots, diagrams, and sequential UI workflows. It retrieves relevant documentation, identifies associated visual context, and uses multimodal reasoning to generate contextually grounded responses.

Initially developed for the **IIT Kanpur Computer Centre's legacy documentation repository**, Padfoot follows an augmentation-over-replacement philosophy: introducing modern AI capabilities without compromising the speed, security, and cacheability of the existing static-first web architecture.

---

## 1. System Overview

Technical documentation is inherently multimodal. Procedural guides, server configurations, and software troubleshooting instructions frequently depend on visual aids such as screenshots, error dialogues, UI workflows, and architectural diagrams.

Traditional text-only RAG systems struggle with this.

A retrieved instruction such as "Click the Advanced Settings gear" is incomplete without the corresponding screenshot showing where that gear is located. Similarly, conventional Vision-Language systems operating on isolated images lack the broader semantic context of the surrounding documentation.

**Padfoot bridges this gap through text-grounded multimodal retrieval.**

Instead of retrieving isolated paragraphs or screenshots, it identifies relevant documentation first and subsequently retrieves the visual assets associated with those specific sections.

### Core Capabilities

- **Text-Grounded Multimodal Retrieval:** Uses documentation text as the primary semantic anchor before aggregating associated visual context.
- **Sequential Workflow Awareness:** Groups multiple screenshots to understand procedural transitions and changing UI states.
- **OCR-Augmented Semantic Reranking:** Combines semantic image similarity with OCR-based textual matching to improve screenshot relevance.
- **Local, Privacy-Preserving Synthesis:** Performs multimodal reasoning locally using Qwen2.5-VL through Ollama.
- **Situational UI Awareness:** Captures the user's current documentation page and prioritizes relevant contextual information during retrieval.
- **Graceful Inference Fallback:** Switches to Gemini 2.5 Flash when local multimodal inference fails, times out, or relevant images are unavailable.

---

## 2. System Architecture

Padfoot implements a decoupled retrieval architecture combining semantic text search, visual retrieval, contextual reranking, and multimodal inference.

### End-to-End Retrieval Pipeline

```text
[User Query & State]
        |
        |--> Captures current HTML filename via widget.js
        |
        v
[Hybrid Text Retrieval] (Primary Signal)
        |
        |--> Embeds query via all-MiniLM-L6-v2
        |--> Local Boost: Queries ChromaDB specifically for current page
        |--> Global Search: Retrieves supplementary context
        |
        v
[Page Context Identification]
        |
        |--> Extracts unique source pages from retrieved text chunks
        |
        v
[Image Candidate Retrieval] (Secondary Signal)
        |
        |--> Embeds query via SigLIP (google/siglip-base-patch16-224)
        |--> Retrieves top 15 candidate screenshots from image_embeddings
        |
        v
[Contextual Grouping & Reranking]
        |
        |--> Calculates OCR Overlap (query terms vs. extracted image text)
        |--> Applies Page-Match Bonus (prioritizes images from identified text pages)
        |--> Sorts by composite score:
        |       Distance - (OCR_Overlap * 0.12) - Page_Match_Bonus
        |
        v
[Multimodal Assembly]
        |
        |--> Resizes top images to 384x384 and applies JPEG compression
        |--> Aggregates sequential OCR text blocks
        |--> Compiles final prompt:
        |       Text Chunks + OCR Data + Multiple Images
        |
        v
[Inference Routing]
        |
        |--> [SUCCESS]
        |       |
        |       v
        |   Ollama (Qwen2.5-VL 3B)
        |       |
        |       v
        |   Multi-image contextual reasoning
        |
        |
        |--> [FAILURE / TIMEOUT / NO IMAGES]
                |
                v
            Gemini 2.5 Flash
                |
                v
            Text-only RAG fallback
```

---

## 3. Contextual Multimodal Reasoning

### 3.1 Text-Grounded Retrieval Strategy

The central architectural principle behind Padfoot is:

**Retrieve workflows, not isolated screenshots.**

Image embeddings such as SigLIP are effective at identifying visually similar images, but visual similarity alone cannot establish whether a screenshot explains a specific technical issue.

For example, a query about an SSH authentication error might retrieve several login-related screenshots. However, only the screenshot belonging to the relevant troubleshooting procedure provides useful context.

Padfoot therefore treats text retrieval as the dominant signal.

The retrieval process:

1. Queries the MiniLM text index to identify relevant documentation.
2. Extracts the source pages associated with retrieved text chunks.
3. Uses these pages to guide subsequent image retrieval.
4. Prioritizes screenshots belonging to the identified documentation pages.

This establishes a relationship between semantic context and visual evidence, reducing the likelihood of retrieving unrelated screenshots.

### 3.2 Sequential Multi-Image Reasoning

A single screenshot is rarely sufficient to explain a technical procedure.

Padfoot aggregates a contextual cluster of screenshots (up to `MAX_IMAGES_TO_VLM`) associated with the retrieved documentation.

These images are passed together to Qwen2.5-VL, allowing the model to:

- Examine multiple UI states simultaneously.
- Understand transitions between procedural steps.
- Associate written instructions with their corresponding screenshots.
- Generate explanations using both textual and visual evidence.

### 3.3 OCR-Augmented Image Reranking

Dense image embeddings are useful for semantic similarity but can struggle with exact technical terminology.

For example, a user searching for "IP Configuration" might be referring to a screenshot containing a network configuration panel without that exact phrase appearing in its visual description.

Padfoot addresses this terminology gap using EasyOCR during the ingestion phase.

During retrieval, the `rerank_and_group_images` function evaluates:

- OCR overlap between query terms and extracted image text.
- Documentation page association between retrieved text and candidate images.
- Semantic similarity from SigLIP image embeddings.

The resulting composite score is:

```text
Score = Distance
        - (OCR_Overlap * 0.12)
        - Page_Match_Bonus
```

This combines semantic visual similarity with explicit textual evidence to improve image selection.

---

## 4. Local VLM Deployment: Ollama & Qwen2.5-VL

Padfoot prioritizes local multimodal inference through Ollama and Qwen2.5-VL.

Hugging Face hosted inference was intentionally abandoned due to provider instability, latency variability, and the requirement for on-premise execution in institutional environments.

### 4.1 Hardware Constraints

Local multimodal inference is memory-intensive. Padfoot is optimized for consumer-grade hardware, specifically targeting NVIDIA RTX 3050 GPUs with 4GB/6GB VRAM.

To improve inference reliability and minimize Out-Of-Memory (OOM) failures, the system implements a payload optimization pipeline.

### 4.2 Memory Optimization

| Optimization | Implementation |
|---|---|
| Image Resizing | `img.thumbnail((384, 384), Image.LANCZOS)` |
| JPEG Compression | Quality 75 |
| Context Window | `num_ctx: 1024` |
| Maximum Output | `num_predict: 128` |
| GPU Allocation | `num_gpu: 15` |
| Inference Timeout | 180 seconds |

**Image Resizing:** Preserves aspect ratios while reducing the tensor dimensions processed by the vision encoder.

**JPEG Compression:** Reduces the size of image payloads transmitted to the Ollama API.

**VRAM Management:** Restricts context and output token limits to reduce memory consumption during inference.

### 4.3 Fallback Engineering

Local inference on shared infrastructure can encounter resource contention, queuing, or timeouts.

Padfoot wraps Ollama invocation in an `asyncio.wait_for` block with a 180-second `LLM_TIMEOUT`.

If local multimodal inference fails, exceeds the timeout, or no relevant images are retrieved, the system gracefully falls back to a text-only RAG pipeline powered by Gemini 2.5 Flash.

This ensures that the assistant remains functional even when local multimodal inference is unavailable.

---

## 5. Frontend Architecture: Non-Invasive Augmentation

Padfoot adopts a static-first, zero-framework frontend architecture.

The IITK documentation repository consists of hundreds of legacy HTML pages. Rebuilding the entire repository using React or Next.js would introduce unnecessary complexity, potentially break existing URLs, and require extensive infrastructure changes.

Instead, Padfoot augments the existing documentation without replacing its underlying architecture.

### 5.1 Automated Widget Injection

A lightweight Python utility (`inject_widget.py`) iterates through the static `HTML/` directory and injects the required JavaScript and CSS references.

The original documentation markup remains intact.

### 5.2 Situational UI Awareness

The vanilla JavaScript frontend (`widget.js`) captures the user's current documentation path using:

```javascript
window.location.pathname
```

This information is passed to the backend as `source_page`, allowing the retrieval engine to prioritize information from the currently active documentation page.

### 5.3 Native Multimodal Display

When the backend returns an `images_used` array, the frontend dynamically renders:

- A horizontal gallery of relevant screenshots.
- Rounded image thumbnails.
- A custom CSS modal for full-size image viewing.

The result is a lightweight AI assistant integrated directly into the existing documentation interface.

---

## 6. Performance, Logging & Operational Telemetry

Padfoot incorporates structured logging to expose the internal decisions made throughout the retrieval and inference pipeline.

### Operational Logging

```text
[INFO] Padfoot: [TEXT RETRIEVAL] Retrieved 4 chunks from pages:
       ['Abaqus2019.html', 'Abaqus.html']

[INFO] Padfoot:   -> Selected: next.png
       | Score: 1.1502 | Page Match: True

[INFO] Padfoot:   -> Selected: abaqus-1.png
       | Score: 1.4210 | Page Match: True

[INFO] Padfoot: [IMAGE GROUPING]
       Grouped 2 associated screenshots.

[INFO] Padfoot: [MULTIMODAL ROUTE]
       Initiating text-grounded multimodal reasoning.

[INFO] Padfoot: [OLLAMA]
       Sending 2 images to qwen2.5vl:3b

[INFO] Padfoot: [OLLAMA]
       Vision response received
```

These logs provide visibility into:

1. Which documentation pages anchor the text retrieval process.
2. How OCR and page-match modifiers influence image selection.
3. How many screenshots are grouped for multimodal reasoning.
4. Whether local VLM inference completes successfully.
5. Whether the system activates the Gemini fallback.

This makes the retrieval pipeline easier to inspect, debug, and optimize.

---

## 7. Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Text Embeddings | Sentence Transformers, all-MiniLM-L6-v2 |
| Vector Database | ChromaDB |
| Image Embeddings | SigLIP |
| OCR | EasyOCR |
| Local Vision-Language Model | Qwen2.5-VL 3B |
| Local Inference Runtime | Ollama |
| Cloud Fallback | Gemini 2.5 Flash |
| Frontend | Vanilla JavaScript, HTML, CSS |
| Image Processing | Pillow |
| Asynchronous Execution | asyncio |

---

## 8. Repository Structure

```text
Padfoot/
|
|-- HTML/
|   |-- widget.js              # Frontend logic and API communication
|   |-- widget.css             # Floating assistant UI styles
|   |-- inject_widget.py       # Automated widget injection
|   |-- *.html                 # Legacy documentation pages
|
|-- chroma_db/                 # Persistent vector storage
|
|-- app.py                     # FastAPI backend and retrieval orchestrator
|-- ingest.py                  # HTML parsing, chunking and text embeddings
|-- ingest_images.py           # OCR extraction and image embeddings
|-- requirements.txt           # Python dependencies
|-- .env                       # Environment variables and API credentials
```

---

## 9. Traditional RAG vs. Padfoot

| Traditional Text-Only RAG | Padfoot |
|---|---|
| Retrieves isolated text paragraphs | Retrieves text-grounded procedural context |
| Ignores embedded screenshots | Connects written instructions with relevant screenshots |
| Treats images independently | Groups screenshots using documentation context |
| Limited to textual reasoning | Supports reasoning across multiple images |
| Cannot reliably explain visual UI states | Uses visual evidence to explain procedural workflows |
| Often loses relationships between instructions and visual assets | Preserves associations between documentation pages and screenshots |

The central distinction is that Padfoot does not simply add image retrieval to a conventional RAG system. It uses relationships between documentation, screenshots, and procedural sequences to construct a more complete retrieval context.

This architecture is particularly relevant to institutional IT support, employee onboarding, technical documentation, and complex software troubleshooting.

---

## 10. Future Roadmap

Padfoot is an evolving systems engineering project. Planned improvements include:

- [ ] **Server-Sent Events (SSE) Streaming:** Implement real-time token streaming from the Ollama backend to reduce perceived Time-To-First-Token (TTFT) latency.
- [ ] **Semantic Retrieval Caching:** Integrate Redis to cache high-confidence embeddings and LLM responses, avoiding repeated inference for common queries.
- [ ] **Conversational State Persistence:** Introduce session IDs and conversation-history buffers to support persistent interactions.
- [ ] **Advanced Workflow Graph Traversal:** Represent the HTML hyperlink structure as a directed graph, allowing retrieval of related pages through Next Page and Previous Page links.
- [ ] **Asynchronous Multimodal Batching:** Improve concurrent visual query processing on shared GPU infrastructure.
- [ ] **Agentic Orchestration:** Enable specialized operations, such as querying server-status APIs, when documentation context indicates a potential infrastructure issue.

---

## 11. Project Philosophy

Padfoot is built around a simple principle:

**Technical knowledge should be retrieved in the context in which it was originally documented.**

By connecting semantic retrieval, visual evidence, procedural sequences, and local multimodal reasoning, Padfoot aims to make institutional knowledge more accessible without requiring institutions to abandon their existing infrastructure.
