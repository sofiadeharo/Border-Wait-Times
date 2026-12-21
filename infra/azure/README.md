# Deploying to Azure (Azure for Students)

The site runs on **Azure Container Apps** and shares one **Azure Database for PostgreSQL –
Flexible Server** with the Power BI cost-of-delay warehouse (`docs/azure-postgres.md` on the
`azure-postgres` branch). App tables live in the `public` schema of `border_wait_times`; the
warehouse uses `bronze` / `silver` / `gold` in the same database.

| Resource | What it runs |
|---|---|
| `borderplex-pg` (B1ms, PostgreSQL 16) | wait times, user reports, holidays, warehouse |
| `bwt-frontend` (public) | the Next.js site |
| `bwt-api` (internal only) | FastAPI — reachable only from the frontend |
| `bwt-cbp-pipeline` (job, hourly) | CBP wait times → `wait_times` |
| `bwt-db-init` (job, daily + on deploy) | `schema.sql` + `holidays.csv` |

Images are built by GitHub Actions into GitHub Container Registry (`ghcr.io/<you>/bwt-*`).

## First deployment

1. **Install the Azure CLI and sign in** with your student account:
   ```bash
   brew install azure-cli
   az login
   ```
2. **Build the images.** Merge to `main` (the workflow runs on every push to `main`), or
   run *Actions → Container images → Run workflow* once the workflow file is on `main`.
3. **Make the four packages public** (one time): GitHub → your profile → *Packages* →
   `bwt-api`, `bwt-frontend`, `bwt-pipeline`, `bwt-db-init` → *Package settings* →
   *Change visibility → Public*.
   Prefer private? Create a token with `read:packages` and run step 4 with
   `GHCR_USERNAME=<you> GHCR_TOKEN=<token>`.
4. **Deploy:**
   ```bash
   infra/azure/deploy.sh
   ```
   It asks for the Postgres admin password. If `borderplex-pg` already exists (created for
   the Power BI warehouse) it is **reused** — enter that server's password; otherwise the
   server is created with the password you type. At the end it prints the site URL and
   starts `bwt-db-init` once.

   Region defaults to `northcentralus`: the Azure for Students subscription only allows
   mexicocentral / southcentralus / northcentralus / eastus2 / norwayeast, and blocks new
   Postgres servers in southcentralus and eastus2. Check a region with
   `az postgres flexible-server list-skus -l <region> --query "[0].reason"`.

   Options: `LOCATION=<region>`,
   `ALLOW_MY_IP=1` (open Postgres to your machine for Power BI Desktop / psql / Adminer).


