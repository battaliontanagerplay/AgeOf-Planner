# AgeOf‑Planner

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-e11d48?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-7c3aed?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-ea580c?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0284c7?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

AgeOf‑Planner is a lightweight, cross‑platform application designed to help users manage their time, tasks, and goals in an intuitive and highly customizable way. Built with a focus on clarity and extensibility, the project is ideal for individuals, teams, or organizations that want a simple yet powerful planning tool without the complexity of enterprise‑grade solutions.

The repository contains everything you need to run the application locally, configure it for your environment, and extend its capabilities. Below you’ll find a comprehensive guide covering the software’s purpose, key features, configuration options, step‑by‑step usage, common troubleshooting tips, and frequently asked questions.

---

## Overview

AgeOf‑Planner is a time‑management and productivity application written in a modular, event‑driven architecture. It stores all data in a local SQLite database, making it easy to back up or migrate to other systems. The core concepts are:

- **Projects** – logical collections of tasks that share a common goal or theme.
- **Tasks** – individual units of work that can be nested, scheduled, and tracked.
- **Sprints** – time‑bounded periods during which specific tasks must be completed.
- **Calendar View** – a visual representation of all tasks and sprints.

The UI is built with a lightweight GUI framework that works on Windows, macOS, and Linux. It follows a consistent design language, ensuring that users can focus on planning rather than learning a new interface.

AgeOf‑Planner also exposes a RESTful API so that you can integrate it with other tools (e.g., CI/CD pipelines, chatbots, or custom dashboards). The API is fully documented in the source code and can be extended without modifying the core logic.

---

## Key Features

- **Hierarchical Task Management** – Create tasks, subtasks, and nested structures with drag‑and‑drop.
- **Customizable Workflows** – Define your own status categories (e.g., “Backlog”, “In Progress”, “Done”) and transition rules.
- **Time‑Boxing and Sprints** – Plan work in fixed intervals, automatically generate sprint backlogs, and track velocity.
- **Calendar Integration** – View tasks on a monthly/weekly calendar, adjust start/end dates, and export to iCal or CSV.
- **Tagging System** – Add arbitrary tags to tasks for filtering and reporting.
- **Progress Tracking** – Visual indicators of completion, effort estimation, and burn‑down charts.
- **Export & Reporting** – Generate PDF or Markdown reports for meetings or archival.
- **Cross‑Platform Data Sync** – Use the API to sync data between multiple installations or with external services.
- **Extensible Plugin Architecture** – Write plugins in Python to add new views, importers, or automations.
- **Undo/Redo Stack** – Safeguard against accidental changes with a multi‑level undo/redo system.

---

## Configuration

The application relies on a single configuration file (`config.yaml`) located in the project root. Below is an exhaustive description of each setting and its impact.

| Section | Setting | Type | Default | Description |
|---------|---------|------|---------|-------------|
| `database` | `path` | string | `data/ageof.db` | Filesystem path to the SQLite database. |
| | `timeout` | integer | `30` | Timeout in seconds for database connections. |
| `ui` | `theme` | string | `light` | UI theme (`light`, `dark`, or a custom CSS path). |
| | `font_size` | integer | `12` | Base font size in points. |
| | `show_tooltips` | boolean | `true` | Toggle tooltips throughout the UI. |
| `api` | `enabled` | boolean | `false` | Enable or disable the RESTful API. |
| | `port` | integer | `8080` | Port for the API server when enabled. |
| | `auth_token` | string | `""` | Optional token for simple authentication. |
| `plugins` | `directory` | string | `plugins/` | Directory where plugin modules are discovered. |
| | `auto_load` | boolean | `true` | Automatically load all valid plugins on startup. |
| `logging` | `level` | string | `INFO` | Logging verbosity (`DEBUG`, `INFO`, `WARN`, `ERROR`). |
| | `file` | string | `logs/ageof.log` | Path to the log file. |
| `backup` | `enabled` | boolean | `false` | Enable automatic database backup. |
| | `interval_hours` | integer | `24` | Frequency of backups in hours. |
| | `destination` | string | `backups/` | Directory where backup files are stored. |

**Example `config.yaml`**

```yaml
database:
 path: "data/ageof.db"
 timeout: 30

ui:
 theme: "dark"
 font_size: 13
 show_tooltips: true

api:
 enabled: true
 port: 8080
 auth_token: "s3cr3tT0k3n"

plugins:
 directory: "plugins"
 auto_load: true

logging:
 level: "DEBUG"
 file: "logs/ageof.log"

backup:
 enabled: true
 interval_hours: 12
 destination: "backups"
```

