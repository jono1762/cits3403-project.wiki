global-explorer/
├── app/
│   ├── __init__.py          # Initializes the Flask app and database connection
│   ├── models.py            # Your SQLAlchemy tables (Users, Reports, Categories)
│   ├── routes.py            # The backend logic (Login, Post Report, Fetch Map Data)
│   ├── static/              # Public files (No Python code here)
│   │   ├── css/
│   │   │   └── style.css    # Custom tweaks to Bootstrap
│   │   ├── js/
│   │   │   └── globe.js     # The JavaScript for rendering Globe.gl
│   │   └── img/             # Trust score badges, map pin icons, avatars
│   └── templates/           # Your HTML files
│       ├── base.html        # The master layout (Sidebar, Top Nav)
│       ├── index.html       # The main map screen (extends base.html)
│       ├── login.html       # Login and registration forms
│       └── report.html      # The submission form for new situations
├── instance/
│   └── app.db               # Your local SQLite database file
├── .gitignore               # Crucial: Tells Git to ignore the database and junk files
├── requirements.txt         # List of Python packages (Flask, SQLAlchemy, etc.)
└── run.py                   # The single file you run to start the server