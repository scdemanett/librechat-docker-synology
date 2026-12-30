# LibreChat Docker Compose for Synology

Docker Compose configuration for running LibreChat on Synology NAS using Portainer or Container Manager. This setup follows production-ready patterns with persistent data storage, healthchecks, and resource management.

## Features

- **Full-featured LibreChat setup** with MongoDB, Meilisearch, and Redis
- **Persistent data storage** outside containers for easy updates
- **Healthchecks** for all services
- **Resource limits** to prevent resource exhaustion
- **Security hardening** with no-new-privileges
- **Compatible with Portainer** and Synology Container Manager

## Prerequisites

- Synology NAS with Docker installed
- Portainer or Container Manager access
- At least one AI provider API key (OpenAI, Anthropic, or Google)

## Quick Start

### 1. Clone or Download

Clone this repository or download the files to your Synology NAS:

```bash
git clone https://github.com/yourusername/librechat-docker-synology.git
cd librechat-docker-synology
```

### 2. Configure Environment Variables

Copy the example environment file and edit it:

```bash
cp env.example .env
```

Edit `.env` and configure the following required variables:

- **DATA_PATH**: Set to your desired persistent data location (e.g., `/volume1/docker/librechat`)
- **TIMEZONE**: Your timezone (e.g., `America/New_York`)
- **MEILI_MASTER_KEY**: Generate with `openssl rand -base64 32`
- **JWT_SECRET**: Generate with `openssl rand -base64 32` (minimum 32 characters)
- **JWT_REFRESH_SECRET**: Generate with `openssl rand -base64 32` (minimum 32 characters)
- **CREDS_KEY**: Generate with `openssl rand -base64 32` (minimum 32 characters)
- **At least one AI provider API key**: OPENAI_API_KEY, ANTHROPIC_API_KEY, or GOOGLE_API_KEY
- **DOMAIN_CLIENT** and **DOMAIN_SERVER**: Your LibreChat URL (e.g., `http://your-nas-ip:3080`)

### 3. Create Data Directories ⚠️ REQUIRED

**IMPORTANT**: You must create these directories before deploying the stack, otherwise you'll get a "Bind mount failed" error.

Replace `${DATA_PATH}` with the actual path from your `.env` file (e.g., `/volume1/docker/librechat`).

**Option A: Via SSH (Recommended)**

SSH into your Synology NAS and run:

```bash
# Replace /docker/librechat with your actual DATA_PATH
mkdir -p /docker/librechat/mongodb
mkdir -p /docker/librechat/meilisearch
mkdir -p /docker/librechat/redis
mkdir -p /docker/librechat/librechat/logs
mkdir -p /docker/librechat/librechat/uploads
mkdir -p /docker/librechat/librechat/config
```

**Option B: Via File Station**

1. Open File Station on your Synology NAS
2. Navigate to the parent directory of your `DATA_PATH`
3. Create the folder structure manually:
   - `librechat/mongodb`
   - `librechat/meilisearch`
   - `librechat/redis`
   - `librechat/librechat/logs`
   - `librechat/librechat/uploads`
   - `librechat/librechat/config`

**Option C: Via Portainer (After First Deploy)**

If you prefer, you can create a temporary container to create the directories:

```bash
docker run --rm -v /volume1:/volume1 alpine sh -c "mkdir -p /volume1/docker/librechat/{mongodb,meilisearch,redis,librechat/{logs,uploads,config}}"
```

Adjust the paths according to your `DATA_PATH` setting.

### 4. Deploy with Portainer

