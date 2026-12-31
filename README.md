<a href="https://socialpranker.github.io"><picture><source media="(prefers-reduced-motion: reduce)" srcset="banner.png"><img src="banner.webp" width="100%" alt="A small figure wired by a glowing cable to a giant voxel skull in a jester hat that is breaking through a red wall of data"></picture></a>

I read other people's open source and look for two things: the bug an issue is really about, and the vulnerability nobody has reported yet. AI agents do most of the reading. I decide what gets sent, and vulnerabilities go to the maintainers privately first.

### Vulnerabilities I reported, now public

| Project | What broke | Severity |
| :-- | :-- | :-- |
| [Atomic Server](https://github.com/ontola/atomic-server/security/advisories/GHSA-89cq-vh4r-f6j7), a database with an editor | Anyone could forge an invite and edit other people's documents | 9.1 critical |
| [Poetry](https://github.com/python-poetry/poetry/security/advisories/GHSA-vqc6-rh9w-gvfc), a package manager for Python | A swapped package could run its code before its hash was checked | high |
| [Strawberry GraphQL](https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-354v-2m7p-9q7m), a GraphQL library for Python | A query under 1 kB could tie up the server | 7.5 high |
| [pREST](https://github.com/prest/prest/security/advisories/GHSA-x4jm-m4h7-2vr9), a web API for PostgreSQL | Columns set as hidden could be read piece by piece | 7.5 high |
| [rclone](https://github.com/rclone/rclone/security/advisories/GHSA-2cg3-8p9w-22jx), syncs files with cloud storage | With auth turned off, any web page could control it | 6.8 medium |
| [Linux-PAM](https://github.com/linux-pam/linux-pam/security/advisories/GHSA-wf43-3v2m-pjqx), handles logins on most Linux systems | A local user could block other users' logins | 6.2 medium |
| [nbconvert](https://github.com/jupyter/nbconvert/security/advisories/GHSA-2jj5-w3xv-pmqg), exports Jupyter notebooks | A notebook could run its own script in exported slides | 6.1 medium |
| [Perfetto](https://github.com/google/perfetto/pull/9660), Google's performance tracing tool | A crafted share link could overwrite or leak local files | not scored yet |

All fifteen published advisories are on [socialpranker.github.io](https://socialpranker.github.io), along with how I look for them and how I report them.

Ordinary bugs get fixed too, for example in [Svelte](https://github.com/sveltejs/svelte/pull/18591), [restic](https://github.com/restic/restic/pull/21944), [Vector](https://github.com/vectordotdev/vector/pull/25803), [certmagic](https://github.com/caddyserver/certmagic/pull/394) and [rclone](https://github.com/rclone/rclone/pull/9597). More than twenty of my fixes are merged in [uutils coreutils](https://github.com/uutils/coreutils/pulls?q=is%3Apr+author%3ASocialpranker+is%3Amerged), the Rust rewrite of the basic Unix commands. My own tools are pinned below.
