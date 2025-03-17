WOL-Manager follows a Model-View-Controller (MVC) architecture pattern using Flask blueprints for modularity:

```
[User Browser] <--> [Gunicorn WSGI Server] <--> [Flask Application]
                                                     |
                      [Redis Cache/Session] <--------|------> [SQLite Database]
                                                     |
                                                     v
                                              [Network Interface]
                                                     |
                                                     v
                                             [WoL Target Devices]
```

### Core Technologies

- **Backend**: Python 3.9 with Flask web framework
- **Database**: SQLAlchemy ORM with SQLite database
- **Authentication**: Flask-Login with session management
- **Frontend**: HTML, CSS, JavaScript with Bootstrap
- **Server**: Gunicorn WSGI server
- **Session Storage**: Redis (for multi-worker environments)
- **Network**: Raw socket programming for Wake-on-LAN packets

## Core Components

WOL-Manager is organized into several modular components:

```
WOL-Manager/
├── app/                        # Main application directory
│   ├── __init__.py             # Application factory and initialization
│   ├── admin.py                # Admin panel routes and functions
│   ├── auth.py                 # Authentication routes and functions
│   ├── config.py               # Configuration settings
│   ├── forms.py                # Form definitions and validations
│   ├── host.py                 # Host management routes
│   ├── main.py                 # Main application routes and dashboard
│   ├── models.py               # Database models (SQLAlchemy)
│   ├── wol.py                  # Wake-on-LAN functionality
│   └── templates/              # HTML templates
│       ├── admin/              # Admin panel templates
│       ├── auth/               # Authentication templates
│       ├── host/               # Host management templates
│       ├── main/               # Main page templates
│       └── wol/                # WOL-specific templates
├── instance/                   # Instance-specific data (database, logs)
├── manage.py                   # Management script
├── Dockerfile                  # Docker configuration
├── docker-compose.yml          # Docker Compose configuration
├── entrypoint.sh               # Docker entrypoint script
├── detect_ip.sh                # IP detection for external access
├── requirements.txt            # Python dependencies
└── wsgi.py                     # WSGI application entry point
```

### Blueprints

The application is organized into functional blueprints:

- **Auth Blueprint**: Handles user authentication and session management
- **Host Blueprint**: Manages device inventory and host information
- **WOL Blueprint**: Implements Wake-on-LAN functionality
- **Admin Blueprint**: Provides administrative functions and settings
- **Main Blueprint**: Handles dashboard and main application views
