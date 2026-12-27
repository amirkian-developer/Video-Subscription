# Video Subscription API

A Django REST Framework project for a subscription video catalog. A viewer subscribes to a **publisher**. The subscription determines which videos appear in the viewer’s feed, and opening a video records a watch event.

[Run locally](#run-locally) · [Try a subscription](#try-a-subscription) · [API map](#api-map) · [Source guide](#source-guide)

## How access works

| Object | Role |
| --- | --- |
| `VideoUser` | Extends a Django user with a phone field and a local balance. A user can publish and subscribe. |
| `License` | A plan offered by one publisher, with a price and a duration in days. |
| `Subscription` | Connects a viewer to a plan. The end date is the start date plus the stored duration. |
| `Video` | Stores metadata and an optional file URL. The feed excludes hidden videos. |
| `WatchHistory`, `Comment`, `Rate` | Record views, comments and ratings. A viewer can rate a given video once. |

The feed checks the subscription end date when it builds the list of publishers. An expiry date of today still qualifies. Each successful video detail request creates another history row, so a view count can exceed the number of distinct viewers.

## Run locally

Tested with Python 3.11, Django 5.1.1, Django REST Framework 3.15.2 and a fresh SQLite database.

```sh
git clone https://github.com/amirkian-developer/Video-Subscription.git
cd Video-Subscription
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash. In a **fresh clone**, run the following from the folder containing `manage.py`. The exclusive file mode protects an existing `.env`.

```sh
python -m pip install -r requirements.txt
python -c "from pathlib import Path; import secrets; Path('static').mkdir(exist_ok=True); open('.env','x').write('SECRET_KEY='+secrets.token_urlsafe(50)+'\nDEBUG=True\n')"
python manage.py check
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

Open the [API root](http://127.0.0.1:8000/api/). If you already have a `.env`, skip the file creation command, check `SECRET_KEY` and `DEBUG` against [the example](./example_.env.txt), and create an empty `static` directory if needed. Migrations create the schema. Keep the database and local credentials out of Git.

## Try a subscription

On a fresh **local** database, run `python manage.py shell` and paste this example once. It creates two demo accounts, one free seven-day plan and one video. The Django test client exercises the API in process, so the development server can be stopped.

```python
import secrets
from rest_framework.test import APIClient
from video_subscription.models import License, Video, VideoUser

client = APIClient()
password = secrets.token_urlsafe(24)

def signup(name):
    response = client.post("/api/signup/", {
        "username": name, "password": password, "email": name + "@example.com",
        "first_name": "Demo", "last_name": name, "phone": "00000000000",
    }, format="json")
    assert response.status_code == 201
    return VideoUser.objects.get(user__username=name)

publisher = signup("demo_publisher")
viewer = signup("demo_viewer")
plan = License.objects.create(user=publisher, title="Trial", duration=7, price=0)
video = Video.objects.create(user=publisher, title="Intro", description="Demo", category="Demo")
assert client.login(username=viewer.user.username, password=password)
assert client.get("/api/videos/").json() == []
purchase = client.post(f"/api/licenses/{plan.pk}/buy_license/", {}, format="json")
assert purchase.status_code == 200
assert [item["id"] for item in client.get("/api/videos/").json()] == [video.pk]
assert client.get(f"/api/videos/{video.pk}/").status_code == 200
assert len(client.get("/api/watch-history/").json()) == 1
```

The same account starts with an empty feed, sees **Intro** after purchasing the trial, and ends with one watch event. The records stay in your local database. Use a fresh database or different usernames for another run.

## API map

Paths include the trailing slash. The API accepts Django session authentication and HTTP Basic authentication. For the browsable API, sign in at [the session login page](http://127.0.0.1:8000/api-auth/login/). A Django admin account alone does not create a `VideoUser` profile.

| Action | Method and path |
| --- | --- |
| Register and read your profile | `POST /api/signup/` · `GET /api/profile/` |
| Browse publishers and plans | `GET /api/users/` · `GET /api/licenses/` |
| Buy a plan | `POST /api/licenses/{id}/buy_license/` |
| List or renew subscriptions | `GET /api/subscriptions/` · `PUT /api/subscriptions/{id}/` |
| Browse and open videos | `GET /api/videos/` · `GET /api/videos/{id}/` |
| Review watch history | `GET /api/watch-history/` |
| Comment or rate | `POST /api/videos/{id}/new_comment/` with `text` · `POST /api/videos/{id}/new_rate/` with `rate` |
| List your publisher resources | `GET /api/manage/videos/` · `GET /api/manage/licenses/` |

## Source guide

- [Routes](./config/urls.py) connect the router and account views.
- [Models](./video_subscription/models.py) define relationships and subscription dates.
- [Viewsets](./video_subscription/viewsets.py) implement feed filtering, purchases and watch history.
- [Serializers](./video_subscription/serializers.py) define request fields and validation.

**Scope** · This is a local learning project. Balances simulate purchases. The API stores video URLs and metadata. Payment processing, media delivery and production deployment are outside the demo.
