# cf-oci-mirror-action

[![Download and Mirror packages from anaconda](https://github.com/channel-mirrors/mirrormirror/actions/workflows/cron.yml/badge.svg)](https://github.com/channel-mirrors/mirrormirror/actions/workflows/cron.yml)

This action mirrors conda-forge and bioconda diligently.

The workflows use Pixi with `pixi.toml` and `pixi.lock` (Linux CI and Apple Silicon Macs).
Check the environment locally with `pixi run --locked conda-oci mirror --help`.
Update dependencies, including the mirror's Git revision, with `pixi update`.

## Fast and full scans

By default the mirror lists tags only for packages whose repodata shard changed since the published shard index
(conda-oci-mirror's shard-diff scan). A full scan lists the tags of every package, as the mirror did before; it is much
slower but catches drift, such as a tag deleted by hand. Tick "Full scan" when starting `cron.yml` or `main.yml` by hand,
or set the repository variable `MIRROR_FULL_SCAN` to `true` (Settings → Secrets and variables → Actions → Variables) to
make every run, including scheduled ones, a full scan until it is removed.

## Migrating manifest configs

`migrate_configs.yml` (manual only) rewrites published manifests that still have oras-py's zero-byte config
to the OCI empty descriptor, so registries such as Amazon ECR can cache them
([conda-oci-mirror#71](https://github.com/channel-mirrors/conda-oci-mirror/pull/71)). It runs from the `migrate`
pixi environment, which is pinned to that PR plus `--state-file`; the mirror's environment is unchanged. A run is
idempotent, so any slice can be rerun to resume or retry failures. Repositories that are fully migrated are kept in
`migrated.txt` in the Actions cache and skipped by later runs; if the cache is evicted (after 7 days unused), the next
runs only redo the reads. Roll it out in widening slices and check each one before the next:

1. One package, dry run, then for real (for example `conda-forge`, `noarch`, `zict`). Check the tag with
   `oras manifest fetch` and install it through the ECR pull-through cache.
2. One letter of one subdir (`z*`), at the default `upload_delay` 500 and `workers` 2.
3. Bigger letters and a whole small subdir (for example `linux-riscv64` with `all`), lowering `upload_delay`
   towards 100 and raising `workers` while the summary shows no 429 retries.
4. Several subdirs side by side with `subdirs` and `max_parallel`, and `*` as `packages`. Each job paces its own
   rewrites, so `max_parallel` multiplies the write rate. A job that runs out of `max_minutes` keeps the repositories
   it finished; rerun the same subdirs to continue.

`all` is the only slice that also rewrites `repodata.json` and its shards; the mirror re-pushes those every run, so
`*` is the safer choice while the mirror is publishing. The state is kept per channel and subdir.

Note: the action needs a working GHA_PAT for authentication. This PAT currently has to be a _classic_ PAT with (only) the `write:packages` scope.