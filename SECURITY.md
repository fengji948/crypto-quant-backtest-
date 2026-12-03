# Security guidance

Do not put real exchange credentials, passphrases, access tokens, or private data in this repository. The example environment file contains empty placeholders only. Scripts use process environment variables; the example file is not loaded automatically.

If a credential is exposed, revoke or rotate it with the provider immediately. Removing a value from the current branch does not erase Git history, forks, or caches. Review access permissions and account activity. Do not post sensitive details in public issues or pull requests.

Use the historical backtesting scripts for evaluation. No live account or API credentials are required for those scripts. Order execution is disabled by default; never use a production key in a learning experiment.
