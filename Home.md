# Project

# Libraries

## Development

* **twine (6.0.1)**: https://pypi.org/project/twine/6.0.1/
* **tox (4.15.1)**: https://pypi.org/project/tox/4.15.1/
* **ruff (0.6.5)**: https://pypi.org/project/ruff/0.6.5/
* **pylint (3.2.7)**: https://pypi.org/project/pylint/3.2.7/
* **black (24.4.2)**: https://pypi.org/project/black/24.4.2/

## API

* **requests (2.32.3)**: https://pypi.org/project/requests/2.32.3/
* **flask-restful (0.3.10)**: https://pypi.org/project/Flask-RESTful/0.3.10/
* **argon2-cffi (23.1.0)**: https://pypi.org/project/argon2-cffi/23.1.0/
* **ollama (0.3.3)**: https://pypi.org/project/ollama/0.3.3/
* **httpx (0.27.2)**: https://pypi.org/project/httpx/0.27.2/
* **mysql-connector-python (9.1.0)**: https://pypi.org/project/mysql-connector-python/9.1.0/
* **python-dotenv (1.0.1)**: https://pypi.org/project/python-dotenv/1.0.1/
* **jsonschema (4.23.0)**: https://pypi.org/project/jsonschema/4.23.0/

## Vector Database

* **chromadb (0.5.20)**: https://pypi.org/project/chromadb/0.5.20/
* **sentence-transformers (3.3.1)**: https://pypi.org/project/sentence-transformers/3.3.1/

# Project structure

```bash
threat_actor_detector               # Application root
├── api_specifications              #
├── docs                            # Application documentation 
├── requirements.txt                # Required libraries
├── scripts                         # Quick scripts
├── services                        # Service files
├── src                             # Application source files
│   ├── api                         # Backend API
│   │   ├── backend_connectors      # API connections to backend
│   │   ├── endpoints               # API endpoints
│   │   └── handlers                # Between backend and endpoint handlers
│   ├── database                    # Database SQL files
│   ├── database_connector
│   ├── finetuning
│   ├── frontend                    # Frontend source files
│   │   ├── static
│   │   │   ├── css
│   │   │   ├── images
│   │   │   └── js
│   │   └── templates
│   └── vector_db_api
│       ├── build_dataset
│       ├── database_connector
│       └── endpoints
├── tests
└── traefik
    ├── traefik-1
    └── traefik-2
```

# The team behind this