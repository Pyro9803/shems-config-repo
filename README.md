# SHEMS Configuration Repository

This repository contains configuration files for Smart Home Energy Management System microservices.

## Structure
```
├── application.yml           # Common configs for all services
├── application-dev.yml       # Dev environment common configs
├── application-prod.yml      # Prod environment common configs
├── {service}-{profile}.yml   # Service-specific configs
```

## Profiles

- **default**: Local development
- **dev**: Development environment
- **staging**: Staging environment
- **prod**: Production environment

## Security

- All sensitive values are encrypted
- Use `{cipher}` prefix for encrypted values
- Never commit plain-text passwords

## Usage

Services automatically fetch configs from this repo via Config Server.
