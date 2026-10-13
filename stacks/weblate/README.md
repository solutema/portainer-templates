# Weblate

Production-oriented Weblate stack for the Solutema Docker infrastructure. It
uses PostgreSQL for durable application data, Valkey for cache and task queues,
and the external Traefik `proxy` network for HTTPS ingress.

## Prerequisites

- A Docker host with Compose support.
- The external network configured in `NETWORK` (the default is `proxy`).
- Traefik entrypoints named `web` and `websecure`, the
  `https_redirection@file` middleware, and the `letsencrypt` certificate
  resolver.
- A public DNS record for `WEBLATE_SITE_DOMAIN` pointing to the Docker host.

## Deployment

Deploy the template from Portainer and replace every value marked `change-me`.
Use unique, randomly generated passwords for PostgreSQL and the Weblate
administrator. SMTP is optional, but it is required for password recovery and
notifications. The default console email backend prevents connection errors
when SMTP is not configured. To enable delivery, set `WEBLATE_EMAIL_BACKEND` to
`django.core.mail.backends.smtp.EmailBackend` and complete the SMTP fields.

The database and cache are available only on the internal backend network.
Only Weblate joins the Traefik network; no container port is published directly
on the host.

## Persistent data and backup

Back up all four named volumes before an upgrade. The PostgreSQL volume is the
authoritative database, while `/app/data` contains uploaded files and Git
repositories. A consistent backup should include a `pg_dump` and a snapshot of
the Weblate data volume taken during the same maintenance window.

The default PostgreSQL image is version 18 and therefore mounts the volume at
`/var/lib/postgresql`. Do not change this mount to `/var/lib/postgresql/data`
without following the PostgreSQL image migration guidance.

## Updates

The default images are pinned to known versions. Change one image tag at a
time, read the upstream release notes, back up the stack, redeploy, and verify
the Weblate health status and background task processing before proceeding.
