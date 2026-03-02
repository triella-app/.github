# Deploy automàtic a la Raspberry Pi amb GitHub Actions

Aquesta guia explica com configurar el deploy automàtic a la Raspberry Pi via GitHub Actions + Tailscale perquè cada merge a `main` desplegui el projecte immediatament.

El **backend** ja ho té configurat. Els repos de frontend (web-app, etc.) poden seguir els mateixos passos.

## Secrets (ja configurats al backend)

Els tokens i claus necessaris ja estan als secrets del repositori **backend**. Per cada nou repositori que vulguis desplegar a la Pi, has de **copiar els mateixos secrets** al nou repo.

**Pas:** A GitHub, ves a `triella-app/backend` → Settings → Secrets and variables → Actions. Els valors que necessites (per copiar-los al frontend) són:

| Secret                | Descripció                                      |
|-----------------------|-------------------------------------------------|
| `TS_OAUTH_CLIENT_ID`  | OAuth client ID de Tailscale                    |
| `TS_OAUTH_SECRET`     | Secret de l'OAuth client de Tailscale           |
| `PI_HOST`             | `triella-raspi` (MagicDNS) o IP Tailscale       |
| `PI_USER`             | `triella-raspi-user`                            |
| `PI_SSH_KEY`          | Clau privada SSH per connectar a la Pi         |

### Afegir els secrets a un nou repo

1. Obre el repositori (ex: `triella-app/web-app`)
2. Settings → Secrets and variables → Actions
3. New repository secret
4. Afegeix cadascun amb el **mateix nom** i el **mateix valor** que al backend (pots copiar-los des del backend si tens accés)

> **Nota:** La clau SSH (`PI_SSH_KEY`) ha d'estar ja afegida a la Pi (al `~/.ssh/authorized_keys` del usuari). Si vas generar la clau per al backend, la mateixa clau serveix per tots els repos.

## Workflow de deploy

Crea el fitxer `.github/workflows/deploy.yml` al teu repositori amb el següent contingut:

```yaml
name: Deploy to Pi

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Connect to Tailscale
        uses: tailscale/github-action@v4
        with:
          oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
          oauth-secret: ${{ secrets.TS_OAUTH_SECRET }}
          tags: tag:ci
          ping: ${{ secrets.PI_HOST }}

      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.PI_HOST }}
          username: ${{ secrets.PI_USER }}
          key: ${{ secrets.PI_SSH_KEY }}
          script: |
            set -e
            cd ~/EL_TEU_PROJECTE
            git pull origin main
            docker compose pull
            docker compose up -d --build
```

### Adaptar el script per al teu projecte

Substitueix `~/EL_TEU_PROJECTE` pel directori del projecte a la Pi (ex: `~/web-app` per al frontend web).

**Si el projecte usa Docker:**
- Mantenir `docker compose pull`, `docker compose up -d --build` tal qual.

**Si el projecte no usa Docker encara** (ex: frontend amb Vite que només fa build estàtic):
- Adapta les comandes. Exemple per a un frontend amb yarn:
  ```yaml
  script: |
    set -e
    cd ~/web-app
    git pull origin main
    yarn install --frozen-lockfile
    yarn build
    # Aquí caldrà un servidor estàtic (nginx, etc.) o afegir Docker al projecte
  ```

**Per al backend** (referència), s'afegeix també la migració Alembic:
```yaml
docker compose exec -T api uv run alembic upgrade head
```

## Prerequisits a la Pi

Abans que el deploy funcioni, el projecte ha d'estar clonat a la Pi:

```bash
ssh triella-raspi-user@triella-raspi
cd ~
git clone <url-del-repositori> web-app   # o el nom que correspongui
cd web-app
# Configurar .env si cal
# docker compose up -d   # si usa Docker
```

## Resum ràpid per al frontend

1. Copiar els 5 secrets del backend al repo del frontend.
2. Crear `.github/workflows/deploy.yml` amb el workflow (adaptant `~/web-app` i les comandes si no usa Docker).
3. Clonar el projecte a la Pi si encara no hi és.
4. Fer merge a main → deploy automàtic.
