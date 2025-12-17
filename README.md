# Docker Helper - Claude Code Plugin

Expert Docker and container management assistant for Claude Code.

## Overview

Docker Helper transforms Claude into a containerization specialist that can help you build optimized Dockerfiles, orchestrate multi-container applications, troubleshoot container issues, and implement Docker best practices.

## Features

- **Dockerfile Optimization**: Create multi-stage builds with minimal image sizes
- **Docker Compose Orchestration**: Design and manage complex multi-container applications
- **Container Management**: Build, run, debug, and monitor containers efficiently
- **Image Optimization**: Reduce image sizes, implement layer caching, and security hardening
- **Network & Storage**: Configure container networking, volumes, and persistent storage
- **Security Best Practices**: Implement non-root users, vulnerability scanning, and secrets management
- **Performance Tuning**: Optimize build times, resource usage, and container performance
- **Troubleshooting**: Debug container failures, network issues, and performance problems

## Installation

### As a Claude Code Plugin

1. Clone this repository to your Claude plugins directory:
   ```bash
   git clone https://github.com/IncomeStreamSurfer/claude-docker-helper.git ~/.claude/plugins/docker-helper
   ```

2. The plugin will be automatically detected by Claude Code.

### As a Standalone Skill

Copy the `skills/docker-helper/SKILL.md` file to your project's `.claude/skills/` directory.

## Usage

Activate the Docker Helper skill when working with containers:

```
Use the docker-helper skill to create an optimized Dockerfile for my Next.js app
```

Or let Claude automatically detect Docker-related tasks:

```
I need to set up a docker-compose file with PostgreSQL, Redis, and my API
```

## Example Workflows

### Create Optimized Dockerfile

```
Create a production-ready Dockerfile for my Node.js application with multi-stage builds
```

Docker Helper will:
1. Analyze your application type and dependencies
2. Create a multi-stage Dockerfile
3. Optimize for layer caching
4. Add security hardening (non-root user)
5. Include health checks
6. Minimize final image size

### Set Up Multi-Container Application

```
Help me create a docker-compose.yml for a full-stack app with PostgreSQL, Redis, and Next.js
```

Docker Helper will:
1. Define services with proper dependencies
2. Configure health checks
3. Set up networking between services
4. Create volumes for data persistence
5. Add environment variable templates
6. Configure restart policies

### Debug Container Issues

```
My container keeps crashing. Help me debug it.
```

Docker Helper will:
1. Check container logs
2. Inspect container configuration
3. Verify resource limits
4. Test health checks
5. Check network connectivity
6. Suggest fixes with explanations

### Optimize Image Size

```
My Docker image is 2GB. Help me reduce it.
```

Docker Helper will:
1. Analyze current Dockerfile
2. Suggest multi-stage builds
3. Recommend alpine base images
4. Optimize layer caching
5. Add .dockerignore file
6. Show before/after size comparison

### Security Hardening

```
Make my Docker setup more secure
```

Docker Helper will:
1. Add non-root user
2. Implement read-only filesystems
3. Scan for vulnerabilities
4. Configure secrets management
5. Set up network isolation
6. Add security headers

## Best Practices

Docker Helper teaches and implements:

- **Multi-Stage Builds**: Separate build and runtime environments
- **Layer Caching**: Order instructions for optimal caching
- **Security First**: Non-root users, vulnerability scanning
- **Health Checks**: Implement proper container health monitoring
- **Resource Limits**: Set appropriate CPU and memory constraints
- **Version Pinning**: Use specific image versions, not 'latest'

## Common Use Cases

### Development Environment

Create consistent development environments with:
- Hot-reload for code changes
- Volume mounts for local development
- Database seeding scripts
- Debug configurations

### Production Deployment

Build production-ready containers with:
- Optimized image sizes
- Security hardening
- Health checks and monitoring
- Logging configuration
- Resource constraints

### CI/CD Integration

