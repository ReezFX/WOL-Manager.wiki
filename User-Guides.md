### End User Guide

#### Logging In

1. Navigate to the WOL-Manager URL in your web browser
2. Enter your username and password
3. Click the "Sign In" button

#### Managing Hosts

**Adding a Host**:
1. Navigate to "Hosts" > "Add Host"
2. Enter the required information:
   - Name: A descriptive name for the device
   - MAC Address: The physical address (format: XX:XX:XX:XX:XX:XX)
   - IP Address (optional): The device's IP address
   - Description (optional): Additional notes about the device
   - Visible to Roles: Select which roles can view this host
3. Click "Save" to add the host

**Editing a Host**:
1. Find the host in your dashboard or hosts list
2. Click the "Edit" icon
3. Update the information as needed
4. Click "Save"

**Deleting a Host**:
1. Find the host in your dashboard or hosts list
2. Click the "Delete" icon
3. Confirm the deletion

**Using Public Hosts Feature**:

The Public Hosts feature allows sharing access to specific hosts with users who don't have login credentials to the WOL-Manager system. This is useful for providing temporary or limited access to wake devices without creating user accounts.

*Enabling Public Access (Admin/Authorized Users Only)*:
1. Navigate to "Hosts" > "Edit Host" for the desired host
2. Look for the "Public Access" checkbox (only visible to admins or users with 'publish_host' permission)
3. Check the box to enable public access
4. Save the changes
5. A unique, secure token will be automatically generated for the host

*Sharing Public Access Links*:
1. After enabling public access, view the host details
2. Find the "Public Access URL" section 
3. Use the provided URL to share access with others
4. Recipients can use this link without logging in to view basic host information and wake the device

*Security Considerations*:
1. Public access links contain a long, random token (32 characters) that is cryptographically secure
2. The system validates all tokens before processing requests
3. Only basic host information is displayed on public pages (name, MAC address, description)
4. Rate limiting is enforced (30 requests per minute) to prevent abuse
5. All public access attempts are logged with IP addresses for security auditing
6. You can disable public access at any time by unchecking the "Public Access" option

#### Waking Devices

1. Find the host you want to wake
2. Click the "Wake" button
3. Confirm the action if prompted
4. The system will send a magic packet to the device
5. A confirmation message will appear

#### Theme Switching

1. Click the theme toggle button in the navigation bar
2. The icon shows a sun when in dark mode (click to switch to light)
3. The icon shows a moon when in light mode (click to switch to dark)
4. Your preference is saved in your browser

### Administrator Guide

#### Initial Setup

After installation, use the default admin account:
- Username: `WOLadmin`
- Password: `Manager`

**Important**: Change the default password immediately after first login.

#### User Management

**Creating Users**:
1. Navigate to "Admin" > "Users"
2. Click "Add User"
3. Enter the required information:
   - Username
   - Email
   - Password
   - Role(s)
4. Click "Create User"

**Editing Users**:
1. Navigate to "Admin" > "Users"
2. Find the user and click "Edit"
3. Update the information as needed
4. Click "Save"

**Deleting Users**:
1. Navigate to "Admin" > "Users"
2. Find the user and click "Delete"
3. Confirm the deletion

#### Application Settings

1. Navigate to "Admin" > "Settings"
2. Configure application-wide settings:
   - Password policies (minimum length, complexity)
   - Session timeout configuration
   - Password expiration policies
   - Other security settings
3. Click "Save Settings"

#### Viewing Logs

1. Navigate to "Admin" > "Logs"
2. Browse the log entries
3. Use filters to narrow down results if needed

### Developer Guide

#### Setting Up Development Environment

1. Clone the repository:
   ```bash
   git clone https://github.com/ReezFX/WOL-Manager.git
   cd WOL-Manager
   ```

2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Initialize the database:
   ```bash
   python manage.py init-db
   python manage.py create-permissions
   python manage.py create-admin
   ```

5. Run the development server:
   ```bash
   python manage.py run
   ```

#### Code Organization

The application follows these design principles:
- **Blueprints** for modular code organization
- **Factory pattern** for application creation
- **ORM models** for database abstraction
- **Separation of concerns** across modules

#### Adding New Features

1. Identify the appropriate blueprint for your feature
2. Update models if database changes are needed
3. Implement routes and views
4. Create or update templates
5. Add appropriate tests
6. Update documentation

