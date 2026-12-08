Messafy Infra

This repository describes how Messafy runs in production. It holds the deployment configuration for the VPS, while each application repository keeps its own code, Spring profiles and local development setup. No credentials are stored here.

Deployments use Kamal. The backend/ folder contains config/deploy.yml, which runs the backend API next to two accessories: MongoDB and a Cloudflare Tunnel. Traffic reaches the VPS only through the tunnel, so Cloudflare terminates HTTPS, cloudflared forwards requests to kamal-proxy, and kamal-proxy routes them to the backend over the internal Docker network. Only SSH is open on the VPS, and kamal-proxy runs without published ports because Docker bypasses the ufw firewall. Request bodies are limited to 1 MB, and the backend applies its own rate limits per client IP.

The backend repository deploys from GitHub Actions with the Deploy with Kamal workflow, started manually. It runs the tests, publishes a commit-tagged image to GHCR with Jib, checks out this repository and runs Kamal from backend/. Kamal starts the new container, waits for /actuator/health/readiness, which also checks MongoDB, and switches traffic without downtime. Run the workflow with setup checked the first time to boot kamal-proxy, MongoDB and the tunnel. Use kamal rollback to return to a previous version.

Configure the `PRODUCTION` environment of the backend repository. It needs the `VPS_HOST` and `VPS_USER` variables, `APP_FRONTEND_URL`, `APP_PUBLIC_BASE_URL`, `EMAIL_FROM` and the `OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_RESOURCE_ATTRIBUTES` and `MANAGEMENT_TRACING_SAMPLING_PROBABILITY` variables, plus the `VPS_SSH_PRIVATE_KEY`, `VPS_SSH_KNOWN_HOSTS`, `MONGO_ROOT_PASSWORD`, `JWT_SECRET`, `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `OTEL_EXPORTER_OTLP_HEADERS` and `TUNNEL_TOKEN` secrets. The workflow stops before deploying if any of them is missing. The .kamal/secrets file maps those values for Kamal and builds `MONGO_URI` from the MongoDB password; it contains only variable names.

In Cloudflare, point the tunnel's public hostname to http://kamal-proxy:80, and enable Always Use HTTPS. The VPS needs Docker and an SSH user in the docker group; Kamal creates everything else on the first deploy.

MongoDB stores its data in ~/messafy-backend-mongo/data on the VPS and is reachable only inside the Docker network as messafy-backend-mongo:27017. It never publishes a port. Backups are not configured yet, so take a mongodump and copy it off the VPS before relying on production data.

Keep one folder per deployed application. A future frontend deployment on the same VPS would add frontend/config/deploy.yml and its own .kamal/secrets.
