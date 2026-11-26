# pgvector for PostgreSQL on TOS privacy policy

The PostgreSQL instance on your NAS stores SQL records, vector values, indexes, user roles and connection settings submitted to it. Its service logs may record diagnostic messages, connection addresses, operation metadata, and queries depending on the log settings chosen by the NAS administrator. The package maintainer does not receive this data.

The supplied setup uses a local PostgreSQL instance and has no configured analytics, model provider or remote replication. Docker Engine retrieves the pgvector image from Docker Hub during installation or when it is absent from the cache. Docker Hub receives standard image-request and network metadata. Set up replication, foreign-data connections, or application data transfers only with destinations you trust.

The service runs as an unprivileged account and authenticates network database clients with SCRAM. The first-install password is stored in a restricted app-data directory. Use role permissions, secure transport, and restricted NAS filesystem and backup access to protect credentials and records.

The NAS administrator sets data, log and backup retention. Use PostgreSQL clients to access, correct, export or delete data. Remove any retained app data and backups to delete the full local copy after uninstalling. Contact your NAS administrator for data requests. Use this repository's issue tracker for packaging support without including credentials or database contents.
