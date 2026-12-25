# assai-sushi
ASAI SUSHI — Халал суши тапсырыс беру және жеткізу веб-қосымшасы
Python (Flask + SQLite) backend және екі тілді (Қазақша / Орысша) интерактивті frontend жобасы.

Жоба құрылымы
asai_sushi_project/
├── app.py                # Flask сервері + SQLite дерекқоры + REST API
├── requirements.txt      # Python кітапханасы (Flask)
├── templates/
│   └── index.html        # Frontend (HTML + Tailwind CSS + JavaScript)
└── static/
    └── images/           # Сайт суреттері
Негізгі API адрестері
GET /api/health — сервер күйін тексеру
GET /api/orders — соңғы тапсырыстар тізімі (SQLite orders.db)
POST /api/orders — жаңа тапсырыс жасау (-30% алғашқы тапсырыс жеңілдігі серверде есептеледі)
GET /api/orders/<id> — бір тапсырысты көру
PATCH /api/orders/<id>/status — жеткізу кезеңін жаңарту (0..3)