<p align="center"><img src="public/static/img/logo.webp" width="350" alt="Recipeat Logo"></p>
<h1 align="center">Recipeat</h1>
<p align="center">A recipe website for home cooks. Find what to cook today, cook from what's already in your kitchen (Racik), follow recipes step by step, and get recommendations that respect your taste, portion size, diet and allergies.</p>

**Category:** Web · **Stack:** Flask 3 + Gunicorn · PostgreSQL 16 · Redis 7 · Vercel (Neon + Upstash)

## Features
- Sign up / log in with bcrypt-hashed passwords (no reuse of the last 10 passwords)
- **Search** recipes with category filter (Makanan Berat, Keluarga, Snack, Dessert), taste filter and sorting
- **Racik**: pick the ingredients you have into the **Keranjang**, get recipes ranked by how many ingredients match
- **Recipe page**: prep/cook time, price range, origin, portion scaling, copy ingredient list, cook mode, bookmarks and reviews
- **Add recipe** with photo, video link and per-step media
- **Request a new ingredient** with a photo; an **admin** approves (and can replace the photo) or rejects it with a reason
- **Preferences**: portion, taste, meal time, diet (vegetarian/vegan/halal) and allergies
- **Profile**: name/email, password and profile picture (food preferences for regular users only)
- **Promotions**: sponsors and admins create promotions shown on the home page and sent as notifications

### What each role sees
| Role | Navbar | Resep tab | Notifikasi tab |
|---|---|---|---|
| User | Home · Racik · Resep · Notifikasi | Resep Tersimpan + Resep Anda | Notifications |
| Sponsor | Resep · Notifikasi | Resep Anda (+ Ajukan bahan baru) | Kelola Promosi |
| Admin | Resep · Notifikasi | Verifikasi Bahan + Riwayat Bahan | Kelola Promosi |

## Architecture
```
Browser ──► Vercel CDN (public/static) 
        └─► Vercel Function [Flask app: wsgi.py] ──► Neon   [PostgreSQL]  data + uploaded images
                                                └─► Upstash [Redis]       sessions, rate limits, cache
Local:  docker compose → PostgreSQL :5432 + Redis :6379, app on :5000
```

## Routes
| Path | Page |
|---|---|
| `/masuk`, `/daftar`, `POST /keluar` | Log in, sign up, log out |
| `/` | Home: search, quick ingredients, recommendations |
| `/cari` | Search with filters and sorting |
| `/racik`, `/racik/hasil?bahan=` | Pick ingredients, matching recipes |
| `/resep`, `/resep/tersimpan` | Saved recipes + my recipes (sponsors: my recipes only), saved recipes |
| `/resep/<id>`, `/resep/<id>/masak` | Recipe detail, cook mode |
| `/resep/baru`, `/resep/<id>/ubah` | Add / edit recipe |
| `/bahan/ajukan` | Request a new ingredient |
| `/notifikasi` | Notifications (sponsors and admins are sent to `/sponsor/promosi`) |
| `/profil`, `/profil/kata-sandi`, `/profil/preferensi`, `POST /profil/foto` | Profile pages, profile picture |
| `/admin/bahan` | Admin's Resep tab: verify ingredients, ingredient history |
| `/sponsor/promosi` | Sponsor's and admin's Notifikasi tab: manage promotions |
| `/img/<id>` | Uploaded images |
| `/healthz` | Health check |

## Run on localhost
```bash
git clone https://github.com/chrysan95/recipeat.git
cd recipeat
docker compose up -d                                   # PostgreSQL + Redis
python -m venv .venv 
.venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env
flask db upgrade; flask seed
flask run --debug
```
Open http://localhost:5000. The database only contains dummy data.

| Role | Email | Password |
|---|---|---|
| User | keisa@gmail.com | `Keisa#2026` |
| User (vegan) | sari@gmail.com | `Sari#2026` |
| Admin | admin@recipeat.id | `Admin#2026` |
| Sponsor | sponsor@dapurnusa.id | `Sponsor#2026` |

Tests: `docker compose exec db createdb -U postgres recipeat_test`, then `pytest`.

## Project structure
```
wsgi.py                     entry point for Vercel, Gunicorn and the flask CLI
vercel.json                 Vercel function settings and static cache headers
.vercelignore               files left out of the Vercel bundle
.python-version             Python version for Vercel and CI
gunicorn.conf.py            local production-like server
docker-compose.yml          local PostgreSQL + Redis
.env.example                environment variables template
requirements.txt            app dependencies (requirements-dev.txt adds pytest, 
                            gunicorn)
app/
  __init__.py               create_app(): extensions, blueprints, error pages
  config.py                 settings read from environment variables
  extensions.py             db, migrate, login manager, CSRF, rate limiter, sessions
  models.py                 database tables
  bootstrap.py              migrates + seeds on Vercel's first cold start
  security.py               bcrypt hashing and password rules
  auth_utils.py             loads the logged-in user and checks roles
  redis_store.py            Redis cache and login throttle
  recipes.py                search, filter and sort queries
  personalise.py            preferences → filters and recommendations
  uploads.py                validates image uploads and stores them in PostgreSQL
  helpers.py                Jinja helpers (dates, prices, initials, quantities)
  icons.py                  inline SVG icons
  photo_credits.py          food photos from Wikimedia Commons + their hover 
                            credit
  seed.py, seed_data.json   `flask seed` dummy data and `flask dump-sql`
  blueprints/               routes: auth, recipes, editor (add/edit recipe), racik,
                            profile, roles (admin + sponsor), media (/img/<id>)
  templates/                pages; partials/ has the navbar, macros and profile layout
public/static/              css/style.css (design system), js/, img/ (logo.webp, 
                            logo@2x.webp, weblogo.png)
migrations/                 Alembic database migrations (schema, images, food     
                            photos, profile picture, indexes)
database/recipeat_dummy.sql same dummy data as a plain SQL dump
tests/                      pytest tests against PostgreSQL + Redis
.github/workflows/ci.yml    runs the tests on every push
```

