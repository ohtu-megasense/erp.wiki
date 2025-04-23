## Docker

1. Install Docker and start it up
2. At the root run `docker compose up`


Note that the _Dockerimage_ is only for production/OpenShift. The _docker-compose.yml_ configures the development environment.

## Commands

You can run commands inside the containers from another terminal. The containers need to be running obviously.

The format is:
1. choose the container [backend, frontend, postgres]

`docker compose exec backend`

2. write your command after it, for example:

`docker compose exec backend npm run test-api`

## Testing

### Backend API and unit-tests:

`docker compose exec backend npm run test-api`

`docker compose exec backend npm run test-unit`

### Playwright tests:
in UI-mode:

`cd playwright && npm run test-ui`

in terminal-only:

`cd playwright && npm run test`

### Generating more playwright tests in UI-mode with ubuntu 22

`docker run --rm --network=host -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix mcr.microsoft.com/playwright:v1.52.0-jammy npx -y playwright open --browser=firefox localhost:5173`

**You have to substitute jammy with noble, if you are running ubuntu 24.**

to run a single test-file:

`docker compose exec backend sh -c "NODE_ENV=test node --import tsx --test --test-concurrency=1 test/unit/filterTest.ts"`

to run a single test, use test.only in your test file and use the --test-only flag:

`docker compose exec backend sh -c "NODE_ENV=test node --import tsx --test-only --test-concurrency=1 test/unit/filterTest.ts"`

### prettier/lint/TS healthcheck

to run Prettier, lint and to check for TypeScript errors before a PR, you can run:

`docker compose exec backend npm run healthcheck`

`docker compose exec frontend npm run healthcheck`


## postgres

PSQL to the database running inside Postgres container:

`docker exec -it postgres psql -U postgres`

If there are changes to schema.sql, or there are issues with Postgres, you can try:

```sh
docker compose down
rm -rf ./data
docker compose up
```

#### pgAdmin

host: localhost

port: 5432

username: postgres

password: postgres

database: postgres
