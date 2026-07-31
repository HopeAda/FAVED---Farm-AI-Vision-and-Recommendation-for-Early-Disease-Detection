# FAVED Farm AI Vision and Recommendation for Early Disease Detection

FAVED helps smallholder farmers diagnose crop diseases from a single photo and get plain-language treatment and prevention advice in **English or Hausa**. A farmer snaps a picture of an affected cocoa or maize crop, a computer-vision model identifies the disease, and a language model turns that raw label into practical guidance: what caused it, how to treat it, and how to prevent it in future.

The project pairs two systems:

- **Frontend** : a React + TypeScript web app for capturing/uploading photos and displaying diagnosis results.
- **Backend** : a Python service that runs the vision model and language model, exposed through an ngrok tunnel. Two versions exist (see [Backend Versions](#backend-versions) below).

---

## Table of Contents

- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Backend Versions](#backend-versions)
    - [`app2.py` — Cached Backend](#apppy--cached-backend)
    - [`app.py` — Live Backend](#app2py--live-backend)
- [Tech Stack](#tech-stack)
- [Model Results](#model-results)
- [Getting Started](#getting-started)
    - [Frontend Setup](#frontend-setup)
    - [Backend Setup](#backend-setup)
    - [Environment Variables](#environment-variables)
    - [Generating the Recommendation Cache Ahead of Time](#generating-the-recommendation-cache-ahead-of-time)
    - [Connecting Frontend to Backend](#connecting-frontend-to-backend)
- [Project Scope & Limitations](#project-scope--limitations)
- [Contributors](#contributors)

---

## How It Works

The full pipeline is: **photo in → diagnosis + recommendation out**, in four hand-offs:

1. **Farmer takes a photo** of the affected leaf (maize) or pod/crop (cocoa).
2. **Vision model reads it** a computer-vision model (transfer learning on top of YOLOv11) detects the crop and disease, returning a class label and confidence score.
3. **Language model explains it** a second model takes that raw label and writes it up the way a human adviser would: cause, treatment, and prevention.
4. **Farmer gets the answer** clear guidance delivered back in English or Hausa.

On the frontend, this maps to `DataContext`:

```
uploadImage()        → user selects/captures a photo, stored as an object URL
DiagnoseCrop()        → sends the photo to the backend and awaits a diagnosis
  ├─ startDiagnosisJob()  → POST the image, backend returns a job_id
  └─ pollDiagnosisJob()   → polls job status every few seconds until "done"
setResult()            → diagnosis stored in context
navigate("/result")    → user is routed to the results page
```

The frontend is written to talk to a **job-based, asynchronous** backend (start a job, then poll for its status), which is how the live model (`app.py`) is designed to work, since real inference takes longer than an instant request/response cycle.

---

## Project Structure

```
FAVED Farm AI Vision and Recommendation for Early Disease Detection/
├── frontend/              # React + TypeScript web app
│   ├── src/
│   │   ├── context/       # DataContext : image upload, diagnosis, polling
│   │   ├── types/         # ResultType, LanguageType, etc.
│   │   └── ...
│   └── package.json
│
└── backend/               # Python API
    ├── app2.py             # Cached backend
    ├── app.py            # Live backend
    └── requirements.txt
```

---

## Backend Versions

The `backend/` folder ships with **two** entry points. Only run one at a time. Pick whichever fits what you're testing.

### `app2.py` : Cached Backend

Serves **precomputed / cached** diagnosis results instead of running the vision and language models live on every request.

**Why it exists:** it's fast, doesn't need the model runtime warmed up, and is resilient during demos, presentations, or low-connectivity situations where a live inference call might time out.

**Limitations:**

- Does **not** perform real inference on the image you upload. It maps requests to a fixed set of pre-generated results.
- Not suitable for production use or real farmer deployment : It exists for reliable demos and frontend development without depending on a live model server.
- Response shape may differ slightly from `app.py` (e.g. a single synchronous `/diagnose` call rather than a job you poll), so the frontend's polling logic may need adjusting to point at this backend.

### `app.py` : Live Backend

Runs the **actual trained models** end-to-end: the YOLOv11-based vision model detects the crop and disease from the uploaded photo, then the language model generates the cause/treatment/prevention write-up in the selected language.

**Limitations (from current project scope):**

- **Only 2 languages supported**: English and Hausa.
- **Only 2 crops covered**: cocoa and maize, across 5 disease classes plus "healthy" (7 classes total: Cocoa Black Pod, Frosty Pod, Mirid; Maize Common Rust, Gray Leaf Spot; and healthy).
- **No segmentation**: the model classifies/detects the disease but doesn't outline or highlight the specific affected region of the leaf or pod.
- **Single image only**: no batch or multi-image upload in one request.
- **Slower and less predictable response times** than the cached backend, since it depends on live model inference. This is why the frontend uses job polling (`/diagnose/start` + `/diagnose/status/{job_id}`) with a timeout, rather than a single blocking request.
- **Depends on an active ngrok tunnel**: the backend's public URL is temporary and changes whenever the tunnel restarts, so `API_BASE` in the frontend must be kept in sync with whatever URL ngrok currently assigns.
- Requires the host machine running the model (e.g. a Colab session or local GPU machine) to stay online for the tunnel to work.

---

## Tech Stack

**Frontend:**

- React + TypeScript
- Vite
- React Router

**Backend:**

- Python
- YOLOv11 (computer-vision detection, via transfer learning)
- N-ATLAS language model for recommendation generation (cause, treatment, prevention text)
- ngrok (tunnels the local backend to a public URL for the frontend to call)


**Tooling:**

- Roboflow: image dataset sourcing/labeling
- Google Colab / VS Code: training and experimentation
- GitHub & Google Drive: version control and collaboration

---

## Model Results

The vision model was evaluated on unseen test images across all 7 classes:

| Metric    | Score |
| --------- | ----- |
| Precision | 86%   |
| Recall    | 86%   |
| mAP@50    | 92%   |
| mAP@50–95 | 74%   |

The full pipeline (photo in, diagnosis and recommendation out) has been tested end-to-end on real photos and works.

---

## Getting Started

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

This starts the Vite dev server (typically at `http://localhost:5173`).

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate   # on Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Run **one** of the two backends:

```bash
# Cached backend: fast, no live inference
uvicorn app2:app --host 0.0.0.0 --port 8000    

# Live backend: real model inference
uvicorn app:app --host 0.0.0.0 --port 8000    
```

Then expose it via ngrok if the frontend needs to reach it remotely:

```bash
ngrok http <port>
```

### Environment Variables

The backend reads its file paths from environment variables rather than hardcoded paths, so it can run on any machine without editing the source code.

Before running either backend, create your own `.env` file from the provided template:

```bash
cd backend
cp .env.example .env
```

Then open `.env` and fill in the values for your machine, for example:

```
LLM_MODEL_PATH=/path/to/N-ATLaS.Q4_K_M.gguf
DETECTION_MODEL_PATH=/path/to/model.pt
DOCUMENTS_FOLDER_PATH=/path/to/CROP_DISEASES
CACHE_PATH=/path/to/recommendation_cache.json
```

The `.env` file is not committed to the repository, since these paths are specific to each contributor's machine. If a required variable is missing or blank, the backend will fail to start with an error naming the missing variable, so this step should be done before your first run.

### Generating the Recommendation Cache Ahead of Time

The cached backend (`app2.py`) reads its results from `recommendation_cache.json`. Rather than generating this file by hand, you can build it ahead of time by running `generate_cache.py`, which loops through every crop/disease pair in the knowledge base and generates a full bilingual recommendation for each one, then writes the results to `recommendation_cache.json`.

To run it:

```bash
cd backend
python generate_cache.py
```

This uses the same models and prompts as the live backend, so each entry can take a while to generate. Since this is a one-time, offline step, there is no need to rush it: let it run to completion so every crop/disease pair has a cached entry.

Once complete, `recommendation_cache.json` will exist in the backend folder and `app2.py` can be run to serve fast, precomputed results without needing the models warmed up on every request.

### Connecting Frontend to Backend

The frontend calls a fixed `API_BASE` constant, currently pointed at the live backend's ngrok URL, or just the backend's localhost URL if running locally:

```ts
// frontend/src/context/DataContext.tsx
const API_BASE = "https://<your-ngrok-subdomain>.ngrok-free.dev";
```

Update this value to match:

- Your **live backend's** current ngrok URL when running `app.py` (this changes each time the tunnel restarts, unless you're on a paid ngrok plan with a reserved domain).
- Your **cached backend's** URL when running `app2.py` for demo purposes. Note you may need to adjust the request logic since it may not expose the same `/diagnose/start` + `/diagnose/status/{job_id}` job-polling endpoints as the live backend.

---

## Project Scope & Limitations

**Covered:**

- 2 crops: cocoa and maize
- 5 disease classes + healthy (7 total)
- Live camera/photo-based detection
- Recommendations in English and Hausa

**Not yet covered:**

- Additional crops or languages beyond the above
- Affected-area segmentation (only classification/detection, not pixel-level localization)
- Multiple image uploads in a single request
- Offline / low-connectivity operation (both backends currently depend on a live server connection)

---

### Demo Video

https://github.com/user-attachments/assets/ee3bf0f2-01c9-4630-9191-ab1964fa747b


---

# Acknowledgement

A huge thanks to the people behind this project:

## Contributors

Adeoluwa Ajayi · Esther Udom · Favour Ibitolu · Alli David · Emmanuel Fasina · Dan Cornellius · David Inyang · Mariya Isa · Adamu Aishat · Asenath Adama

## Facilitators

Mr. Ayuba Stephen

Mr. Rizama Victor

## Organization

National Center for Artificial Intelligence and Robotics(NCAIR)

---

_By pairing a computer-vision diagnosis with a language model that explains it in plain terms, FAVED aims to close the gap between disease occurrence and expert response, a low-cost, scalable alternative to physical expert presence, and a foundation for future deployment._





