# Katalog

A business-to-business storefront for managing products and orders in Turkish lira and US dollars. The Next.js application uses Supabase for authentication, PostgreSQL and file storage. The administration area covers the product catalog and order management.

## How exchange rates change

The [currency update script](scripts/update-currency.mjs) fetches the USD/TRY rate, deactivates existing active records and inserts the new rate in `exchange_rates`. These writes are separate. If insertion fails, check which rate is active before using the catalog again.

## Local development

Use Node.js 20 or later and a development Supabase project with the application tables.

```sh
git clone https://github.com/codercor/etoptancim.git
cd etoptancim
npm install
```

Create `.env.local` at the repository root. The [browser client](src/lib/supabase/client.ts) reads the public Supabase URL and anonymous key.

| Setting | Scope |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase endpoint reachable from the browser |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public client key |
| `NEXT_PUBLIC_SITE_URL` | Application URL, typically `http://localhost:3000` for development |
| `SUPABASE_SERVICE_ROLE_KEY` | Server and maintenance tasks only. Keep it out of the browser bundle and version control. |

Run `npm run dev` and open [localhost:3000](http://localhost:3000). The [package scripts](package.json) also support `npm run lint` and `npm run build`.

To update a **development database**, confirm the target in `.env.local` before running `node scripts/update-currency.mjs`. The command changes the active rate.

## Docker Compose

The [Compose file](docker-compose.yml) defines PostgreSQL, Kong, authentication, REST, realtime, storage and the application. The [Dockerfile](Dockerfile) builds the web service. The Compose stack needs additional service credentials and configuration beyond the client settings.

Provide the Compose settings in an untracked environment file. Check the configuration without starting the services or printing the resolved secrets.

```sh
docker compose --env-file .env.production config --quiet
```

Review warnings for missing variables, apply the application schema to your target database and check service URLs before starting the stack. The browser needs a reachable URL even when the server uses internal Docker hostnames.

```sh
docker compose --env-file .env.production up -d
docker compose --env-file .env.production ps
docker compose --env-file .env.production logs -f app
```

## License

MIT
