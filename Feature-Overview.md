## Feature Overview

WOL-Manager includes the following key features:

- **Host Management**
  - Add, edit, view, and delete networked devices
  - Store MAC addresses, IP addresses, and device metadata
  - Control visibility of hosts by user role
  - Organize devices with descriptions and notes

- **Wake-on-LAN Functionality**
  - Send magic packets to wake devices remotely
  - Rate-limited operations (10 attempts per 5 minutes)
  - Verification of wake attempts through logs

- **User Authentication and Authorization**
  - Secure login system with session management
  - Role-based access control
  - Admin-managed user accounts
  - Permission-based access to features and hosts

- **User Interface**
  - Responsive design for desktop and mobile
  - Dark/Light theme toggle with system preference detection
  - Intuitive dashboard for easy device management

- **Security Features**
  - Password hashing using Werkzeug security functions
  - CSRF protection on all forms
  - Session management with expiration
  - IP detection for external access configurations
  - Protection against session hijacking

- **Deployment**
  - Docker support for easy installation
  - Multi-architecture support (amd64, arm64)
  - Configurable through environment variables
  - SQLite database with volume mounting for persistence
