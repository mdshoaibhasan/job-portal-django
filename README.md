# Job Portal (Django)

A Django job portal where recruiters post jobs, job seekers apply, and recruiters shortlist or reject applicants. Jobs and job seekers carry skill sets, and a skill-matching page helps compare the two.

## Features

- Registration and login with two roles: **Recruiter** and **Job Seeker**
- Recruiter profile (company, phone, address, photo)
- Job seeker profile with skills, photo and resume upload
- Shared skill list that users can add to
- Recruiters post jobs with a category (Full-Time, Part-Time, Remote, Hybrid) and required skills
- Job seekers apply to jobs (a profile is required first)
- Recruiters see applicants and shortlist or reject them; status can be Pending, ShortListed, Rejected or Hired
- Job seekers see their own applications
- Skill matching page that shows a job seeker the jobs needing their skills
- Django admin for managing users and listings

## Tech stack

- Python, Django
- SQLite
- Django templates with Bootstrap
- Pillow for images

## Getting started

```bash
git clone https://github.com/mdshoaibhasan/job-portal-django.git
cd job-portal-django/Shoaib_Job_Portal
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install django pillow
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/ to log in, or http://127.0.0.1:8000/register/ to create an account.

Set `DJANGO_SECRET_KEY` in your environment before running in production (see `.env.example`). Without it, a development-only key is used. `migrate` creates a fresh `db.sqlite3`, which stays out of git.

## Project structure

```
Shoaib_Job_Portal/
├── Shoaib_Job_Portal/   Django project settings and URLs
└── JobApp/              App: models, forms, views, templates
```

## Author

MD Shoaib Hasan ([@mdshoaibhasan](https://github.com/mdshoaibhasan))
