# Docker Compose + MinIO

Deploy the Monte Carlo Generic Agent with [Docker Compose](https://docs.docker.com/compose/) using [MinIO](https://min.io/) for S3-compatible object storage.

## Prerequisites

1. [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) installed.
2. An agent token (`mcd_id` and `mcd_token`) from Monte Carlo — see [Create and Register a Generic Agent](https://docs.getmontecarlo.com/docs/generic-agent-platforms). To authenticate with an OAuth client instead, use the [minio-oauth](../minio-oauth/README.md) example.

## Quick Start

### 1. Configure

Copy the example environment file and fill in your values:

```bash
cp .env.example .env
```

Edit `.env` and set:

- `BACKEND_SERVICE_URL` — in the Monte Carlo app, go to **Account Information > Agent Service** and copy the **Public endpoint**.
- `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` — credentials for MinIO.

Optionally set `AGENT_IMAGE_TAG` to pin the agent image to a specific version (e.g. `0.0.8-generic`). If unset, defaults to `latest-generic`.

Docker Compose automatically reads `.env` when you start the stack.

### 2. Create the token file

[Register a new Generic Agent](https://docs.getmontecarlo.com/docs/generic-agent-platforms) in Monte Carlo and generate a key to obtain your `mcd_id` and `mcd_token`, then:

```bash
mkdir -p secrets/integrations
cat > secrets/token.json << 'EOF'
{"mcd_id": "<YOUR_MCD_ID>", "mcd_token": "<YOUR_MCD_TOKEN>"}
EOF
chmod 600 secrets/token.json
```

### 3. Start all services

```bash
docker compose up -d
```

This starts MinIO, automatically creates the storage bucket, and launches the agent.

### 4. Verify

Check that the agent is running:

```bash
docker compose logs -f mcd-agent
```

Test that the agent can communicate with the Monte Carlo platform:

```bash
curl -s -X POST http://localhost:8080/api/v1/test/reachability
```

A successful response contains `"ok": true`.

You can also browse the MinIO Console at http://localhost:9001 (log in with your configured `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD`) to inspect the storage bucket.

> **Note:** MinIO with default credentials is suitable for development and testing only. For production deployments, configure MinIO with proper credentials and TLS, or use a cloud-native storage service.

> **Note:** MinIO no longer publishes public container images, so these examples use the MinIO build from
> [Chainguard](https://images.chainguard.dev/directory/image/minio/overview). One image serves both the server
> and the `mc` client that creates the bucket. It runs as a non-root user, so a `minio-data` volume created by
> an older image needs `chown -R 65532:65532 /data` before it will start.

## Adding Integration Credentials

Place integration credential files in `./secrets/integrations/`. They are mounted read-only into the container at `/etc/secrets/integrations/`.

See the [Self-Hosted Credentials](https://docs.getmontecarlo.com/docs/self-hosted-credentials) documentation for the JSON format for each integration type.

After adding the files, restart the agent:

```bash
docker compose restart mcd-agent
```

Then register the integration in Monte Carlo using the CLI:

```bash
montecarlo integrations add-self-hosted-credentials-v2 \
  --connection-type <integration> \
  --self-hosted-credentials-type FILE \
  --file-path /etc/secrets/integrations/<integration>.json \
  --name <connection_name>
```

## Teardown

```bash
docker compose down -v
```