> **Tip** – Keep the `config.yaml` file under version control only if it does not contain secrets. For production deployments, use environment variables to override sensitive fields such as `auth_token`.

---

## Usage

The following steps walk through a typical workflow: installing dependencies, launching the application, creating projects, adding tasks, and using the API.

### 1. Install Dependencies

All required packages are listed in `requirements.txt`. Use a virtual environment to keep the workspace clean.

```bash
# Create a virtual environment
python -m venv venv
source venv/bin/activate # Windows: venv\Scripts\activate

# Install packages
pip install -r requirements.txt
```

The `requirements.txt` includes:

- `SQLAlchemy` – ORM for SQLite interactions.
- `Flask` – lightweight web framework for the API.
- `PyYAML` – YAML parsing for configuration.
- `PyQt5` – GUI toolkit.
- `ReportLab` – PDF generation.
- `Markdown` – Markdown rendering.

### 2. Initialize the Database

The first run will automatically create the necessary tables.

```bash
python ageof_planner.py --init-db
```

You should see a message similar to:

```
[INFO] Database initialized at data/ageof.db
```

### 3. Launch the Application

```bash
python ageof_planner.py
```

The GUI will open with a splash screen. Once ready, the main window displays the **Project Explorer** on the left and the **Task Grid** on the right.

### 4. Create a Project

1. Click the **+ Project** button.
2. Enter a name, optional description, and set the start/end dates.
3. Click **Create**.
4. The new project appears in the Project Explorer.

### 5. Add Tasks

1. Select a project.
2. Click **+ Task**.
3. Provide a title, description, effort estimate, and due date.
4. Assign tags such as `frontend`, `backend`, or `documentation`.
5. Click **Add**.
6. Drag the task into the desired status column (`Backlog`, `In Progress`, `Done`).

### 6. Define a Sprint

1. Click **Create Sprint**.
2. Name the sprint (e.g., “Sprint 1 – 2024‑01”).
3. Select a start and end date.
4. Drag tasks from the backlog into the sprint’s backlog.
5. Click **Start Sprint** to lock the sprint duration and begin tracking velocity.

### 7. Calendar View

Navigate to the **Calendar** tab to see all tasks plotted on a calendar. You can:

- Click a date to filter tasks due on that day.
- Drag tasks to adjust their dates.
- Export the view to iCal or CSV.

### 8. Using the RESTful API

If `api.enabled` is `true`, the API listens on `http://localhost:<port>`. All endpoints expect JSON utility.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/projects` | GET | Retrieve all projects. |
| `/projects` | POST | Create a new project. |
| `/tasks` | GET | Retrieve tasks (supports query parameters). |
| `/tasks` | POST | Create a new task. |
| `/sprints` | GET | List sprints. |
| `/sprints` | POST | Create a sprint. |
| `/reports` | GET | Generate a PDF report. |

> **Authentication** – If `auth_token` is set, include it in the `Authorization` header as `Bearer <token>` for all requests.

**Example cURL request**

```bash
curl -H "Authorization: Bearer s3cr3tT0k3n" \
     -H "Content-Type: application/json" \
     -X POST http://localhost:8080/projects \
     -d '{"name":"New Project","start_date":"2024-01-01","end_date":"2024-03-31"}'
```

---

## Troubleshooting

Below are common issues and recommended fixes.

### 1. “Database file not found” Error

- **Cause** – The `database.path` does not exist or is mis‑typed.
- **Fix** – Ensure the directory exists (`mkdir -p data`) and that the path is correct.
- **Tip** – Run `python ageof_planner.py --init-db` to create missing tables.

### 2. GUI Freezes on Startup

- **Cause** – Conflicting GUI libraries or an incompatible Qt version.
- **Fix** – Verify that `PyQt5` matches the system’s Qt installation.
- **Work‑around** – Temporarily set `ui.theme` to `light` to avoid GPU acceleration issues.

### 3. API Returns 401 Unauthorized

- **Cause** – The `auth_token` is missing or incorrect.
- **Fix** – Either set `api.auth_token` in `config.yaml` or omit the header if authentication is disabled.

### 4. Plugin Load Failure

- **Cause** – A plugin file has syntax errors or missing dependencies.
- **Fix** – Check the `logs/ageof.log` file for stack traces.
- **Debug** – Disable `plugins.auto_load` and load plugins manually with `python ageof_planner.py --load-plugin <name>`.

### 5. Data Corruption After Unexpected Shutdown

- **Cause** – SQLite transaction not committed.
- **Fix** – Run `sqlite3 data/ageof.db "PRAGMA integrity_check;"` to verify integrity.
- **Prevention** – Enable automatic backups (`backup.enabled: true`) and set a reasonable interval.

---