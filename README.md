# ⚡ TYNEX OFFICIAL — FREE FIRE LIKE API

<p align="center">
  <strong>⚡ TYNEX OFFICIAL</strong><br>
  <em>Free Fire Like API · Flask · AES · Protocol Buffers</em>
</p>

A TYNEX-branded presentation and deployment setup for the existing Like API.
The original `/like` endpoint, request flow, token loading, encryption,
Protocol Buffers, and JSON response keys are preserved.

## ✦ Features

- Existing asynchronous request workflow
- AES-CBC message encryption
- Protocol Buffers serialization and decoding
- Region-based token file selection
- Flask REST API
- JSON result response
- Branded service landing page and health endpoint

## ✦ Endpoints

### Service page
`GET /`

Displays the TYNEX OFFICIAL API status page.

### Health check
`GET /health`

Returns a simple service status response.

### Like API
`GET /like?uid={uid}&server_name={region}`

Example:

```text
https://YOUR-DOMAIN/like?uid=123456789&server_name=BD
```

Supported region codes in the existing application:

| Region | Code |
|---|---|
| Bangladesh | `BD` |
| India | `IND` |
| Brazil | `BR` |
| United States | `US` |
| North America | `NA` |
| SAC | `SAC` |

The `/like` response keys and their meanings remain unchanged:

- `LikesGivenByAPI`
- `LikesafterCommand`
- `LikesbeforeCommand`
- `PlayerNickname`
- `UID`
- `status`

## ✦ Token files

The application selects token files as follows:

- `token_bd.json` — Bangladesh/default regions
- `token_ind.json` — India
- `token_br.json` — BR, US, SAC and NA

Keep the JSON structure used by the existing application:

```json
[
  {"token": "YOUR_JWT_TOKEN"}
]
```

**Important:** This archive currently includes `token_bd.json`. Add your own valid
`token_ind.json` and `token_br.json` files before using those region groups.
Do not publish real tokens in a public repository.

## ✦ Install and run

```bash
pip install -r requirements.txt
python app.py
```

Local service:

```text
http://127.0.0.1:5000
```

## ✦ Render / Gunicorn

Start command:

```bash
gunicorn app:app --bind 0.0.0.0:$PORT --workers 1 --threads 8 --timeout 180
```

A `Procfile` is included for platforms that read it automatically.

## ✦ Vercel

The existing `index.py`, `wsgi.py`, and `vercel.json` deployment entry points are
retained. Import the project as a Python project and deploy with the included
configuration.

## ✦ Project structure

```text
new_like_api/
├── app.py
├── index.py
├── wsgi.py
├── like_pb2.py
├── like_count_pb2.py
├── uid_generator_pb2.py
├── token_bd.json
├── requirements.txt
├── Procfile
├── .gitignore
├── vercel.json
├── LICENSE
└── README.md
```

## ✦ Credits

**TYNEX OFFICIAL**  
Power by @TYNEX_OFFICIAL
