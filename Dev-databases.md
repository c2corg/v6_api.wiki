## On your local environment

The development database is a lightweight anonymized extract of the production data (about 45,000 documents),
shipped as the image `ghcr.io/c2corg/c2corg-dev-db`, with the matching Elasticsearch index in
`ghcr.io/c2corg/c2corg-dev-es`. Both the dev container and the `docker-compose.yml` of the repository use them: see
[HOWTO-DEV.md](https://github.com/c2corg/v6_api/blob/master/HOWTO-DEV.md) and
[scripts/dev-database](https://github.com/c2corg/v6_api/blob/master/scripts/dev-database/README.md) (what it contains,
how it is built and published).

Accounts (password `c2c` for all): `moderator`, `user`, `blocked`, `unvalidated`.

## Demo

You can login using this credentials `charles b`/`c2c`.
