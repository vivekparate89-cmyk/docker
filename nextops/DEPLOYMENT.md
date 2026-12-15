# NextOps Docker Deployment

This deployment runs PostgreSQL, the query API, the ingestion API, and the dashboard with Docker Compose.

## GitHub Actions deployment

The workflow at `.github/workflows/nextops-deploy.yml`:

1. Builds the dashboard and runs `npm run build`.
2. Builds and pushes three images to GHCR using the commit SHA.
3. Copies `nextops/docker-compose.yml` to the deployment VM.
4. Pulls and starts the services with Docker Compose.

### Required GitHub secrets

- `DEPLOY_HOST`: VM hostname or IP address.
- `DEPLOY_USER`: SSH username.
- `DEPLOY_SSH_KEY`: private SSH key for that user.
- `DEPLOY_PORT`: SSH port (normally `22`).
- `DATABASE_URL`: PostgreSQL URL used by both APIs.
- `POSTGRES_PASSWORD`: PostgreSQL password.

Optional GitHub repository variables:

- `POSTGRES_USER` (default `nextops`)
- `POSTGRES_DB` (default `nextops`)

The `DATABASE_URL` must match the PostgreSQL container values. For example:

```text
postgresql://nextops:replace-with-a-strong-password@postgres:5432/nextops
```

URL-encode special characters in the password.

### VM requirements

- Ubuntu/Debian with Docker Engine and Docker Compose v2.
- The deploy SSH user must be able to run `docker compose` without `sudo`.
- Ports `80`, `8000`, and `8001` must be allowed by the VM firewall.
- The VM must be able to pull images from GitHub Container Registry.

Push to `main` to deploy. You can also run the workflow manually from the GitHub Actions tab.

## Manual deployment

```bash
cd nextops
cp .env.example .env
# Edit .env with production values.
docker compose pull
docker compose up -d --wait
docker compose ps
```

The dashboard is available on port `80`; query API on `8000`; ingestion API on `8001`.
