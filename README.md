# Cloudflare K2

Cloudflare K2 connector exposing the k2 SQL schema with caller-provided Cloudflare credentials.

This repository builds one fixed service, `k2`, from the shared Cloudflare connector source. Its production command is `vgi-cloudflare-k2-worker`; the standalone release and Docker image expose only this service. The SQL catalog remains `cloudflare_services`, and the schema is `k2`.

`bun install --frozen-lockfile` installs the build dependencies. Run `bin/vgi-cloudflare-k2-worker` for stdio, or append `--http --host 127.0.0.1 --port 8000` for HTTP.

```sql
ATTACH 'cloudflare_services' (TYPE vgi, LOCATION 'github-auto://Query-farm/vgi-cloudflare-k2@v0.1.2');
CREATE SECRET cloudflare_data (TYPE cloudflare_services, api_token 'your-token', account_id 'your-account-id');
```

Read the [service documentation](docs/) for functions, permissions, limits and explicit mutation semantics. [Platform and hosted authentication documentation](docs/canonical-platform.md) describes Orchard Pass configuration and credential isolation. The Docker entrypoint always selects `k2`; it accepts the same HTTP/stdio transport options and refuses `--service`.

Run `make check` for shared regression coverage, `bun scripts/check-service-project.ts` for the selected compiled entry over all three transports, and `make package-check` for its extracted standalone archive. Release workflows compile `src/entries/k2.ts` and publish only `vgi-cloudflare-k2-worker`. Local archives exclude mocks and credentials.

`source-snapshot.json` records the canonical source commit, dirty state and source file hashes. `release-profile.json` records this repository candidate's fixed entrypoint. Development fixes belong in the canonical source before regenerating all affected candidates; these are synchronized release snapshots, not independent implementations. See [distribution maintenance](docs/distribution.md).

## Support

Report issues at https://github.com/Query-farm/vgi-cloudflare-k2/issues. Include the version, function and sanitized error; never include credentials or private data.
