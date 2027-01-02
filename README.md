# Logs

Logs is a workspace for searching application logs. The web app in this checkout accepts and displays real events; see [web setup and the sender contract](apps/web/README.md). Android, Windows, and metric correlation are still at the sample-data milestone.

## Downloads

[Latest release](https://github.com/everyonesoftware/logs/releases/latest)

See [release setup and verification](docs/RELEASING.md) for the CI pipeline and first publication.

## Sample investigation (native clients)

1. Search for `req-74a2` to find the steps of a failed Music library request.
2. Clear the filters and use the metric spike to show Music events between 14:30 and 14:35 UTC.
3. Open `GET /api/library returned 504` to inspect its source and request ID.

The native clients and web browser tests share `contracts/sample.json`. `mockups/Logs.html` is the original interaction study, not the web app.
