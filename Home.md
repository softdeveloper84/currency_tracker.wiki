Versions:
* Django: 2.2
* Celery: 4.3.0
* Django-celery: 3.3.1
* Redis: 4.0.9

Usage:
1. Start redis-server on port 6379
2. Start celery tasks queue: python3 manage.py celery worker -B --concurrency=1 -l info
3. Start django server: python3 manage.py runserver (http://127.0.0.1:8000/)
![tracker](https://github.com/softdeveloper84/currency_tracker/blob/master/tracker.png)