# padfoot-A-Multimodal-Knowledge-Retrieval-Engine
🐾 Padfoot
Contextual Multimodal Documentation Assistant

Retrieve workflows, not just paragraphs.

Padfoot is a context-aware, multimodal Retrieval-Augmented Generation (RAG) assistant designed for technical documentation and institutional knowledge bases. It goes beyond conventional text-only RAG by understanding the relationships between written instructions, procedural workflows, UI screenshots, and architectural diagrams.

Built initially for the IIT Kanpur Computer Centre's legacy documentation repository, Padfoot introduces intelligent assistance directly into existing static HTML documentation without requiring a complete frontend rewrite.

Its core philosophy is augmentation over replacement: bringing modern AI capabilities to legacy documentation while preserving the performance, security, and cacheability of static-first web architecture.

✨ Key Features
Text-Grounded Multimodal Retrieval: Uses documentation text as the primary semantic anchor before retrieving associated screenshots and diagrams.
Sequential Workflow Awareness: Analyzes multiple related screenshots together to understand UI transitions and multi-step procedures.
OCR-Augmented Image Reranking: Combines SigLIP image embeddings with EasyOCR text extraction to improve visual retrieval relevance.
Page-Aware Retrieval: Prioritizes content and visual assets belonging to the currently active documentation page.
Local Vision-Language Inference: Uses Qwen2.5-VL through Ollama for privacy-preserving multimodal reasoning.
Intelligent Fallback Routing: Falls back to Gemini 2.5 Flash for text-only RAG when local multimodal inference is unavailable.
Non-Invasive Frontend Integration: Injects a lightweight floating assistant into existing static HTML pages without rebuilding the documentation website.
🏗️ System Architecture

Padfoot implements a decoupled retrieval pipeline consisting of two interconnected streams: text retrieval and visual retrieval.

The text stream establishes semantic context, while the visual stream retrieves and reranks screenshots associated with the identified documentation pages.

Retrieval and Reasoning Pipeline
mermaid
flowchart TD
    A["User Query + Current Page Context"] --> B["Hybrid Text Retrieval"]

    B --> C["MiniLM Query Embedding"]
    C --> D["ChromaDB Retrieval"]

    D --> E["Page Context Identification"]
    E --> F["Extract Relevant Source Pages"]

    A --> G["Image Query Embedding"]
    G --> H["SigLIP Image Retrieval"]

    F --> I["Contextual Image Reranking"]
    H --> I

    I --> J["OCR Overlap + Page Matching"]
    J --> K["Multimodal Context Assembly"]

    E --> K

    K --> L["Text Chunks + OCR + Screenshots"]

    L --> M{"Local VLM Available?"}

    M -->|Yes| N["Ollama + Qwen2.5-VL"]
    M -->|No / Timeout / No Images| O["Gemini 2.5 Flash"]

    N --> P["Contextual Answer"]
    O --> P

    P --> Q["Frontend Widget"]

1. Hybrid Text Retrieval — Primary Signal

Text retrieval establishes the semantic foundation of every query.

Embeds user queries using all-MiniLM-L6-v2.
Searches the persistent ChromaDB vector store.
Applies a local retrieval boost to content belonging to the currently active HTML page.
Performs global retrieval to supplement page-specific context.
Extracts unique source pages from the retrieved text chunks.

The resulting source pages become contextual anchors for subsequent image retrieval.

2. Image Retrieval — Secondary Signal

Padfoot uses SigLIP to retrieve visually relevant screenshots from the image embedding collection.

Model: google/siglip-base-patch16-224
Retrieves the top 15 candidate screenshots.
Uses the semantic query embedding to identify visually relevant assets.
Combines visual similarity with OCR and documentation-page relevance.

Image retrieval is deliberately subordinate to text retrieval. This prevents unrelated screenshots from influencing the answer simply because they look visually similar to the user's query.

3. OCR-Augmented Contextual Reranking

During ingestion, EasyOCR extracts textual information from screenshots and stores it alongside image metadata.

During retrieval, the rerank_and_group_images function combines:

Visual Similarity: SigLIP embedding distance.
OCR Overlap: Matching query terminology against extracted screenshot text.
Page Relevance: Strong preference for images associated with pages identified by text retrieval.

The composite ranking strategy is:

python
final_score = (
    distance
    - (ocr_overlap * 0.12)
    - page_match_bonus
)


Lower scores indicate higher-ranked candidates.

