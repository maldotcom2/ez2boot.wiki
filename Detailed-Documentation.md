## User Management
### Creating and managing users
As part of initial app setup, an administrator user is created. This administrator user can then create further user accounts from Menu > Admin Panel > User Management > Add User. Here you can create local users and LDAP users. LDAP will be greyed out if an LDAP configuration is not present. 

This section also allows an administrator to set user authorisation. 

### User authorisation and RBAC
The user management section allows an administrator to set user authorisation. However an admin cannot change their own authorisation. 
Options for each user are:
* Active - The user is enabled. Inactive users cannot use the app.
* Admin - The user is granted administrator role. Is unselected, user has a standard "user" role.
* API - The user can operate ez2boot via the API using basic authentication. This is suitable for automation and is only available for local users.
* UI - The user can access the UI interactively. For most users, this should be enabled.

### Authentication methods (local, LDAP, OIDC)
Local users authenticate against ez2boot directly. The user's password is hashed and stored in the database, and users can of course change their own password. There is no forgot password feature, so if a user forgets their password, the account should be deleted and recreated by an administrator.

LDAP users authenticate against an external directory service, typically a self hosted Microsoft Active Directory. 

OIDC users authenticate against an external cloud based service, typically Microsoft Entra ID (Azure AD).

### MFA
Multifactor Authentication is a per-user configuration for Local and LDAP users, and supports OTP apps such as Microsoft Authenticator or Google Authenticator, where users must scan a QR code with their mobile device. This can be managed by each user, via the user settings (Menu > Settings > MFA). Users will be prompted for their 6 digit code on each login. MFA is not supported for OIDC users, as it is expected that MFA would be implemented by the corporate identity provider during the login redirection. It is not possible to force local/LDAP users to enrol in MFA, so if this is mandatory, OIDC with corporate MFA is the best option.

## Notifications
### Supported notification channels
Notifications are used to inform users about the status of their server sessions. Notification content and scheduling is standardised, however users can select by what medium they want to receive notifications - or not at all. An administrator may choose to supply configurations for users to apply, but administrators cannot override user configurations. Supported notification channels are:
* Email (Authentication optional)
* Microsoft Teams (Power automate workflow)
* Telegram (Bot)

### Setting up notifications per user
Once logged in as a user, select Menu > Settings > Notifications. From the drop-down, choose an option and populate the form. It may be necessary to research how to prepare the chosen service to receive notifications from ez2boot, but this is beyond the scope of this guide. Click "Save" when done. Delete the configuration to stop receiving notifications. Only one notification channel can be selected per user. Setting up a second notification channel will overwrite the existing configuration.

## Server Sessions
The overriding principle of ez2boot is individual servers, grouped by use case. For example, a development web server and development database server might be in the same group, because they're used together. When a user requests a server session for that group, both the servers in that group are powered on. If separation is required, the servers must be tagged with different tag values.
### Background workers
There are background workers which manage the state of ez2boot in relation to the cloud provider. When a server session is created in ez2boot, is it simply a crud operation to insert the request in the local database. The server boot process is asynchronous, and two background workers are responsible for what happens next.
* Manage worker - Responsible for starting and stopping cloud servers based on session state. Operates on a ticker, with the frequency controlled by the environment variable `INTERNAL_CLOCK`. Setting this value to a shorter interval (eg 5s) will make ez2boot action work quicker at the expense of more load.
* Scrape worker - Responsible for scraping latest state from the cloud provider and loading it into ez2boot. Operates on a ticker, with the frequency controlled by the environment variable `SCRAPE_INTERVAL`. Setting this value to a shorter interval (eg 5s) will make ez2boot update current server state quicker at the expense of more load and more frequent polling to the cloud provider. When a server is online in the cloud console, but not yet updated in ez2boot, it is because the update will be processed on the next tick.

For a good user experience, keep both of these intervals quite short.

### User notifications
Users who have opted into notifications will receive periodic notifications about their server session states. Only the session owner is notified. The message content is not customisable and neither are the triggers/intervals. Notifications trigger on the following conditions:
* All members of the server group have booted and are in operational state.
* Session for server group is nearing expiry - this is a reminder for the user to extend if they want to.
* Session has expired - session extension is no longer possible and servers are in the process of shutting down.
* All members of the server group have shut down - this is the final message after a server session is finalised.

## LDAP Integration
### Configuration steps
* Create a service account in Active Directory, no special permissions required.
* Ensure the ez2boot host has access to the domain controller on the intended port. Both LDAP and LDAPS is supported (389/636).
* Login to ez2boot as an administrator. Menu > Admin Panel > External Auth. From the drop down, select LDAP. Populate the form and click Save. There is a built-in Test which simply checks whether it's possible to bind to the service account. Ensure that is successful.
### User provisioning
LDAP requires manual user provisioning. There is no auto provisioning or group-based authorisation control. From the User Management section of Admin Panel, select Add User > LDAP. Search for the intended user by UPN. The search function will wildcard search but it will only return the first result, so you may need to be specific with the full UPN if you're searching a large directory. Once the intended user is displayed, click Add User. The user will be added to the User Management display as a standard UI user.

## OIDC/SSO Integration
### Configuration steps
In Entra ID / Azure AD: 
* Create an Enterprise Application. Add your desired users/groups to this Enterprise Application, via the Manage menu.
* Go to App Registrations and register the Enterprise Application
* Still within App Registrations, add a client credential/secret. Note the `secret` value, `client ID`, and `tenant ID`. At time of writing, these values are all visible from the App Registrations screen.

In ez2boot:
* Login as an administrator. Menu > Admin Panel > External Auth. From the drop down, select OIDC. Populate the form as below:
* Issuer URL: https://login.microsoftonline.com/{tenant ID}/v2.0
* Client ID: {client ID}
* Client Secret: {secret}
* App URL: The URL you use to access ez2boot, with no paths or trailing slashes
### User Provisioning
OIDC integration has just-in-time provisioning. Users are created in ez2boot when the OIDC user first logs in. Users are created as a standard UI user.
## Environment Variable Reference

## Upgrading

## Troubleshooting


