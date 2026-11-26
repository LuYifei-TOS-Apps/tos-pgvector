# pgvector for PostgreSQL on TOS 7

This package starts a dedicated PostgreSQL 18 instance with the pgvector 0.8.7 extension available. It uses the official pgvector container on x86_64 and aarch64.

1. Install the app and start it in App Center. The database listens on port `19216`.
2. In Docker Manager, open a terminal in the `pgvector` service. Read the generated administrator password from `/var/lib/postgresql/credentials/admin-password`. Connect using `psql -h <NAS-IP> -p 19216 -U postgres -d postgres`.
3. Enable the extension in the database that needs it. The following query returns the closest of the two vectors.

```sql
CREATE EXTENSION IF NOT EXISTS vector;
SELECT embedding
FROM (VALUES ('[1,0,0]'::vector), ('[3,3,3]'::vector)) AS samples(embedding)
ORDER BY embedding <-> '[0,0,0]'::vector
LIMIT 1;
```

Use a database account with limited permissions for applications. The supplied password authenticates access via PostgreSQL SCRAM. Use a trusted LAN or PostgreSQL TLS for traffic crossing an untrusted network.

Database files live in `database/`, and the first-install administrator password lives in `credentials/` under the app's `/data` directory. For backups, use PostgreSQL dump tools or stop the app before taking a filesystem backup. Keep the major version at 18 until you have followed the PostgreSQL major-version migration process. Back up required records and remove any retained app data only when you intend to erase the local instance.

[Privacy policy](PRIVACY.md) · [pgvector documentation and PostgreSQL License](https://github.com/pgvector/pgvector/tree/v0.8.7) · [PostgreSQL documentation](https://www.postgresql.org/docs/18/)
