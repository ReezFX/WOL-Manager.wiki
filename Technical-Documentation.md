### Database Schema

WOL-Manager uses SQLAlchemy ORM with the following models:

#### User Model
- **ID**: Primary key
- **Email**: Unique user identifier
- **Password Hash**: Securely stored password
- **Name**: User's display name
- **Role ID**: Foreign key to Role model (legacy)
- **Active**: Account status flag
- **Roles**: Many-to-many relationship with Role model

#### Role Model
- **ID**: Primary key
- **Name**: Role name (e.g., User, Admin)
- **Default**: Boolean indicating if this is the default role
- **Permissions**: Bitmask of assigned permissions
- **Users**: Many-to-many relationship with User model

#### Permission Model
- **HOST_READ**: View hosts (`read_host`)
- **HOST_WRITE**: Create/modify hosts (`create_host`, `update_host`)
- **HOST_ADMIN**: Full control over hosts (`delete_host`)
- **ADMIN**: Administrative access (`admin`)

#### Host Model
- **ID**: Primary key
- **Name**: Descriptive name for the device
- **MAC Address**: Physical hardware address
- **IP Address**: Optional IP address
- **User ID**: Foreign key to the owner
- **Description**: Optional additional information
- **Created At**: Timestamp
- **Visible to Roles**: Array of role IDs that can view this host

#### AppSettings Model
- **ID**: Primary key
- **Key**: Setting name
- **Value**: Setting value
- **Description**: Human-readable description

### Authentication System

The authentication system is implemented using Flask-Login with the following features:

- **Session Management**: Redis-backed for multi-worker support
- **Password Security**: Bcrypt hashing via Werkzeug
- **CSRF Protection**: On all forms with Flask-WTF
- **Session Expiration**: Configurable timeout periods
- **Remember Me**: Secure persistent sessions
- **Security Headers**: Protection against common web vulnerabilities

### Wake-on-LAN Implementation

The Wake-on-LAN functionality is implemented in `app/wol.py`:

- **Magic Packet Construction**: Creates packets with 6 bytes of 0xFF followed by the target MAC address repeated 16 times
- **Network Transmission**: Sends UDP packets to the broadcast address on port 9
- **Rate Limiting**: Prevents abuse with a limit of 10 attempts per 5 minutes
- **Permission Checking**: Validates user permissions before allowing wake operations
- **Logging**: Records all wake attempts with success/failure status

### Role-Based Access Control

The application implements a comprehensive permissions system:

- **Permissions**: Individual capabilities (`read_host`, `create_host`, etc.)
- **Roles**: Collections of permissions (Admin, User, etc.)
- **Access Control**: Routes and views check permissions before allowing actions
- **Host Visibility**: Hosts can be restricted to specific roles
- **UI Adaptation**: Interface elements appear/disappear based on user permissions

### Logging System

The application implements a flexible logging system:

- **Log Levels**: LOW, MEDIUM, HIGH, DEBUG
- **Log Types**: Application, Access, Error, Security
- **File Management**: Automatic rotation based on size
- **Configuration**: Adjustable via environment variables