1. Open Portainer
2. Go to **Stacks** → **Add Stack**
3. Name your stack (e.g., `librechat)
4. Paste the contents of `docker-compose.yml` or upload the file
5. Enable **Environment variables** and paste the contents of your `.env` file
6. Click **Deploy the stack**

### 5. Deploy with Container Manager

1. Open Container Manager
2. Go to **Project** → **Create**
3. Name your project (e.g., `librechat`)
4. Upload `docker-compose.yml` or paste its contents
5. Configure environment variables from your `.env` file
6. Click **Create**

### 6. Access LibreChat

Once all services are healthy, access LibreChat at:

```
http://your-nas-ip:3080
```

## Services

This setup includes the following services:

- **librechat**: Main LibreChat application (port 3080)
- **mongodb**: MongoDB 4.4 database for storing conversations and data (4.4 is used for compatibility with older CPUs that don't support AVX)
- **meilisearch**: Search engine for conversation search
- **redis**: Caching layer for improved performance

## Persistent Data

All data is stored outside containers in the `${DATA_PATH}` directory:

- `mongodb/` - MongoDB database files
- `meilisearch/` - Meilisearch index data
- `redis/` - Redis persistence data
- `librechat/logs/` - Application logs
- `librechat/uploads/` - User uploaded files
- `librechat/config/` - Configuration files

## Updating LibreChat

To update LibreChat to the latest version:

1. Stop the stack: `docker compose down` (or via Portainer/Container Manager)
2. Pull latest images: `docker compose pull`
3. Start the stack: `docker compose up -d` (or via Portainer/Container Manager)

Your data will persist through updates.

## Integration with n8n

LibreChat can be integrated with n8n using **MCP (Model Context Protocol)**. No special Docker networking configuration is required as MCP connections are handled at the application level.

### Setting up MCP Integration

1. Configure LibreChat's MCP settings in the LibreChat interface
2. Set up n8n workflows to interact with LibreChat via MCP
3. Both services can run independently - they communicate via HTTP/API calls

For detailed MCP setup instructions, refer to the [LibreChat MCP documentation](https://www.librechat.ai/docs/features/mcp).

## Configuration

### Environment Variables

Key environment variables in `.env`:

- **Server**: `HOST`, `PORT`, `DOMAIN_CLIENT`, `DOMAIN_SERVER`
- **Database**: `MONGO_DB`, `MONGO_URI` (auto-configured)
- **Security**: `JWT_SECRET`, `JWT_REFRESH_SECRET`, `CREDS_KEY`
- **Services**: `MEILI_MASTER_KEY`, `USE_REDIS`, `REDIS_URI` (auto-configured)
- **AI Providers**: `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`
- **Authentication**: `ALLOW_EMAIL_LOGIN`, `ALLOW_REGISTRATION`, etc.

### Custom Configuration

You can add a `librechat.yaml` configuration file in `${DATA_PATH}/librechat/config/` for advanced customization. See the [LibreChat configuration documentation](https://www.librechat.ai/docs/configuration/librechat.yaml) for details.

## Troubleshooting

### "Bind mount failed: '/docker/librechat/...' does not exist"

This error occurs when the directories specified in `DATA_PATH` don't exist. Docker requires directories to exist before mounting them.

**Solution**: Create the directories before deploying. See **Step 3: Create Data Directories** above.

Quick fix via SSH:
```bash
# Replace /docker/librechat with your actual DATA_PATH from .env
mkdir -p /docker/librechat/{mongodb,meilisearch,redis,librechat/{logs,uploads,config}}
```

### Services Not Starting

1. Check logs: `docker compose logs` (or via Portainer/Container Manager)
2. Verify environment variables are set correctly
3. Ensure data directories exist and have proper permissions
4. Check if ports are already in use

### MongoDB Exited with Code 132 - AVX CPU Requirement

**Error**: `MongoDB 5.0+ requires a CPU with AVX support, and your current system does not appear to have that!`

This error occurs on older Synology NAS models (and other older CPUs) that don't support AVX instructions. MongoDB 5.0+ requires AVX support.

**Solution**: This docker-compose.yml is already configured to use **MongoDB 4.4**, which is the last version that doesn't require AVX support. MongoDB 4.4 is fully compatible with LibreChat and is still supported.

If you see this error, ensure you're using the updated docker-compose.yml with `mongo:4.4` instead of `mongo:latest`.

**Note**: MongoDB 4.4 uses the `mongo` command (not `mongosh`) for the healthcheck, which is already configured correctly.

### MongoDB Unhealthy / Cannot Connect to MongoDB

If MongoDB is showing as unhealthy or LibreChat fails to start, check the following:

1. **Check MongoDB logs**: `docker compose logs mongodb` (or via Portainer)
   - Look for permission errors, initialization issues, or connection problems
   - Common errors: "Permission denied", "Cannot write to /data/db", "Address already in use"
   - **AVX error**: If you see "MongoDB 5.0+ requires a CPU with AVX support", ensure you're using `mongo:4.4` image

2. **Verify data directory permissions**:
   - MongoDB needs write access to `${DATA_PATH}/mongodb`
   - On Synology, ensure the directory has proper permissions
   - MongoDB runs as UID 999, so you may need to set ownership: `chown -R 999:999 ${DATA_PATH}/mongodb`

3. **Check if MongoDB is actually running**:
   - The healthcheck may fail if MongoDB is still initializing (first startup can take 30-60 seconds)
   - Check container status: `docker ps` or via Portainer
   - Note: LibreChat uses `service_started` for MongoDB (not `service_healthy`) so it will start once MongoDB container is running, even if healthcheck hasn't passed yet

4. **MongoDB healthcheck issues**:
   - If healthcheck keeps failing but MongoDB is actually working, you can temporarily disable it
   - MongoDB 4.4 uses the `mongo` command (not `mongosh`) for healthchecks
   - Alternative: Use a simpler TCP-based healthcheck if needed

5. **Verify `MONGO_URI` is correctly configured** (auto-configured in this setup as `mongodb://librechat-mongodb:27017/${MONGO_DB}`)

6. **If using existing MongoDB data**:
   - Ensure the data directory is from a compatible MongoDB version
   - Consider backing up and starting fresh if version mismatch
   - MongoDB data format can change between major versions

**Quick fix for permission issues via SSH:**
```bash
# Replace /docker/librechat with your actual DATA_PATH
sudo chown -R 999:999 /docker/librechat/mongodb
sudo chmod -R 755 /docker/librechat/mongodb
```

**If MongoDB healthcheck continues to fail but MongoDB works:**
You can modify the docker-compose.yml to use a simpler healthcheck or remove the healthcheck condition:
```yaml
# In librechat service, change from:
mongodb:
  condition: service_healthy
# To:
mongodb:
  condition: service_started
```

### Meilisearch Issues

- Verify `MEILI_MASTER_KEY` is set and matches in both librechat and meilisearch services
- Check Meilisearch logs: `docker compose logs meilisearch`

### Redis Connection Issues

- Verify Redis healthcheck is passing
- Check Redis logs: `docker compose logs redis`
- Ensure `USE_REDIS=true` and `REDIS_URI` is set (auto-configured in this setup)

## Resource Requirements

Minimum recommended resources:

- **CPU**: 2 cores
- **RAM**: 4GB (2GB for librechat, 1GB for mongodb, 512MB for meilisearch, 256MB for redis)
- **Storage**: 10GB+ for data (varies based on usage)

## Security Notes

- All services run with `no-new-privileges:true` for security
- JWT secrets should be strong and unique
- Consider using reverse proxy (nginx, Traefik) for HTTPS in production
- Keep your `.env` file secure and never commit it to version control

## Additional Resources

- [LibreChat Documentation](https://www.librechat.ai/docs)
- [LibreChat GitHub](https://github.com/danny-avila/LibreChat)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

## Support the project

This Docker Compose setup is free to use. If it's useful to you, you can support its development through [GitHub Sponsors](https://github.com/sponsors/scdemanett) or [Ko-fi](https://ko-fi.com/multimediality). Donations go to this project's developer, not to LibreChat.

## License

This Docker Compose configuration is provided as-is. LibreChat itself is licensed under its own terms.
