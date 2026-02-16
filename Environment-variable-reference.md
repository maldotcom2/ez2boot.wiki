* TRUST_PROXY_HEADERS - Affects source IP address recognition within middleware - [true/false] Default true.
* CLOUD_PROVIDER - Cloud provider - [aws] Default aws.
* PORT - Listener port for ez2boot. Default 8000
* SCRAPE_INTERVAL - Interval for scraping cloud provider. Default 30s.
* INTERNAL_CLOCK - Interval for all other background workers. This should be kept low for good performance. Default 10s.
* TAG_KEY - Tag Key used to identify target servers, where the values are the server groups. Default ez2boot.
* AWS_REGION - AWS Region, AWS scrape specific. Default ap-southeast-2.
* USER_SESSION_DURATION - Duration for user UI authenticated session, not related to server session duration. Default 6h.
* LOG_LEVEL - Logging level - [debug/info/warn/error] Default info.
* ENCRYPTION_PHRASE - Encryption phrase used to derive an encryption key to encrypt user notification configs. Use a secret phrase. No default.
* RATE_LIMIT - Max number of requests per second allowed by each user of this application. Increase this value if you see errors in the console. Default 20.
* SHOW_BETA_VERSIONS - UI will show alert for beta releases and not just full releases - [true/false] Default true.


