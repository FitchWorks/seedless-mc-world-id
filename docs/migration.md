# Keeping old caches alive (migration and adoption)

Notes on making sure players don't lose months of cached terrain or maps when:

- upgrading from pre-26.4 (where folders used a non-zero hashed seed) to 26.4
- a server owner later enables a server-side world key (like Distant Horizons `serverKey` or `worldinfo:world_id`) after players already built up client-only caches
- two legacy folders both partially overlap a new connection and we need a safe fallback without deleting either one

The main rule: never delete an existing cache just because a new server key arrived or a match is uncertain. Prefer aliasing or adopting the existing folder in place rather than copying gigabytes of SQLite or region files.