This approach bridges the terminology gap between natural-language queries and the actual text visible inside screenshots.

4. Multimodal Context Assembly

Rather than sending isolated screenshots to the vision model, Padfoot assembles a contextual group of relevant visual assets.

The assembly stage:

Selects the highest-ranked screenshots.
Resizes images to a maximum of 384 × 384 while preserving aspect ratio.
Compresses images into JPEG format at quality 75.
Aggregates associated OCR text blocks.
Combines retrieved documentation chunks, OCR content, and multiple images into a single inference context.

This allows the vision-language model to reason over multiple related UI states rather than interpreting screenshots independently.

🧠 Multimodal Reasoning
Retrieve Workflows, Not Isolated Screenshots

Traditional text-only RAG retrieves paragraphs without understanding the screenshots that accompany them.

Likewise, conventional visual question-answering systems often analyze individual images without the broader semantic context of the documentation.

Padfoot combines both approaches.

For example, consider a documentation query:

How do I configure the IP settings in this application?

A conventional RAG system might retrieve a paragraph describing the configuration process.

Padfoot additionally:

Identifies the relevant documentation section.
Retrieves screenshots associated with that section.
Reranks the screenshots using OCR overlap and page relevance.
Groups related screenshots into a visual context.
Sends the instructions and screenshots together to the vision-language model.
Generates an answer grounded in both textual instructions and visual evidence.
Sequential UI Understanding

A single screenshot rarely captures an entire technical procedure.

By supplying multiple related screenshots simultaneously, Padfoot enables the VLM to interpret:

Changes between successive UI states.
Multi-step configuration workflows.
The relationship between written instructions and interface elements.
Visual indicators, buttons, menus, and error dialogues.

This makes Padfoot particularly useful for software troubleshooting, institutional IT support, and procedural documentation.

🖥️ Local Multimodal Inference

Padfoot prioritizes local inference to support privacy-sensitive institutional deployments.

Inference Stack
Component	Technology
Local orchestration	Ollama
Vision-language model	Qwen2.5-VL 3B
Fallback LLM	Gemini 2.5 Flash
Backend	FastAPI
Execution model	Asynchronous Python
Hardware Optimization

The local inference pipeline is optimized for consumer-grade GPUs, particularly NVIDIA RTX 3050 configurations with 4GB–6GB VRAM.

To reduce memory consumption and inference overhead, Padfoot implements:

Optimization	Configuration
Image resizing	384 × 384
Image compression	JPEG, quality 75
Context window	num_ctx: 1024
Maximum output tokens	num_predict: 128
GPU layer allocation	num_gpu: 15
Inference timeout	180 seconds

These parameters are configured to reduce memory pressure and improve the reliability of local multimodal inference.

Intelligent Fallback Routing

Local inference can experience GPU contention, queueing, or timeouts.

Padfoot handles these scenarios through asynchronous timeout management using asyncio.wait_for.

mermaid
flowchart TD
    A["Multimodal Request"] --> B["Ollama: Qwen2.5-VL 3B"]
    B --> C{"Inference Successful?"}

    C -->|Yes| D["Return Multimodal Answer"]
    C -->|No| E["Timeout / Error / No Relevant Images"]

    E --> F["Gemini 2.5 Flash"]
    F --> G["Text-Only RAG Response"]


When local multimodal inference fails or relevant images are unavailable, the system gracefully falls back to semantic text retrieval using Gemini 2.5 Flash.

Privacy note: Multimodal visual reasoning runs locally through Ollama. The Gemini fallback is a cloud-based text inference path, so its use requires appropriate handling of institutional data and API credentials.

🌐 Frontend Architecture
Non-Invasive Augmentation of Legacy Documentation

Padfoot follows a static-first, zero-framework frontend philosophy.

Instead of migrating the existing documentation repository to React, Next.js, or another SPA framework, it injects a lightweight assistant directly into the existing HTML pages.

This preserves:

Existing documentation URLs.
Legacy HTML structure and styling.
Static hosting compatibility.
Browser-native rendering performance.
Existing documentation workflows.
Frontend Components
Component	Responsibility
widget.js	Floating assistant UI, API communication, and page-context detection
widget.css	Scoped styling for the assistant
inject_widget.py	Automated, idempotent widget injection across HTML files
Situational UI Awareness

The frontend captures the current documentation location using:

javascript
window.location.pathname


This information is passed to the backend as source_page.

