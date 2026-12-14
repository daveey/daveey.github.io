# David Bloomin's website

Edit the static homepage in `index.html` on `daveey/daveey.github.io` main.
`deploy.sh` is an obsolete Hugo deployment script, not the homepage publisher.

## Two independent HTTPS hostnames

The required behavior is identical content without cross-host redirects:

- https://daveey.github.io/ uses this repository's Pages site (main, root), with no custom domain and no CNAME file.
- https://davidbloomin.com/ uses the public `daveey/davidbloomin.com` mirror's Pages site (main, root), whose CNAME is `davidbloomin.com`.
- HTTP upgrades to HTTPS; the optional www alias redirects to the custom apex.

Do not configure the custom domain on the source: GitHub Pages would redirect the github.io hostname to it.

## Automatic mirror

`.github/workflows/publish-custom-domain.yml` runs after every source main push and supports manual dispatch. A single concurrency group serializes runs; each run checks out current main so queued old events cannot roll the mirror back. It copies files with `rsync --delete`, excluding `.git/`, `.github/`, `_mirror/`, and source `CNAME`, then writes the mirror's own CNAME. It checks homepage byte equality, commits only changes, and pushes without force (concurrent mirror edits fail safely rather than being overwritten). Edit content only in the source.

The source checkout is read-only. The source Actions secret `CUSTOM_DOMAIN_DEPLOY_KEY` holds an SSH private deploy key whose only write grant is on the mirror repository. No personal access token is stored in Actions. Source workflows are never copied to the mirror. For key rotation, install a new mirror-only writable deploy key, replace the source secret, verify a sync, then revoke the old key. Delete local temporary private-key files after installation.

For maintenance, fetch before pushing: Pages custom-domain API changes can themselves create commits. Preserve concurrent source edits. Validate both HTTPS URLs return 200 without changing hostname and have equal homepage SHA-256 hashes; test a no-change workflow rerun and a source file deletion. Leave DNS pointing to GitHub Pages (apex A/AAAA and www CNAME).
