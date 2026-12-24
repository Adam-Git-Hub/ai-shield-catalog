# AI Shield public catalog

This repository distributes a reviewed, data-only JSON list over HTTPS. It does not contain AI Shield application source, private signing keys, or executable policy.

`catalog.json` contains schema 1, a monotonically increasing integer revision, and exact DNS hostnames. Clients validate the list, cache by ETag, and reject removals of bundled protection or excessive additions.

Submit proposed additions through a pull request with official provider evidence, exact website/API domains, and notes about shared infrastructure. Increment the revision and do not remove existing entries. Review and automated checks must precede publication. A published catalog does not override an organization-managed policy; organizations may disable public lookups and deploy their own lists.
