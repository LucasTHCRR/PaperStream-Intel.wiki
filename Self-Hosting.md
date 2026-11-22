# Self hosting

The service is a small Flask app with SQLite. You need Python 3.10+, `flask` and `gunicorn`.

```bash
git clone https://codeberg.org/LucasTHCR/PaperStream-Intel.git
cd PaperStream-Intel
python3 -m venv venv && venv/bin/pip install flask gunicorn
INTEL_DATA=./data venv/bin/python refresh.py          # downloads the lists, builds the feed (a few minutes)
INTEL_DATA=./data venv/bin/gunicorn --bind 127.0.0.1:5110 --workers 1 --threads 16 run:app
```

Notes:

- Run behind a reverse proxy and pass the real address in `X-Real-IP`. The service only trusts that header
  from `127.0.0.1`.
- Run `refresh.py` every night, for example with a systemd timer. It also keeps seven database backups
  in `data/backup/`.
- `/healthz` is meant for an uptime monitor: it answers 503 when a dataset is older than 48 hours.
- Tests: `python3 -m unittest discover -s tests`.

`deploy/deploy.sh` sets up the whole thing on a server (system user, DNS record, TLS certificate, nginx,
systemd units). Copy `deploy/local.env.example` to `deploy/local.env` first.

The code is AGPL-3.0-or-later: if you run a changed copy as a service, offer its source to your users.
