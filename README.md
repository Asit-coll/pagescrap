# PPT → ChromaDB Vector Pipeline

Extract **text**, **tables**, **charts**, and **images** from PowerPoint files,
embed them with sentence-transformers + CLIP, and store everything in ChromaDB
for semantic search.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        PPT Files (.pptx)                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │  python-pptx
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                       PPTExtractor                              │
│   • Slide titles / body text                                    │
│   • Table cell values                                           │
│   • Speaker notes                                               │
│   • Chart titles / series                                       │
│   • Images  → saved to  data/images/                            │
└────────────┬───────────────────────────────┬────────────────────┘
             │  SlideText[]                  │  SlideImage[]
             ▼                               ▼
┌────────────────────────┐   ┌───────────────────────────────────┐
│  sentence-transformers │   │         ImageProcessor            │
│  all-MiniLM-L6-v2      │   │  • OCR (Tesseract)                │
│  384-d embeddings      │   │  • Caption (CLIP / GPT-4o /       │
│                        │   │             Claude 3.5)           │
└────────────┬───────────┘   │  • CLIP embedding  (512-d)        │
             │               └───────────────┬───────────────────┘
             ▼                               ▼
┌────────────────────────┐   ┌───────────────────────────────────┐
│   ChromaDB             │   │   ChromaDB                        │
│   ppt_text_chunks      │   │   ppt_images                      │
│   (cosine, 384-d)      │   │   (cosine, 512-d CLIP)            │
└────────────────────────┘   └───────────────────────────────────┘
             │                               │
             └──────────────┬────────────────┘
                            ▼
                    Semantic Search API
                  text→text  /  text→image
                  image→image  /  by slide
```

---

## Setup

### Step 1 — Clone / create the project

```bash
git clone https://github.com/your-org/ppt-vectordb
cd ppt-vectordb
```

### Step 2 — Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
```

### Step 3 — Install dependencies

```bash
pip install -r requirements.txt
```

> **Note (OCR):** Tesseract must be installed separately:
> ```bash
> # macOS
> brew install tesseract
>
> # Ubuntu / Debian
> sudo apt install tesseract-ocr
>
> # Windows
> # Download from https://github.com/UB-Mannheim/tesseract/wiki
> ```

### Step 4 — Configure environment

```bash
cp .env.example .env
# Edit .env — only OPENAI_API_KEY / ANTHROPIC_API_KEY are optional
```

Key settings in `.env`:

| Variable | Default | Description |
|---|---|---|
| `IMAGE_CAPTION_BACKEND` | `clip` | `clip` (free) \| `openai` \| `anthropic` |
| `CHROMA_PERSIST_DIR` | `./data/chromadb` | Where ChromaDB stores data |
| `ENABLE_OCR` | `true` | Tesseract OCR on images |
| `TEXT_EMBED_MODEL` | `all-MiniLM-L6-v2` | Sentence-transformer model |

---

## Usage

### Run the demo (no PPT needed)

```bash
python demo.py
```

Creates a sample PPTX, ingests it, and runs 6 types of searches.

---

### CLI — Step by step

#### Ingest a PPTX file

```bash
python cli.py ingest my_deck.pptx
```

#### Ingest an entire folder

```bash
python cli.py ingest ./data/pptx/
```

#### Use GPT-4o Vision for better image captions

```bash
python cli.py ingest my_deck.pptx --caption-backend openai
```

#### Search text

```bash
python cli.py search "revenue growth Q3"
```

#### Search images with text (cross-modal)

```bash
python cli.py search "bar chart revenue" --mode image
```

#### Search both text and images

```bash
python cli.py search "quarterly performance" --mode all --top 8
```

#### Filter by chunk type

```bash
python cli.py search "regional data" --type table --type body
```

#### Find visually similar images

```bash
python cli.py similar-image data/images/slide004_Picture1.png
```

#### Get all content from a slide

```bash
python cli.py slide 5
```

#### Show database stats

```bash
python cli.py stats
```

---

### Python API

```python
from src.pipeline import PPTVectorPipeline

pipeline = PPTVectorPipeline(
    persist_dir="data/chromadb",
    caption_backend="clip",        # "clip" | "openai" | "anthropic"
    enable_ocr=True,
)

# ── Ingest ────────────────────────────────────────────────────────
pipeline.ingest("my_deck.pptx")
pipeline.ingest("./slides_folder/")   # batch

# ── Text search ───────────────────────────────────────────────────
results = pipeline.search("revenue growth", n_results=5)
for r in results["text"]:
    print(r["score"], r["text"], r["metadata"])

# ── Cross-modal: text → image ─────────────────────────────────────
results = pipeline.search("architecture diagram", mode="image")
for r in results["images"]:
    print(r["score"], r["metadata"]["image_path"])

# ── Image similarity ──────────────────────────────────────────────
similar = pipeline.search_similar_images("my_photo.png")

# ── Get slide content ─────────────────────────────────────────────
slide_content = pipeline.search_slide(3)
```

---

## Project Structure

```
ppt-vectordb/
├── src/
│   ├── ppt_extractor.py     # Extracts text + images from PPTX
│   ├── image_processor.py   # OCR + CLIP captioning + embedding
│   ├── vector_store.py      # ChromaDB text + image collections
│   └── pipeline.py          # Orchestrator
├── cli.py                   # Terminal CLI
├── demo.py                  # End-to-end demo
├── requirements.txt
├── .env.example
└── data/
    ├── pptx/                # Input PPTX files
    ├── images/              # Extracted images
    └── chromadb/            # Persistent ChromaDB storage
```

---

## How Image Recognition Works

```
Image extracted from PPTX
        │
        ├──► Tesseract OCR ──────────────► "Revenue: $4.2M Q3 2024"
        │                                   (text burned into image)
        │
        ├──► CLIP zero-shot labels ──────► ["bar chart", "infographic", "dashboard"]
        │    OR GPT-4o / Claude caption ──► "A bar chart showing quarterly revenue..."
        │
        └──► CLIP image embedding ───────► [0.021, -0.043, 0.118, ...] (512-d)
                                            stored in ChromaDB ppt_images collection

Query: "bar chart with revenue data"
        │
        └──► CLIP text embedding ────────► [0.019, -0.041, 0.122, ...] (512-d)
                  cosine similarity ──────► top-k matching images returned
```

CLIP maps **text and images into the same vector space**, enabling
natural-language queries that return matching images.
#   p a g e s c r a p  
 