# AttendanceTrac

AI-powered classroom attendance from a **single group photograph**. AttendanceTrac detects every face in a group photo, matches each one against a database of known students, and produces an annotated image showing who was recognised — no roll call, no scanning students one by one.

Built with **Python, DeepFace, ArcFace, RetinaFace, and OpenCV**.

## How it works

1. **Build the face database** — reference photos of each person are converted into ArcFace embeddings using RetinaFace for detection, and stored in a local database file.
2. **Detect faces in the group photo** — RetinaFace finds every face in the classroom/group image, including small and partially turned faces.
3. **Match by similarity** — each detected face's embedding is compared against every reference embedding using cosine similarity. The best match wins, but only if it clears a similarity threshold of **0.45** — below that, the face is labelled **Unknown** instead of guessing.
4. **Annotate the result** — bounding boxes and name + similarity labels are drawn on the photo with OpenCV, and a summary of recognised people is printed.

## Tech stack

| Component | Role |
|---|---|
| DeepFace | Face recognition framework |
| ArcFace | Face embedding model |
| RetinaFace | Face detection backend |
| OpenCV | Image annotation and output |
| NumPy | Cosine similarity computation |
| TensorFlow / tf-keras | Model runtime |
| FastAPI + Uvicorn | API layer (in progress) |
| openpyxl | Spreadsheet export support |

## Project structure

```
AttendanceTrac/
├── build_database.py    # Builds the face-embedding database from reference photos
├── recognize_group.py   # Detects + recognises faces in a group photo, annotates output
├── test_face.py         # Single-face recognition test
├── test_dataset.py      # Dataset sanity checks
├── api/                 # FastAPI backend (in progress)
├── app/                 # Application code (in progress)
├── frontend/            # Web frontend (in progress)
├── scripts/             # Helper scripts
└── requirements.txt
```

## Getting started

```bash
git clone https://github.com/devrajkhanchandani-netizen/AttendanceTrac.git
cd AttendanceTrac
pip install -r requirements.txt
```

Add reference photos, one folder per person:

```
Celebrities/
└── indv/
    ├── Person_Name_1/
    │   ├── photo1.jpg
    │   └── photo2.jpg
    └── Person_Name_2/
        └── photo1.jpg
```

Build the embedding database:

```bash
python build_database.py
```

Then place a group photo in `Celebrities/group/`, point `GROUP_IMAGE` in `recognize_group.py` at it, and run:

```bash
python recognize_group.py
```

You'll get a per-face breakdown with similarity scores, a list of recognised people, and an annotated `recognized_result.jpg`.

## Design choices

- **Threshold over guessing:** a face below 0.45 cosine similarity is reported as Unknown. For attendance, a false "present" is worse than an honest "unknown".
- **Multiple reference photos per person:** every reference embedding is checked and the best match is used, which handles angle and lighting variation better than a single reference.
- **Embeddings, not photos, at match time:** recognition compares vectors, so the group-photo step never re-processes the reference images.

## Roadmap

- [ ] Demo screenshot / sample annotated output in this README
- [ ] Command-line arguments instead of hardcoded image paths
- [ ] Attendance sheet export (CSV/Excel) from recognition results
- [ ] Finish the FastAPI backend and web frontend for upload-and-recognise flow
- [ ] Accuracy evaluation on a labelled classroom dataset

## Author

Built by [Devraj Khanchandani](https://github.com/devrajkhanchandani-netizen), Mumbai.
