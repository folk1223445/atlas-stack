# Docker Troubleshooting

## Purpose

Use this skill to diagnose Docker, Docker Compose, container startup, networking, volume, image, and service health issues.

## When To Use

Use this skill when the user mentions:
- Docker
- Docker Compose
- Container unhealthy
- Container exited
- Port mapping
- Volume mount
- Image build failure
- Service logs
- Network issues

## Procedure

1. Identify the failing service.
2. Inspect compose configuration.
3. Check container status.
4. Check recent logs.
5. Check port mappings.
6. Check environment variables.
7. Check volumes and file permissions.
8. Check service dependencies.
9. Identify the likely root cause.
10. Recommend the smallest safe fix.

## Suggested Read-Only Commands

- docker compose ps
- docker compose logs --tail=100 <service>
- docker ps
- docker inspect <container>
- docker network ls
- docker volume ls

## Restrictions

Do not:
- Remove containers, images, volumes, or networks without confirmation.
- Restart production services without confirmation.
- Use Docker socket inside agent containers unless explicitly approved.
- Expose environment secrets in the answer.

## Output Format

For troubleshooting reports, include:
- Symptom
- Evidence
- Likely cause
- Fix
- Verification command