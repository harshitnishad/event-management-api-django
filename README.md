.

🗓️ Event Management System – Django REST Framework
📘 Overview

This project is a RESTful Event Management API built with Django and Django REST Framework (DRF).
It allows users to create events, RSVP, and leave reviews, with secure JWT authentication and role-based permissions.

The project demonstrates strong backend development skills in API design, database relationships, authentication, and permissions — making it ideal for real-world event applications.

🚀 Features

🔐 JWT Authentication using SimpleJWT

📅 Event Management — create, update, delete, and view events

🙋 RSVP System — mark “Going”, “Maybe”, or “Not Going”

⭐ Event Reviews — rate and comment on events

🧾 Permissions — only event organizers can edit/delete their events

🔍 Public/Private Events (visibility control)

📄 Pagination & Filtering (optional)

📨 Bonus: Can integrate Celery for email notifications

🧩 Tech Stack

Language: Python

Framework: Django, Django REST Framework

Database: SQLite (default)

Authentication: JWT (via djangorestframework-simplejwt)

Others: Pillow (for profile pictures)

⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/harshitnishad/event-management-api-django.git
cd event-management-api-django

2️⃣ Create and Activate Virtual Environment
python -m venv venv
# For Windows:
venv\Scripts\activate
# For Mac/Linux:
source venv/bin/activate

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Run Migrations
python manage.py makemigrations
python manage.py migrate

5️⃣ Create Superuser
python manage.py createsuperuser

6️⃣ Run the Server
python manage.py runserver


Visit 👉 http://127.0.0.1:8000/admin/
 to access the Django Admin Panel.

🔑 Authentication (JWT)

To get a JWT token:

POST /api/token/


Body:

{
  "username": "your_username",
  "password": "your_password"
}


You’ll get:

{
  "refresh": "your_refresh_token",
  "access": "your_access_token"
}


Use the access token as a Bearer Token in your API requests.

🧠 API Endpoints
🔹 Event API
Method	Endpoint	Description
POST	/api/events/	Create new event (auth required)
GET	/api/events/	List all public events
GET	/api/events/{id}/	Retrieve event details
PUT	/api/events/{id}/	Update event (organizer only)
DELETE	/api/events/{id}/	Delete event (organizer only)
🔹 RSVP API
Method	Endpoint	Description
POST	/api/events/{event_id}/rsvp/	RSVP to event
PATCH	/api/events/{event_id}/rsvp/{user_id}/	Update RSVP status
🔹 Review API
Method	Endpoint	Description
POST	/api/reviews/	Add a review (auth required)
GET	/api/reviews/	List all reviews
🧑‍💻 Example Review POST

Endpoint:

POST /api/reviews/


Body:

{
  "event": 1,
  "rating": 5,
  "comment": "Great event!"
}

📦 Folder Structure
event_api/
├── settings.py
├── urls.py
events/
├── models.py
├── serializers.py
├── views.py
├── urls.py
requirements.txt
README.md

📜 Requirements
Django==5.0.3
djangorestframework==3.15.1
djangorestframework-simplejwt==5.3.1
Pillow==10.2.0

✨ Future Improvements

Add Celery for email notifications

Add search & filtering for events

Add unit tests for each API endpoint

👨‍💻 Author

Harshit Nishad
📧 harshitnishad00@gmail.com

🔗 GitHub
 | LinkedIn