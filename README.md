# meilisearch-docker-render

Meilisearch for turismo-piaui, deployed by Dokploy from `docker-compose.yml`. Every push to `main` redeploys.

## Upgrade

1. Change the image tag in `docker-compose.yml` and push to `main`.
2. `MEILI_UPGRADE_DB=true` migrates the data in the `meili_data` volume on startup.
3. Check `GET /tasks?types=upgradeDatabase` succeeded and site search returns results.

If the upgrade fails: delete the `meili_data` volume, redeploy, and reindex every collection from the Strapi Meilisearch plugin. Strapi is the source of truth.

## Run locally

```bash
MEILI_MASTER_KEY=local-master-key docker compose up
```
