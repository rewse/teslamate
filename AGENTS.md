# AGENTS.md

## Dependencies

Keep `elixir/mix.lock`, `elixir/assets/package-lock.json`, `website/package-lock.json`, and `rust/Cargo.lock` identical to the upstream release the fork is built on. Do not update dependencies in the fork; they arrive with the next upstream release, which the `teslamate-fork-upgrade` skill brings in. A diverging lockfile conflicts on every upgrade and changes the pinned Nix hash.

For the same reason, the fork's `.github/dependabot.yml` updates only the GitHub Actions that appear in the fork's own workflows (`gitleaks.yml`, `pullfrog.yml`, and `trufflehog.yml`) and nothing that upstream also uses. Upstream's Dependabot already updates the rest, and a fork-side pull request for the same update conflicts with upstream's at the next upgrade. When an upgrade brings in upstream changes to that file, keep the fork's version, and when a fork-only workflow starts using another action, add it to `allow`.

Keep the cooldown settings below, which make each package manager refuse releases younger than four days.

| Ecosystem                          | Setting                                     |
| ---------------------------------- | ------------------------------------------- |
| Hex                                | `hex: [cooldown: "4d"]` in `elixir/mix.exs` |
| npm (`elixir/assets/`, `website/`) | `min-release-age=4` in `.npmrc`             |

When the user explicitly asks for a fork-only fix ahead of upstream, run Mix from `elixir/` inside the devenv shell (`direnv exec .`), check that every changed version meets the cooldown, then run `nix run .#update-nix-hashes` and commit the hash in `nix/flake-modules/package.nix` together with the lockfile.

## Repository Security Settings

Turn on only the GitHub security features that report without opening pull requests or taking reports away from upstream: secret scanning with push protection, Dependabot alerts, and CodeQL default setup. Keep Dependabot security updates off, since they open pull requests that duplicate upstream's, and keep private vulnerability reporting off, since vulnerabilities in TeslaMate belong in upstream's private reporting. Protect `main` with the `Protect main` ruleset, as in the other public rewse repositories.

## Pull Requests

Merge an upgrade pull request, which brings in an upstream release through the `teslamate-fork-upgrade` skill from an `upgrade/teslamate-<version>` branch, with a merge commit, and merge every other pull request by squash. Squash and rebase both drop the upgrade's `-s ours` merge, which the skill reads to tell the fork's changes from upstream's. For the same reason, Pullfrog reviews pull requests here but does not merge them, because its auto-merge squashes every pull request; merge each one by hand. The `Protect main` ruleset allows both merge methods.

## Production Data Access

To read production data, load the global `teslamate` skill and follow it; it covers access, the read-only guarantees, and the schema. Change production dashboards through this repository, a new image, and the Ansible deployment, never through the Grafana API.

Use it to check a dashboard query against real data, compare result shapes before and after a change, measure plans with `EXPLAIN (ANALYZE, BUFFERS)`, and compare a deployed dashboard with `grafana/dashboards/`.

For a one-off data fix the user requests, connect to the production Aurora database with `psql` as the TeslaMate owner role. The 1Password item `op://ansible/f6jqsrpzvfqjxge4ntvalkwbte` holds the database, username, and password; pass them through environment variables so they never appear in output, and verify the server against the RDS CA bundle:

```sh
ca=$(mktemp)
curl -fsSL https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem -o "$ca"
PGHOST=rewse-pg.cluster-c8xun5aepybs.ap-northeast-1.rds.amazonaws.com PGPORT=5432 \
  PGDATABASE="$(op read 'op://ansible/f6jqsrpzvfqjxge4ntvalkwbte/database')" \
  PGUSER="$(op read 'op://ansible/f6jqsrpzvfqjxge4ntvalkwbte/username')" \
  PGPASSWORD="$(op read 'op://ansible/f6jqsrpzvfqjxge4ntvalkwbte/password')" \
  PGSSLMODE=verify-full PGSSLROOTCERT="$ca" \
  psql -X -v ON_ERROR_STOP=1 -c "<SQL>"
command rm -f "$ca"
```

Confirm the statement with the user first, narrow the `WHERE` clause so a repeated run changes nothing, and use `RETURNING` to show the affected rows. TeslaMate refreshes some columns from the Tesla API, such as `cars.name` from `display_name` at startup, so a direct write to them lasts only until the next refresh.

Do not put production data in commits, pull requests, issues, or reports: no addresses, coordinates, geofence names, identifiers, or actual timestamps. Report aggregates, row counts, and plan shapes, and use anonymized parameters in any query you share.
