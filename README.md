# README

## Deploying to [Appliku](https://appliku.com)

Appliku reads [`appliku.yml`](appliku.yml) at the repo root: Docker build → `release` (`rails db:prepare`) → `web` process. See [Appliku’s LLM-oriented overview](https://appliku.com/llms.txt) and the [appliku.yml reference](https://docs.appliku.com/docs/reference/appliku-yml-reference).

1. In the [Appliku dashboard](https://app.appliku.com), connect a Linux server, create an application, and link this Git repository.
2. Under **Build settings**, choose **Custom Dockerfile** (or rely on `build_image: dockerfile` in `appliku.yml` if the UI syncs from the file).
3. In **Environment variables**, set **RAILS_MASTER_KEY** to the value in `config/master.key` (keep it secret; do not commit the key).
4. Deploy. Appliku provisions PostgreSQL, injects `DATABASE_URL` (private URL), `PORT`, and `ALLOWED_HOSTS` per your domains.

Production uses PostgreSQL when `DATABASE_URL` is set; local and Kamal-style SQLite setups stay unchanged when that variable is unset. TLS at the edge is enabled when `RAILS_ASSUME_SSL=1` (set in `appliku.yml` for this app).

---

Things you may want to document later:

* Ruby version

* System dependencies

* Configuration

* Database creation

* Database initialization

* How to run the test suite

* Services (job queues, cache servers, search engines, etc.)

* Deployment instructions

* ...
