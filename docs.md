# Documentation for PR #24

This pull request adds a `curl --fail http://localhost:4001/reservas` shell command under the "Check the app" section of `README.md`. The command lets a developer verify that the local API is running by checking the `/reservas` endpoint on the ms_reserva service (port 4001). The `--fail` flag causes curl to return a non-zero exit code when the server returns an HTTP error, making the command suitable for automated health checks.
