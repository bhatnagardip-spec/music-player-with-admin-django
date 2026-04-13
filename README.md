# music-player-with-admin-django
A dynamic music player web application built with Django where admin can manage songs, playlists, and images. Users can play music with volume control and browse multiple playlists.


# Django Music Player Web App

A dynamic music player web application built using Django. This project allows admin users to upload songs, images, and manage multiple playlists, while users can play music with volume controls on the frontend.

---

##  Features

*  Play songs directly on the website
*  Volume control (increase/decrease)
*  Display song images dynamically
*  Multiple playlists support
*  Admin panel to:

  * Add songs
  * Upload images
  * Manage playlists
  * Dynamic content rendering using Django

---

##  Tech Stack

* **Backend:** Django (Python)
* **Frontend:** HTML, CSS, JavaScript
* **Database:** SQLite (default Django DB)

---

##  Project Structure

```
music_player/
│── manage.py
│── db.sqlite3
│── media/
│── static/
│── templates/
│── app_name/
```

---

##  Installation & Setup

1. Clone the repository:

```
git clone https://github.com/bhatnagardip-spec/music-player-with-admin-django.git
```

2. Navigate to the project folder:

```
cd music-player-with-admin-django
```

3. Install dependencies:

```
pip install -r requirements.txt
```

4. Run migrations:

```
python manage.py migrate
```

5. Create superuser:

```
python manage.py createsuperuser
```

6. Run the server:

```
python manage.py runserver
```

7. Open in browser:

```
http://127.0.0.1:8000/
```

---

##  Admin Panel

Access admin panel:

```
http://127.0.0.1:8000/admin/
```

From admin panel you can:

* Add songs
* Upload song images
* Create playlists
* Manage content

---

## Future Improvements

* User authentication (login/signup)
* Like & favorite songs
* Search functionality
* Responsive UI improvements

---

