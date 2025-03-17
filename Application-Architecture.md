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
