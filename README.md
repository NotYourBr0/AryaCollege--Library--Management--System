# Arya Library Management System

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?logo=windows&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-2E7D32)

Arya Library Management System is a local Windows-first library entry, exit, and analytics application. It provides a browser dashboard for librarians, QR/barcode scanner support, visit tracking, student lookup from Excel/CSV data, and a separate analytics dashboard for reporting.

## Features

- Admin login with session-based access control.
- Student entry and exit tracking through scan input.
- Duplicate scan protection for quick repeated scans.
- Dashboard views for recent visits, students currently inside, and weekly reports.
- Public masked analytics view with admin unlock for full student details.
- CSV export for visit and analytics records.
- SQLite-backed local storage with CSV visit sync support.
- Excel and CSV student import support.

## Project Structure

```text
aryalib/
├── analytics_dashboard/     # Standalone analytics UI
├── dashboard/               # Main browser dashboard UI
├── library_app/             # Server, auth, database, data, mailer, utilities
├── tests/                   # Unit tests
├── web_dashboard.py         # Web server entrypoint
├── scanner.py               # Scanner entrypoint
├── install_and_start.bat    # Windows setup and dashboard launcher
├── open_dashboard.bat       # Opens the main dashboard
├── open_analytics.bat       # Opens the analytics dashboard
├── start_scanner.bat        # Starts the scanner workflow
├── requirements.txt         # Main Python dependencies
└── scanner_requirements.txt # Scanner-only dependencies
```

## Requirements

- Windows 10 or later
- Python 3.10 or later
- Python launcher for Windows (`py`)
- Webcam or scanner device for barcode/QR scanning
- ZBar runtime if using the standalone `pyzbar` scanner workflow

Python dependencies are listed in `requirements.txt`.

## Quick Start

On Windows, run:

```bat
install_and_start.bat
```

This installs the required Python packages and starts the local dashboard server.

If the browser does not open automatically, visit:

```text
http://127.0.0.1:8000
```

## Manual Setup

Create and activate a virtual environment:

```bat
py -3 -m venv venv
venv\Scripts\activate
```

Install dependencies:

```bat
py -3 -m pip install --upgrade pip
py -3 -m pip install -r requirements.txt
```

Start the dashboard:

```bat
py -3 web_dashboard.py
```

## App Routes

| Route | Purpose |
| --- | --- |
| `/` | Login page |
| `/admin` | Main librarian dashboard |
| `/camera` | Browser camera scanner page |
| `/recent-visits` | Recent visit records |
| `/students-inside` | Students currently inside |
| `/weekly-report` | Weekly visit summary |
| `/analytics` | Analytics dashboard |

## Data Files

The app uses local files in the project folder:

| File | Purpose |
| --- | --- |
| `library_data.db` | SQLite database |
| `visits.csv` | Visit history export/sync file |
| `students.csv` | Fallback student source |
| `ACE DATA-2024-25. Librar.xlsx` | Preferred student Excel source |
| `admin_config.json` | Admin credentials configuration |
| `email_config.json` | Password recovery email settings |

Student data is loaded from Excel files when available. CSV is used as a fallback.

## Launchers

| File | Description |
| --- | --- |
| `install_and_start.bat` | Installs dependencies and starts the dashboard |
| `open_dashboard.bat` | Opens the main dashboard workflow |
| `open_analytics.bat` | Starts the server and opens `/analytics` |
| `start_scanner.bat` | Starts the standalone scanner |

## Testing

Run the unit tests with:

```bat
py -3 -m unittest tests.test_app
```

The tests cover authentication, scan flow, duplicate scan handling, masked analytics, full admin analytics, and CSV export behavior.

## Notes

- The server runs locally on `127.0.0.1:8000`.
- Default admin values are defined in `library_app/config.py`; production credentials should be changed in `admin_config.json`.
- Keep private data files, logs, local databases, and credentials out of public GitHub commits.

