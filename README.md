# 🔍 OCR Slab-ID Detection — Python, OpenCV & Flask

A real-time **OCR-based quality inspection backend** that reads **slab ID numbers from live RTSP camera feeds**, validates them against a **PostgreSQL** database and records each inspection — with an **auto (OCR) / manual** entry mode.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square)

---

## ✨ How it works

1. 🎥 **Frame capture** — background threads read frames from two RTSP cameras (configured in `cameras.json`) using **OpenCV**
2. 🔢 **Text recognition** — in **auto** mode an OCR model reads the slab ID from the current frame
3. ✍️ **Manual fallback** — operators can submit a slab ID via `POST /manual_slab_entry`; the mode is switched in `mode.json`
4. ✅ **Validation** — the 14-character slab ID is checked against the expected IDs in **PostgreSQL**
5. 🗃️ **Logging** — matched slabs are stored with timestamp, user, mode and remarks; unmatched slabs raise an exception flag
6. 📡 **Server** — Flask app served by a gevent **WebSocket**-enabled WSGI server on port `5008`

---

## 🏗️ Project Structure

```
OCR/
├── app.py          # Flask + WebSocket server, camera threads, OCR + validation logic
├── test.py
├── cameras.json    # RTSP camera URLs
├── mode.json       # auto / manual mode
└── database.json
```

---

## 🚀 Run

```bash
pip install flask flask-cors flask-sockets gevent gevent-websocket opencv-python numpy psycopg2-binary
python app.py      # server on http://0.0.0.0:5008
```

Update `cameras.json` with your RTSP URLs and the PostgreSQL connection settings in `app.py` before running.

---

## 👨‍💻 Author

**Neeraj Verma** — [LinkedIn](https://www.linkedin.com/in/neeraj2000/) · [GitHub](https://github.com/neeraj2019041078)
