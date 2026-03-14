# schiedsrichter-reisekosten-tool

Desktop app for handball referees to load match assignments from `hw.it4sport.de`, auto-fill travel expense PDFs, and generate ready-to-send reimbursement forms.

## Repository contents

- `auto_pdf_app/` - the standalone desktop application
- `Schiedsrichter-Reisekostenabrechnung.pdf` - bundled PDF template
- `Km-Tabelle.xlsx` - bundled kilometer lookup table

## Features

- load match assignments directly from `hw.it4sport.de`
- fall back to exported Excel files if needed
- manage one or two referee profiles
- auto-calculate departure and return times
- auto-fill the reimbursement PDF
- build a Windows release ZIP with `PyInstaller`

## Run locally

```powershell
cd auto_pdf_app
python app.py
```

Or start `auto_pdf_app/run_app.bat`.

## Requirements

- Python 3.11+
- Google Chrome installed for website import
- valid `hw.it4sport.de` credentials for automatic loading

Install dependencies with:

```powershell
cd auto_pdf_app
pip install -r requirements.txt
```

## Build Windows release

```powershell
cd auto_pdf_app
python build_release.py
```

The release ZIP will be created in `release/`.

## Privacy

This repository is intended to stay free of private runtime data. The following local files are ignored and should not be committed:

- saved credentials
- stored profiles
- browser session data
- generated PDFs
- preview images