Integrate with CI/CD pipelines:
- GitHub Actions workflows
- GitLab CI pipelines
- Jenkins builds
- Automated testing in containers
- Registry pushing and tagging

### Microservices Architecture

Orchestrate microservices with:
- Service discovery
- Inter-service communication
- API gateways
- Load balancing
- Distributed tracing

## Supported Technologies

### Container Runtimes
- Docker Engine
- Docker Desktop
- Containerd
- Podman (compatibility mode)

### Orchestration
- Docker Compose
- Docker Swarm
- Kubernetes (deployment manifest generation)

### Container Registries
- Docker Hub
- Amazon ECR
- Google Container Registry
- Azure Container Registry
- GitHub Container Registry
- Private registries

### Base Images
- Alpine Linux
- Debian/Ubuntu
- Node.js
- Python
- Go
- Java
- .NET
- PHP
- Ruby
- Rust
- And more...

## Advanced Features

### Docker Swarm Deployment
Deploy and manage services across multiple nodes

### Kubernetes Integration
Generate Kubernetes deployment manifests from Docker Compose

### Build Optimization
- BuildKit features
- Cache mounts
- Secret mounts
- SSH forwarding

### Security Scanning
- Docker scan integration
- Trivy vulnerability scanning
- Base image recommendations

### Performance Monitoring
- Resource usage tracking
- Container stats
- Log aggregation
- Health check monitoring

## Configuration Examples

### Dockerfile Best Practices

```dockerfile
# Use specific versions
FROM node:18.17-alpine3.18

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001

# Optimize layer caching
COPY package*.json ./
RUN npm ci --only=production

# Copy application code
COPY --chown=nextjs:nodejs . .

# Use non-root user
USER nextjs

# Health check
HEALTHCHECK --interval=30s CMD node healthcheck.js

# Run application
CMD ["node", "server.js"]
```

### Docker Compose Template

```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      target: production
    environment:
      - NODE_ENV=production
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "3000:3000"
    restart: unless-stopped

  db:
    image: postgres:15-alpine
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  db_data:
```

## Troubleshooting

Docker Helper can diagnose and fix:

- Container startup failures
- Build errors and layer issues
- Network connectivity problems
- Volume mounting issues
- Resource exhaustion
- Permission errors
- Image pull failures
- Registry authentication issues

## Performance Tips

1. **Use Multi-Stage Builds**: Separate build dependencies from runtime
2. **Alpine Images**: Start with alpine base for smaller sizes
3. **Layer Caching**: Order COPY commands strategically
4. **BuildKit**: Enable for faster builds and better caching
5. **.dockerignore**: Exclude unnecessary files from build context
6. **Resource Limits**: Set appropriate memory and CPU limits
7. **Health Checks**: Implement proper health check endpoints

## Security Recommendations

1. **Scan Images**: Regularly scan for vulnerabilities
2. **Non-Root Users**: Always run containers as non-root
3. **Secrets**: Use Docker secrets or external vaults
4. **Network Isolation**: Use custom networks
5. **Read-Only Filesystems**: When possible
6. **Version Pinning**: Pin all image versions
7. **Update Regularly**: Keep base images current

## Integration

Works seamlessly with:

- **CI/CD**: GitHub Actions, GitLab CI, Jenkins, CircleCI
- **Cloud Platforms**: AWS ECS/EKS, Google Cloud Run/GKE, Azure ACI/AKS
- **Monitoring**: Prometheus, Grafana, Datadog, New Relic
- **Logging**: ELK Stack, Splunk, CloudWatch
- **Security**: Trivy, Snyk, Anchore

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

MIT License - see LICENSE file for details

## Author

Created by IncomeStreamSurfer

## Support

For issues or questions:
- Open an issue on GitHub
- Consult the SKILL.md documentation
- Ask Claude with the docker-helper skill activated

---

**Requirements**: Docker 20.10+ or Docker Desktop. Compatible with Docker Compose v2.
