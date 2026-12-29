muni-backend-python/
├── .env                              # nilai rahasia, jangan di-commit
├── .env.example                      # contoh variabel env
├── .gitignore
├── pyproject.toml                    # dependency dan config tool
├── README.md
├── src/
│   ├── __init__.py
│   ├── main.py                       # create app, pasang router & exception handler
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py                 # baca env
│   │   ├── logging.py                # setup log
│   │   └── security.py               # hash password, JWT
│   ├── shared/
│   │   ├── __init__.py
│   │   ├── database.py               # engine, session, Base
│   │   ├── exceptions.py             # base exception, mis. NotFoundError
│   │   └── exception_handlers.py     # exception → HTTP status
│   ├── api/
│   │   ├── __init__.py
│   │   └── v1.py                     # gabungkan semua router
│   └── modules/
│       ├── __init__.py
│       ├── users/
│       │   ├── __init__.py
│       │   ├── domain/
│       │   │   ├── __init__.py
│       │   │   ├── entities.py       # entity User
│       │   │   ├── repositories.py   # interface repository
│       │   │   └── exceptions.py     # UserNotFound, dll.
│       │   ├── application/
│       │   │   ├── __init__.py
│       │   │   └── service.py        # business logic
│       │   ├── infrastructure/
│       │   │   ├── __init__.py
│       │   │   ├── models.py         # tabel SQLAlchemy
│       │   │   └── repositories.py   # implementasi repository
│       │   └── presentation/
│       │       ├── __init__.py
│       │       ├── router.py         # handler/endpoint
│       │       ├── schemas.py        # request & response
│       │       └── dependencies.py   # wiring DI
│       └── documents/                # isinya sama persis dengan users/
└── tests/
    ├── conftest.py                   # fixture bersama
    ├── unit/
    │   ├── test_user_service.py
    │   └── test_document_service.py
    └── integration/
        ├── test_user_api.py
        └── test_document_api.py
