# Driver Application

The Driver App acts as the data producer in the system.

It is responsible for:
- Authenticating drivers
- Continuously sharing live GPS location
- Running background location tracking using Android foreground services
- Displaying assigned routes to the driver

Location sharing continues even when the app is closed, unless explicitly revoked by the Admin.

Full source code and setup instructions:
https://github.com/denimsahu/driver23
