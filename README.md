# Bosconsulting WordPress Site

This repository contains the dockerized WordPress site for Bosconsulting.

## Project Structure

```
bosconsulting.lt/
├── html/                    # WordPress files
│   ├── wp-content/         # Themes, plugins, uploads
│   ├── wp-config.php       # WordPress configuration
│   └── ...                 # Other WordPress core files
├── nginx/                  # Nginx configuration
│   ├── nginx.conf         # Main nginx config
│   └── conf.d/            # Server configurations
├── Dockerfile             # WordPress container definition
├── docker-compose.yml     # Multi-service orchestration
├── .dockerignore          # Docker build exclusions
└── README.md              # This file
```

## Services

- **WordPress**: Main application (PHP 8.1 + Apache)
- **Nginx**: Reverse proxy and static file server
- **Redis**: Caching layer
- **phpMyAdmin**: Database management interface

## Prerequisites

- Docker and Docker Compose installed
- External MySQL database (not included in this setup)

## Quick Start

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd bosconsulting.lt
   ```

2. **Configure database connection**:
   Update the database credentials in `docker-compose.yml`:
   ```yaml
   environment:
     - WORDPRESS_DB_HOST=your-db-host:3306
     - WORDPRESS_DB_NAME=your-db-name
     - WORDPRESS_DB_USER=your-db-user
     - WORDPRESS_DB_PASSWORD=your-db-password
   ```

3. **Build and start services**:
   ```bash
   docker-compose up -d --build
   ```

4. **Access the application**:
   - WordPress site: http://localhost
   - phpMyAdmin: http://localhost:8081

## Deployment to Dokploy

1. **Prepare for deployment**:
   - Ensure your external MySQL database is accessible
   - Update database credentials in `docker-compose.yml`
   - Configure domain settings in nginx configuration

2. **Deploy to Dokploy**:
   - Connect your GitHub repository to Dokploy
   - Set up the deployment pipeline
   - Configure environment variables for database connection

## Configuration

### WordPress Configuration

The WordPress configuration is in `html/wp-config.php`. Key settings:
- Database connection parameters
- Security keys and salts
- Debug settings

### Nginx Configuration

- Main config: `nginx/nginx.conf`
- Site config: `nginx/conf.d/default.conf`

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| WORDPRESS_DB_HOST | Database host | external-db:3306 |
| WORDPRESS_DB_NAME | Database name | bosconsulting |
| WORDPRESS_DB_USER | Database user | bos |
| WORDPRESS_DB_PASSWORD | Database password | P@ssB0s2 |

## Volumes

- `wordpress_uploads`: WordPress uploads directory
- `wordpress_plugins`: WordPress plugins
- `wordpress_themes`: WordPress themes (including custom Pixify theme)
- `redis_data`: Redis persistent data

## Custom Theme

The site uses a custom theme called "Pixify" located in `html/wp-content/themes/pixify/`.

## Security Notes

- Database credentials are exposed in docker-compose.yml for development
- For production, use environment variables or secrets management
- SSL/TLS termination should be configured at the load balancer level
- Regular security updates should be applied to all containers

## Maintenance

### Backup
- Database: Use your preferred MySQL backup solution
- Files: Backup the `html/wp-content/uploads/` directory

### Updates
- WordPress core: Update the base image in Dockerfile
- Plugins/Themes: Update files in the respective directories
- Container updates: Rebuild with `docker-compose up -d --build`

## Troubleshooting

### Common Issues

1. **Database connection errors**:
   - Verify database credentials
   - Ensure database host is accessible
   - Check firewall settings

2. **Permission issues**:
   - Ensure proper file permissions on WordPress files
   - Check volume mount permissions

3. **Nginx configuration errors**:
   - Validate nginx configuration syntax
   - Check upstream server connectivity

### Logs

View container logs:
```bash
docker-compose logs -f wordpress
docker-compose logs -f nginx
docker-compose logs -f redis
```

## Development

For local development:
1. Use the same docker-compose.yml
2. Mount local files for live editing
3. Use volume mounts for persistent data

## Production Considerations

- Use a proper reverse proxy (Traefik, Nginx, etc.)
- Implement SSL/TLS certificates
- Set up monitoring and logging
- Configure backup strategies
- Use secrets management for sensitive data
- Implement health checks and auto-restart policies
