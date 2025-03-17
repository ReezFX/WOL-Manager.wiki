### Wake-on-LAN Issues

If devices are not waking up:

1. Ensure the target device has WOL enabled in BIOS/UEFI
2. Verify the MAC address is correct
3. Check if your network allows broadcast UDP packets
4. If using Docker, ensure it's running in host network mode
5. Verify the target device supports Wake-on-LAN

### Host Visibility Issues

If users cannot see hosts:

1. Check that the user has the correct role assignment
2. Verify that the host's `visible_to_roles` field includes the user's role ID
3. For admin users, ensure they have both 'admin' and 'user' roles if needed
4. Check permission assignments in the user_roles table

### Database Issues

If you encounter database errors:

1. For Docker: Ensure the volume is properly mounted
2. For manual installation: Check file permissions
3. Run database initialization commands
4. Verify SQLite file exists and is accessible
