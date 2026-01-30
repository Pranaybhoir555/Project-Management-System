# Project-Management-System


## Project Overview
This is a full-stack mini Project Management System built using Django REST Framework for the backend and Next.js for the frontend.

Users can:
- Register and log in
- Create and manage projects
- Add and manage tasks
- Track task status
- Access protected routes using JWT authentication

## Tech Stack
- Frontend: Next.js
- Backend: Django, Django REST Framework
- Authentication: JWT (SimpleJWT)
- Database: SQLite

## Setup Instructions

### Backend
cd backend
pip install django djangorestframework djangorestframework-simplejwt
python manage.py makemigrations
python manage.py migrate
python manage.py runserver

### Frontend
cd frontend
npm install
npm run dev

## Folder Structure
backend/
 ├── users/
 ├── projects/
 ├── tasks/
 ├── backend/
 └── manage.py

frontend/
 ├── pages/
 ├── services/
 └── components/

## Screenshots
(Add screenshots here)

## Author
Pranay Bhoir
