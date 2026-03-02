# Triella .github Repository

Aquest repositori conté la configuració i recursos compartits per a tots els repositoris de Triella a GitHub. Inclou plantilles, workflows, polítiques comunes i **aquesta guia de desenvolupament i desplegament**, que us ha de servir per connectar els vostres projectes (frontend, apps mòbils, etc.) i desplegar-los a la Raspberry Pi, de la mateixa manera que s'ha fet amb el backend.

---

## Accés a la xarxa: Tailscale VPN

Per treballar amb la infraestructura de Triella i connectar-vos als serveis desplegats a la Raspberry Pi, cal estar a la mateixa xarxa virtual.

**Heu de demanar que us enviïn una invitació a Tailscale.** Contacteu l'equip de manteniment de Triella amb el vostre correu electrònic perquè us afegeixin a la xarxa. Un cop connectats, podreu accedir a tots els recursos (API, bases de dades, etc.) mitjançant el hostname `triella-raspi`.

> **Nota:** Instal·leu [Tailscale](https://tailscale.com/download) al vostre ordinador i assegureu-vos d'estar connectats abans de provar accedir als serveis.

---

## Guia de desenvolupament i desplegament

Aquesta secció explica com configurar els vostres projectes per desenvolupar localment amb Docker i desplegar-los a la Raspberry Pi, seguint el mateix patró que el backend.

### Requisits generals

- **Docker i Docker Compose** — per executar els projectes en contenidors
- **Tailscale** — per accedir a la Raspberry Pi i als serveis desplegats (un cop tingueu accés)
- **SSH** — per connectar-vos a la Raspberry Pi

### Desenvolupament local amb Docker

Cada projecte (backend, frontend, etc.) hauria de tenir:

1. **Un `Dockerfile`** que defineixi com es construeix la imatge
2. **Un `docker-compose.yml`** per aixecar els serveis necessaris (app, bases de dades, etc.)
3. **Un fitxer `.env.example`** amb les variables d'entorn necessàries (sense valors secrets)
4. **Un `Makefile`** (opcional però recomanat) amb comandes com `make up`, `make down`, `make logs`

Exemple del backend:
- `docker compose up -d` — aixeca API + PostgreSQL
- `docker compose logs -f api` — mostra els logs
- `docker compose down` — atura tot

Per al **frontend/web-app**: podeu servir un contenidor que executi un servidor estàtic (nginx) amb el build, o bé un servidor de desenvolupament (Vite) depenent de si esteu en dev o producció. Assegureu-vos que el frontend pugui apuntar a l'API del backend (per exemple `http://triella-raspi:8000` en producció o `http://localhost:8000` en local).

### Connectar el frontend al backend

- **Desenvolupament local:** Configureu el proxy de Vite (o equivalent) per redirigir les peticions `/api` cap a `http://localhost:8000`.
- **Producció / Raspberry Pi:** Configureu la variable d'entorn amb la URL de l'API (`http://triella-raspi:8000` quan esteu a Tailscale).

### Desplegar a la Raspberry Pi

La Raspberry Pi 4 fa de servidor central de Triella. El backend ja hi està desplegat. Per desplegar altres projectes:

> **Deploy automàtic (GitHub Actions):** Per configurar deploy automàtic en merge a `main`, consulta **[Deploy amb GitHub Actions + Tailscale](docs/deploy-github-actions.md)**. Els secrets ja estan configurats al backend; només cal copiar-los al nou repo i afegir el workflow.

#### 1. Accedir a la Raspberry Pi per SSH

```bash
# Via Tailscale (requereix estar a la xarxa)
ssh triella-raspi-user@triella-raspi

# O amb IP local si esteu a la mateixa xarxa WiFi
ssh triella-raspi-user@192.168.1.145
```

#### 2. Clonar o actualitzar el projecte a la Pi

```bash
cd ~
# Clonar (primera vegada) o git pull (actualitzacions)
git clone <url-del-repositori>   # o cd ~/web-app && git pull
```

#### 3. Configurar les variables d'entorn

```bash
cd ~/web-app  # o el directori del vostre projecte
cp .env.example .env
# Editar .env amb els valors correctes (URL de l'API, etc.)
```

#### 4. Aixecar els serveis amb Docker

```bash
docker compose up -d --build
```

#### 5. Comandaments útils dins la Pi

```bash
docker compose up -d      # Aixecar serveis
docker compose down       # Aturar serveis
docker compose logs -f    # Veure logs
docker compose exec <servei> <comanda>  # Executar comandes dins un contenidor
```

### Add targets al Makefile del vostre projecte (opcional)

Podeu afegir targets similars als del backend per facilitar l'accés des del vostre Mac:

```makefile
PI_USER ?= triella-raspi-user
PI_HOST ?= triella-raspi

ssh-pi:   ## SSH a la Raspberry Pi (via Tailscale)
	ssh $(PI_USER)@$(PI_HOST)

health-pi: ## Comprovar salut del servei a la Pi
	@curl -s http://$(PI_HOST):8000/health | python3 -m json.tool
```

### URLs d'accés (via Tailscale)

| Recurs        | URL                              |
|---------------|-----------------------------------|
| API Backend   | http://triella-raspi:8000         |
| Swagger UI    | http://triella-raspi:8000/docs   |
| Health check  | http://triella-raspi:8000/health |

---

## Contingut d'aquest repositori

A part d'aquesta guia, el repositori inclou:

- **Plantilles d'issues i pull requests** — per crear incidències i PRs amb informació estructurada
- **Workflows de GitHub Actions** — CI, comprovacions de codi, desplegaments ([guia deploy automàtic](docs/deploy-github-actions.md))
- **Polítiques de contribució** — normes per contribuir als projectes Triella
- **Altres recursos compartits** — fitxers de configuració i documentació

Aquest repositori no conté codi font d'aplicacions. Les configuracions s'apliquen automàticament als repositoris de Triella.

---

## Referències

- **Repositori backend** — consulta `docs/raspberry-pi.md` per als detalls específics del desplegament del backend
- [Documentació oficial de GitHub .github repository](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [Tailscale](https://tailscale.com/) — xarxa VPN mesh

---

## Contacte

Per a dubtes, accés a Tailscale o suggeriments, contacteu l'equip de manteniment de Triella.
