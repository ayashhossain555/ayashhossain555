# Ayash Hossain Chowdhury

**AI engineer in Dhaka, Bangladesh.** I build LLM agents, RAG systems and MCP servers that run in production, and satellite AI for disaster response.

Claude Certified Architect – Professional (Anthropic) · R&D team lead at EMEC · Team supervisor at AGT · Clients in the US, UK, Germany, the Netherlands and the UAE

[ayash.ai](https://www.ayash.ai) · [LinkedIn](https://www.linkedin.com/in/ayash-hossain-chowdhury/) · [ORCID](https://orcid.org/0009-0005-1522-7958) · [Email](mailto:ayash.hossain.chowdhury@gmail.com)

---

## What I've built

Most of this is client or employer code and lives in private repositories. I'm happy to walk through the architecture on a call.

| Project | What it does | Results |
|---|---|---|
| **Satellite flood-intelligence platform** | Seven Dockerized FastAPI services: Sentinel-1 SAR and Sentinel-2 flood detection, my own Siamese U-Net + ViT-MAE urban flood model (trained on UrbanSARFloods), DEM-based depth estimation and damage assessment | Validated on real flood events in Pakistan, Japan and Spain |
| **Ink'd, a voice contract agent** | Guides US real-estate agents through contract creation by voice; LangGraph state machine bridged to LiveKit (Whisper STT, OpenAI TTS, Silero VAD barge-in) | Under 2 s end-to-end latency in production; 34 contract blueprints |
| **Dutch wage-compliance RAG** | OCR ingestion in English and Dutch, FAISS retrieval with re-ranking, Azure AI Search, guardrail agent, DocuSign routing | Under 500 ms P95 retrieval; document review about 55% faster |
| **JobHunter AI** | Supervised agentic job-application engine: LangGraph pipeline, 25 job-source and ATS adapters, RAG-grounded tailoring, a model router that enforces a PII boundary and a budget cap in code | Human approves every submission |
| **DroneZone** | Drone and satellite imagery platform: orthomosaics, DSM/DTM and point clouds from a PyTorch/COLMAP/OpenDroneMap GPU worker, cut/fill volumes, STAC search | Soak-tested up to a 524-photo flight |
| **Asset management WebGIS (Bhutan)** | openMAINT/CMDBuild, PostGIS and GeoServer for river and flood-defence assets on an ADB-financed climate-resilience project | Rebuilt from version-controlled config in one command |

## Open source and research

- **[fire-detector-reliability](https://github.com/ayashhossain555/fire-detector-reliability)**: calibration, benchmark leakage and label-free threshold transfer for 26 open fire and smoke detectors (YOLOv8, YOLO11, RT-DETR). Code, raw detections and checkpoints, archived on Zenodo ([doi:10.5281/zenodo.22776642](https://doi.org/10.5281/zenodo.22776642)).
- **Under review at IEEE Geoscience and Remote Sensing Letters**: three papers on Sentinel-1 flood mapping (detector calibration under prevalence shift, self-supervised ViT pre-training, DEM resolution and flood-depth accuracy).
- **[emec-landing-site](https://github.com/ayashhossain555/emec-landing-site)**: static Next.js and TypeScript site for an engineering consultancy.

## Stack

- **AI and LLM systems:** LangGraph, LangChain, MCP servers, RAG, pgvector, FAISS, Claude, OpenAI, Azure OpenAI, Gemini, Ollama
- **Machine learning:** PyTorch, computer vision (U-Net, ViT-MAE, YOLO, RT-DETR), Hugging Face
- **Geospatial:** Sentinel-1/-2, GDAL, rasterio, Google Earth Engine, PostGIS, GeoServer, MapLibre
- **Backend:** Python, FastAPI, Django, TypeScript, Node.js, NestJS, Redis/BullMQ, Celery
- **Frontend:** React, Next.js, Tailwind CSS
- **Infrastructure:** Docker, AWS, Azure, GitHub Actions, OpenTelemetry, Grafana

B.Sc. Computer Science and Engineering, BRAC University: High Distinction (CGPA 3.75/4.00)
