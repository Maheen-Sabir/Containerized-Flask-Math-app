# Containerized Flask Math, String & Reduction API

A lightweight **Flask** HTTP API (`app.py`) packaged with **Docker**. It provides arithmetic operations, string transformations, random number generation, list reductions, persistence of the last operation (`last.txt`), and a simulated crash endpoint (`/crash`).

## Project Structure

```text
.
├── app.py             # Flask application and route handlers
├── Dockerfile         # Container image build (python:3.12-slim, port 5000)
├── requirements.txt   # Python dependencies (Flask)
├── .gitignore         # Recommended: ignore last.txt, __pycache__/, .venv/
└── README.md
```

## Run with Docker

> **Note:** Your `Dockerfile` copies `requirements.txt` (`COPY requirements.txt .`). Make sure the file is named `requirements.txt` (plural), not `requirement.txt`, before building.

### 1. Build the Image

```bash
docker build -t flask-api .
```

### 2. Run the Container

```bash
docker run -d -p 5000:5000 --name flask-api-container flask-api
```

### 3. Check Logs / Stop

```bash
docker logs flask-api-container
docker stop flask-api-container && docker rm flask-api-container
```

## Run Locally (Without Docker)

```bash
pip install -r requirements.txt
python3 app.py
```

The server listens on `http://127.0.0.1:5000` (or `http://0.0.0.0:5000` inside Docker).

## API Endpoints

All routes accept `GET` requests with query parameters.

| Endpoint | Query Params | Success Response (`200`) | Error Cases |
| :--- | :--- | :--- | :--- |
| `/add` | `a`, `b` (float) | `{"solution": <a+b>}` | `400` `Invalid input` |
| `/sub` | `a`, `b` (float) | `{"s": <a-b>}` | `400` `Invalid input` |
| `/mul` | `a`, `b` (float) | `{"s": <a*b>}` | `400` `Invalid input` |
| `/div` | `a`, `b` (float) | `{"s": <a/b>}` | `400` `Division by zero` / `Invalid input` |
| `/mod` | `a`, `b` (float) | `{"s": <a%b>}` | `400` `Division by zero` / `Invalid input` |
| `/random` | `a`, `b` (int) | `{"s": <int>}` | `400` `Invalid input` (also if `a > b`) |
| `/concat` | `a`, `b` (str) | `{"s": <a+b>}` | `400` `Invalid input` |
| `/upper` | `a` (str) | `{"s": <A>}` | — |
| `/lower` | `a` (str) | `{"s": <a>}` | — |
| `/reduce` | `op`, `lst` | `{"s": <result>}` | `400` `Invalid operator` / `Division by zero` |
| `/crash` | — | `{"s": "<host> crashed"}` | Terminates process after 1s (`os._exit(0)`) |
| `/last` | — | `{"s": "<op(args)=res>"}` | `404` `No operations yet` |

## Example Requests

```bash
curl "http://127.0.0.1:5000/add?a=5&b=3"
curl "http://127.0.0.1:5000/div?a=10&b=2"
curl "http://127.0.0.1:5000/concat?a=Hello&b=World"
curl --get "http://127.0.0.1:5000/reduce" --data-urlencode "op=add" --data-urlencode "lst=[1,2,3,4]"
curl "http://127.0.0.1:5000/last"
```

## Notes & Known Limitations

- **Filename match in Docker:** `Dockerfile` expects `requirements.txt` (plural).
- **Response key inconsistency:** `/add` returns `{"solution": ...}`, whereas the other calculation endpoints return `{"s": ...}`.
- **Truthiness checks:** Routes like `/add`, `/sub`, `/mul`, `/div`, `/mod`, and `/random` use `if a and b:`, which treats `0` / `0.0` as falsy and returns `400`.
- **Security (`eval` & debug mode):** `/reduce` calls `eval(lst)` on user-supplied input, and `app.run(debug=True)` should not be used in production.
- **Persistence & `/crash`:** `save_last()` writes to `last.txt` inside the container without a lock (ephemeral unless a volume is mounted), and `/crash` intentionally exits the process (`os._exit(0)`) after 1 second.
