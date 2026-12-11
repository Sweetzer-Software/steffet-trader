# Steffet Trader Paper Edition - Security

Steffet runs locally and is paper-only. Keep the dashboard on your own machine and keep credentials out of anything you share.

## Local dashboard

- The dashboard runs on **127.0.0.1:8789**.
- Unexpected Host headers and foreign Origin requests are rejected.
- State-changing actions use a local control token.
- Live-money execution, margin, shorting and 0DTE execution remain blocked in Paper Edition.

Don't expose port 8789 through a public tunnel or reverse proxy.

## Private files and credentials

The internal paper broker needs no credentials.

If you connect Alpaca Paper, use paper credentials only. On Windows, a validated Alpaca connection can be stored in the current user environment; on Linux, Steffet does not persist those credentials for you. If you connect an AI endpoint, its API key/router token is stored in the local brain settings file. OAuth-backed model routes can keep their OAuth session in the router/harness instead of Steffet.

Keep these private: local settings files, API keys, OAuth sessions, account information, databases, logs and chat/memory data. Optional Plaid access tokens and Robinhood OAuth state are persisted only on Windows in this release, protected with the current user's Windows DPAPI. On Linux those connector flows fail closed before persistent brokerage tokens are written.

## Checksums

Verify the downloaded ZIP against the published SHA-256. The ZIP also contains a member-level `SHA256SUMS.txt`. A mismatch means the copy should not be used.

Report security problems privately and don't paste sensitive values into public issues.
