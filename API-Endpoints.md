This document provides detailed information about all available API endpoints in the WOL-Manager application.

## Authentication

Most API endpoints require authentication using a Flask session cookie. Authenticated endpoints can only be accessed by logged-in users with appropriate permissions. The application uses Flask-Login for authentication management.

Some public endpoints do not require authentication when accessed with the appropriate tokens.

## Rate Limiting

Rate limiting is implemented using Flask-Limiter to prevent abuse of the API. Current rate limits:

- Public host endpoints: 30 requests per minute
- Most authenticated endpoints have their own rate limiting rules

## Public Host Endpoints

### Public Host View

**Endpoint:** `/public/host/<token>`

**Method:** GET

**Rate Limit:** 30 requests per minute

**Authentication:** None required (public access)

**Description:** Provides a public view of a host with public access enabled. The `token` parameter is a unique, cryptographically generated secure token of at least 32 characters.

**Response Format:**
- HTML page displaying host information and a Wake button

**Error Responses:**
- 404 Not Found: If the token is invalid or does not exist
- 429 Too Many Requests: If rate limit is exceeded

**Example URL:**
```
/public/host/a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

### Wake Host

**Endpoint:** `/public/host/wake`

**Method:** POST

**Rate Limit:** 30 requests per minute (inherited from blueprint)

**Authentication:** None required (public access), but requires valid CSRF token

**Request Format:**
- Form data with the following fields:
  - `host_id`: ID of the host to wake
  - `csrf_token`: CSRF protection token

**Description:** Sends a Wake-on-LAN magic packet to the specified host with public access enabled.

**Response Format:**
- Redirects to the public host view page with a success or error flash message

**Error Responses:**
- 400 Bad Request: If CSRF validation fails, host_id is missing or invalid
- 404 Not Found: If host doesn't exist or doesn't have public access
- 429 Too Many Requests: If rate limit is exceeded

## Internal Host API Endpoints

### Ping Hosts

**Endpoint:** `/api/ping_hosts`

**Method:** POST

**Authentication:** Required (logged-in users only)

**Description:** Checks the online status of one or more hosts using ICMP ping.

**Request Format:**
- JSON with the following structure:
  ```json
  {
    "host_ids": [1, 2, 3]
  }
  ```

**Headers:**
- `Content-Type: application/json`
- `X-CSRFToken`: CSRF protection token

**Response Format:**
- JSON with the following structure:
  ```json
  {
    "hosts": {
      "1": {
        "is_online": true,
        "response_time": 42.5,
        "error": null
      },
      "2": {
        "is_online": false,
        "response_time": null,
        "error": "Request timed out"
      }
    }
  }
  ```

**Error Responses:**
- 400 Bad Request: If request is malformed
- 401 Unauthorized: If user is not authenticated
- 403 Forbidden: If user lacks permission to ping these hosts

## Host Management Endpoints

While primarily HTML-based, these endpoints can be used programmatically:

### List Hosts

**Endpoint:** `/hosts/`

**Method:** GET

**Authentication:** Required (logged-in users only)

**Response Format:** HTML page with host list

### Add Host

**Endpoint:** `/hosts/add`

**Method:** GET (form), POST (submission)

**Authentication:** Required (users with `create_host` permission)

**Request Format (POST):**
- Form data with host details:
  - name
  - mac_address
  - ip_address (optional)
  - description (optional)
  - visible_to_roles (optional)
  - public_access (optional, requires `publish_host` permission)

**Response Format:**
- Redirect to host list with success/error message

### Edit Host

**Endpoint:** `/hosts/edit/<host_id>`

**Method:** GET (form), POST (submission)

**Authentication:** Required (host owner, admin, or users with `edit_hosts` permission)

**Request Format (POST):**
- Form data with updated host details

**Response Format:**
- Redirect to host list with success/error message

### Delete Host

**Endpoint:** `/hosts/delete/<host_id>`

**Method:** POST

**Authentication:** Required (host owner, admin, or users with `delete_hosts` permission)

**Request Format:**
- POST with CSRF token

**Response Format:**
- Redirect to referrer or host list with success/error message

## Security Considerations

1. **Public Access Tokens:**
   - Tokens are cryptographically generated using Python's `secrets` module
   - Minimum length of 32 characters
   - Tokens are validated to contain only letters and numbers
   - Each host has a unique token

2. **CSRF Protection:**
   - All POST endpoints require a valid CSRF token
   - CSRF tokens are rotated regularly

3. **Rate Limiting:**
   - Public endpoints are rate-limited to prevent abuse
   - Failed attempts are logged

4. **Permission System:**
   - Fine-grained permissions control access to hosts and features
   - Role-based visibility settings for hosts

5. **Logging:**
   - All access attempts and wake requests are logged with IP address information
   - Security events are separately logged for auditing

