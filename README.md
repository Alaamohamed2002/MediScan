# MediScan

A Django web app that turns a photographed prescription into a medication plan: you upload the
prescription image, the app extracts the medicines, and it builds a schedule you can follow
(upcoming / taken / missed) with an adherence percentage.

## My part

I built the frontend and the Django backend: the accounts system, prescription upload and records,
the medication plan and its schedules, notifications, and the profile and settings pages.
The AI part, reading the medicines out of the doctor's handwriting, was built by a teammate.

## What is in it

- Custom user model (name, email, phone, gender, age, avatar), register / login / logout, profile
  and settings, password change, email change and a notification toggle.
- Prescription upload, a processing screen, and a result page listing the extracted medicines
  (name, dosage, frequency, duration, notes, confidence).
- Records: save, delete, and download a prescription as PDF or as text.
- Medication plan: a schedule per medicine with take / skip actions and adherence tracking.
- Notifications (list, mark one read, mark all read) and a small chat assistant page.

## Stack

Python, Django, SQLite, HTML, CSS, JavaScript. Google Gemini API (`google-genai`) and the OpenAI
SDK for the extraction and chat steps, ReportLab for the PDF download, WhiteNoise and Gunicorn for
serving.

## Running it locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # then fill in the keys
python manage.py migrate
python manage.py runserver
```

The extraction and chat features need `GOOGLE_API_KEY` and `OPENAI_API_KEY`. Without them the rest
of the app still runs.

## Notes

- Not deployed. This repository is the project itself, run locally.
- The secret key and the API keys are read from the environment; no keys are committed.