The retrieval engine uses it to prioritize documentation chunks and screenshots associated with the page currently being viewed.

Native Multimodal Display

When the backend returns an images_used array, the frontend dynamically renders:

A horizontal screenshot gallery.
Rounded image thumbnails.
Full-size image previews.
A custom CSS modal for visual inspection.

The assistant therefore remains integrated with the documentation experience rather than operating as a disconnected chatbot.

📊 Observability & Logging

Padfoot includes structured operational logging to expose the internal decisions made throughout the retrieval and inference pipeline.

Example:

text
[INFO] Padfoot: [TEXT RETRIEVAL] Retrieved 4 chunks
       from pages: ['Abaqus2019.html', 'Abaqus.html']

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


These logs provide visibility into:

Retrieved documentation pages.
Selected screenshots and their ranking scores.
OCR and page-match contributions.
Multimodal context assembly.
Local VLM execution.
Fallback inference decisions.
📁 Project Structure
text
Padfoot/
│
├── HTML/
│   ├── widget.js
│   ├── widget.css
│   ├── inject_widget.py
│   └── *.html
│
├── chroma_db/
│
├── app.py
├── ingest.py
├── ingest_images.py
│
├── requirements.txt
└── .env

File / Directory	Description
HTML/	Legacy static documentation repository
widget.js	Frontend assistant and API client
widget.css	Floating assistant styling
inject_widget.py	Site-wide widget injection utility
chroma_db/	Persistent ChromaDB vector store
app.py	FastAPI retrieval and inference orchestrator
ingest.py	HTML parsing, text chunking, and MiniLM embedding
ingest_images.py	Screenshot processing, EasyOCR extraction, and SigLIP embedding
requirements.txt	Python dependencies
.env	Environment configuration and API credentials
⚙️ Technology Stack
Layer	Technology
Backend	Python, FastAPI
Frontend	Vanilla JavaScript, HTML, CSS
Text Embeddings	Sentence Transformers, all-MiniLM-L6-v2
Vector Database	ChromaDB
Image Embeddings	SigLIP
OCR	EasyOCR
Local VLM	Qwen2.5-VL 3B
Local Inference	Ollama
Cloud Fallback	Gemini 2.5 Flash
Async Execution	Python asyncio
🚀 Why Padfoot?
Traditional Documentation RAG	Padfoot
Retrieves isolated text passages	Retrieves text-grounded procedural context
Ignores embedded screenshots	Retrieves associated visual assets
Treats images independently	Groups related screenshots
Relies primarily on semantic similarity	Combines semantic, OCR, and page relevance
Lacks awareness of the active page	Uses current browser navigation context
Text-only answer synthesis	Multimodal answer synthesis
Often requires a dedicated frontend	Augments existing static HTML pages

Padfoot is designed for environments where technical knowledge is distributed across written instructions, screenshots, diagrams, and interconnected documentation pages.

Its architecture demonstrates how multimodal retrieval can be integrated into existing institutional infrastructure without replacing the systems that already work.

🛣️ Future Roadmap

The following improvements are planned:

SSE Streaming: Real-time token streaming from the Ollama backend to reduce perceived time-to-first-token latency.
Semantic Retrieval Caching: Redis-based caching of high-confidence query embeddings and LLM responses.
Conversational State Persistence: Session IDs and conversation-history buffers for multi-turn interactions.
Workflow Graph Traversal: Representing documentation hyperlinks as a directed graph to retrieve relevant preceding and subsequent pages.
Asynchronous Multimodal Batching: Improving concurrent image processing and Ollama inference throughput.
Agentic Orchestration: Introducing specialized tool execution, such as querying server-status APIs when troubleshooting context indicates a possible infrastructure outage.
🎯 Intended Applications
Institutional IT helpdesks and technical support.
Software installation and configuration guides.
Enterprise knowledge management.
Technical onboarding and employee training.
Infrastructure troubleshooting.
Academic and research documentation repositories.
🔐 Security & Deployment Considerations
Keep API credentials in environment variables.
Never commit .env files or institutional secrets.
Restrict access to backend inference endpoints appropriately.
Treat cloud fallback as a separate data-processing boundary.
Keep the local vector database and source documentation within the intended institutional security perimeter.
👨‍💻 Author

Chaitanya Vishnoi

Developed as a multimodal documentation intelligence system, initially targeting the IIT Kanpur Computer Centre's legacy information repository.

Padfoot — Retrieve workflows, not just paragraphs. 🐾
