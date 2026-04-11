## Intro
This guide builds on the [Quick Start Guide](https://github.com/maldotcom2/ez2boot/wiki/Quick-Start-Guide), which should be the starting point for deploying ez2boot in the first instance.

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
* Local users authenticate against ez2boot directly. The user's password is hashed and stored in the database, and users can change their own password. There is no forgot password feature, so if a user forgets their password, the account should be deleted and recreated by an administrator.
* LDAP users authenticate against an external directory service, typically a self hosted Microsoft Active Directory. 
* OIDC users authenticate against an external cloud based service, typically Microsoft Entra ID (Azure AD).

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

Note that when you return to the config view in ez2boot, the bind password will appear blank. This is a security measure. The bind password is still stored and usable. If you want to update the configuration, you need to re-enter the bind password before saving.

### User provisioning
LDAP requires manual user provisioning. There is no auto provisioning or group-based authorisation control. From the User Management section of Admin Panel, select Add User > LDAP. Search for the intended user by UPN. The search function will wildcard search but it will only return the first result, so you may need to be specific with the full UPN if you're searching a large directory. Once the intended user is displayed, click Add User. The user will be added to the User Management display as a standard UI user.

## OIDC/SSO Integration
### Configuration steps
In Entra ID / Azure AD: 
* Create an Enterprise Application. Add your desired users/groups to this Enterprise Application, via the Manage menu.
* Go to App Registrations and register the Enterprise Application
* Within App Registrations, add a client credential/secret. Note the `secret` value, `client ID`, and `tenant ID` so they can be added to ez2boot in the next steps. At time of writing, these values are all visible from the App Registrations screen. 
* Within App Registrations, add a "web" redirect URL. The URL should be `{App URL}/ui/auth/oidc/callback`. The App URL is the address you use to access ez2boot. For example if you were testing in localhost it would be `http://localhost:8000/ui/auth/oidc/callback`.

In ez2boot:
* Login as an administrator. Menu > Admin Panel > External Auth. From the drop down, select OIDC. Populate the form as below:
* Issuer URL: https://login.microsoftonline.com/{tenant ID}/v2.0
* Client ID: {client ID}
* Client Secret: {secret}
* App URL: The URL you use to access ez2boot, with no paths or trailing slashes. Must match the App URL provided in App Registrations, minus the callback path. For example if you were testing in localhost on the default port, it would be `http://localhost:8000`.
* Click Save and then use the Test button to verify the Issuer URL is reachable. The Test does not check credential validity.
* IMPORTANT: You must restart the ez2boot container before the OIDC config will be usable. This needs to be done after any modifications to the config as well. Once restarted, a "Login with SSO" button will be visible on the login page. OIDC users who logout from ez2boot are logged out from the app only, and their browser session with the IDP will persist.

Note that when you return to the config view in ez2boot, the client secret will appear blank. This is a security measure. The secret is still stored and usable. If you want to update the configuration, you need to re-enter the secret value before saving.

### User Provisioning
OIDC integration has just-in-time provisioning. Users are created in ez2boot when the OIDC user first logs in. Users are created as a standard UI user.
## Environment Variable Reference
For a full list of environment variables which can be used to tweak the behaviour of ez2boot, see [Environment-Variable-Reference](https://github.com/maldotcom2/ez2boot/wiki/Environment-Variable-Reference)

## Logging
### Audit
All user actions and some user triggered system actions are recorded in an immutable audit log. This log is searchable across many dimensions, and is available to administrator users at Menu > Admin Panel > Audit Log. Currently there is no way to export events to file.
### Application
Application logging is accessible via CLI on the docker host: `docker logs ez2boot`. All activity will be logged here and will provide a more comprehensive view of application activity than Audit logs, including detailed error messages. Default log level is info, but it may be helpful to change this to debug especially to gain more insight into the actions of the background workers.

## Security
### Rate Limiting
There are two rate limiters, one for public routes such as login operations, and one for private routes requiring authentication. The public routes are the attack surface and therefore a conservative rate limit is applied per-IP. The private rate limiter allows higher throughput for proper application operation. These are both adjustable via environment variables.

### Hashing
Passwords for local users are hashed using argon2id which is a modern hashing algorithm.

### Encryption
Some data which is stored in ez2boot is sensitive. This data is encrypted at rest using AES-GCM and a user managed passphrase. This ensures that if the database or database backup falls into the wrong hands, sensitive data will not be readable. This is considered defence in depth, and is in addition to best practice disk encryption on the docker host, and https for encryption in transit. Data which is encrypted:
* User notification configurations
* LDAP password
* OIDC secret

### Phrase Rotation
There is a mechanism to rotate the encryption passphase within ez2boot. This feature will decrypt all encrypted values and re-encrypt them using a key derived from the supplied phrase. The process is as follows:
* It is recommended to backup the sqlite database before doing this. 
* Open Phrase Rotation from the ez2boot UI. From an admin account, Menu > Admin Panel > Phrase Rotation.
* Acknowledge the warning and set a new phrase. The re-encryption operation is atomic - either it succeeds fully, or fails cleanly. 
* Once complete, immediately set the new phrase against the environment variable `ENCRYPTION_PHRASE` and restart the ez2boot container. 
* Login and check any notification config. If it loads, the process was successful.

### User termination
If there is a need to immediately revoke user access to ez2boot, you can toggle the "Active" user control off. Even if the user is logged in, the next request will return forbidden. This is equally relevant for external auth users, as ez2boot does not poll the IDP for each request, only on initial login.

## Upgrading
### Notification
By default, you will be notified via a small nag at the top of the ez2boot dashboard when a new version is available, and more information is available on the about page. This feature works by polling Github periodically to check for new versions. You can block internet access with no ill effects other than the loss of the new version notification in the UI. You can opt-out of receiving notifications for beta versions via environment variables, if you want.

### Upgrade Process 
Upgrading is simply a process of changing the docker compose yaml to reference the latest version. It is strongly discouraged to use :latest in production, as this will auto-upgrade any time the docker host is restarted, where a new version is available. This is not a controlled or recommended approach. Instead, set a specific version, eg `image: maldotcom2/ez2boot:1.0.0-beta.5`. To upgrade to beta.6, set the image as `image: maldotcom2/ez2boot:1.0.0-beta.6` and run `docker compose up -d`. This will replace the container using the new container image, while preserving data as the data is stored separately. While schema migration is handled internally when the new container image runs for the first time, there is always some risk. It is strongly recommended to perform a backup of the sqlite database before upgrading, so you have a rollback option. That process is beyond the scope of this guide. After an upgrade, there may be some cache issues causing missing buttons, or odd behaviour. Try pressing ctrl + F5 for a hard refresh.

## Troubleshooting
### Locked out
If you have lost access to all administrator accounts for ez2boot, you will need to trigger the first time user creation process. This process is invoked when the app starts and detects no users in the database. You can either:
* Connect to the database with a tool such as DB Browser and delete the user table, then restart ez2boot.
* Alternatively, you can just delete the entire database or data directory and start over. Of course, this will result in the loss of all config and audit logs.

If your instance of ez2boot is internet facing, it is recommended to take it offline while this process is undertaken.

### 429 errors
See rate limiting

## FAQ
Q: Is there any telemetry included in ez2boot?

A: No, absolutely none. The only outside call ez2boot makes is to Github to check for new versions. Although this can be blocked.

