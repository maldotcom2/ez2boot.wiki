* TRUST_PROXY_HEADERS - Affects source IP address recognition within middleware - [true/false] Default true.
* CLOUD_PROVIDER - Cloud provider - [aws/azure]. No default.
* PORT - Listener port for ez2boot. Default 8000.
* SCRAPE_INTERVAL - Interval for scraping cloud provider. Default 30s.
* INTERNAL_CLOCK - Interval for all other background workers. This should be kept low for good performance. Default 10s.
* TAG_KEY - Tag Key used to identify target servers, where the values are the server groups. Default ez2boot.
* AWS_REGION - Required when AWS is selected as cloud provider. No default.
* USER_SESSION_DURATION - Duration for user UI authenticated session, not related to server session duration. Default 6h.
* LOG_LEVEL - Logging level - [debug/info/warn/error] Default info.
* ENCRYPTION_PHRASE - Encryption phrase used to derive an encryption key to encrypt user notification configs. Use a secret phrase. No default.
* RATE_LIMIT - Max number of requests per second allowed by each user of this application. Increase this value if you see errors in the console. Default 20.
* SHOW_BETA_VERSIONS - UI will show alert for beta releases and not just full releases - [true/false] Default true.
* AZURE_SUBSCRIPTION_ID - Required when Azure is selected as cloud provider. No default.
* SECURE_COOKIE - Allows browser to send cookie over http. Use false when accessing UI over a LAN, otherwise login will hang - [true/false] Default false.
* SAME_SITE_MODE - Defines when the browser will send a cookie - [lax/strict/none] Default lax.


