Title: OpenJPA 4.3.0 TCK Results

# Jakarta Persistence 3.2 TCK Results for OpenJPA 4.3.0

Apache OpenJPA 4.3.0 passes the Jakarta Persistence 3.2 TCK on PostgreSQL, MySQL, MariaDB, Microsoft SQL Server,
Oracle and Apache Derby.

## Summary

- Organization: [The Apache Software Foundation](https://www.apache.org/)
- Product: Apache OpenJPA 4.3.0, [downloads](downloads.html)
- Specification: [Jakarta Persistence 3.2](https://jakarta.ee/specifications/persistence/3.2/)
- TCK: Jakarta Persistence TCK 3.2.1,
  [jakarta-persistence-tck-3.2.1.zip](https://download.eclipse.org/jakartaee/persistence/3.2/jakarta-persistence-tck-3.2.1.zip),
  SHA-256 `1d282675f43fa13cf8ab2537d6dbfb1e1c95f7b838ab7cdd053e185c363a6519`
- TCK challenges: none
- Tested version: OpenJPA 4.3.0, built with Java 21 from the
  [4.3.0 tag](https://github.com/apache/openjpa/tree/4.3.0) (commit
  [`5608b632c`](https://github.com/apache/openjpa/commit/5608b632ccdc57aa916de4dc0888b4a38272868c))
- Runner: `openjpa-integration/tck/run-tck32.sh` of the 4.3.0 tag, updated for TCK 3.2.1 (commit
  [`ef2b2b19a`](https://github.com/apache/openjpa/commit/ef2b2b19a131fdea0e2f7d3c3bc0cc9b1c77cc71)), GlassFish 8.0.0
- Java: Azul Zulu 21.0.13+1.2 (OpenJDK)
- OS: Ubuntu 26.04.1 LTS, x86_64 (GitHub-hosted runner, image `ubuntu-26.04` 20261214.36.1)
- Run: 2026-12-30, one full TCK run per database, [GitHub Actions run 52800922642](https://github.com/apache/openjpa/actions/runs/52800922642)

## Results

Each run has 2135 tests: 2134 in the first step of the TCK (`persistence-tests-1`) and 1 in the second
(`persistence-tests-2`). The 4 skipped tests are the same on every database.

| Database | Version | Passed | Failed | Errors | Skipped | Log |
|---|---|---|---|---|---|---|
| PostgreSQL | 15.20 | 2131 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52800922642/job/163439109895) |
| MySQL | 8.4.8 | 2131 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52800922642/job/163439110274) |
| MariaDB | 12.3.4 | 2131 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52800922642/job/163439109850) |
| Apache Derby | 10.17.1.0 (network server) | 2131 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52800922642/job/163439109891) |
| Microsoft SQL Server | 2017 CU12 (14.0.3045.24) | 2131 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52800922642/job/163439109960) |
| Oracle Database Free | 23.26.4.0.0 | 2131 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52800922642/job/163439109898) |

MySQL has no sequences, so the run on MySQL sets `db.supports.sequence=false`. With this setting 11 TCK tests that need
a sequence return without testing anything; the TCK counts them as passed.

## Notes

- The databases ran in Docker on the runner (images `postgres:15`, `mysql:8.4.8`, `mariadb:12.3`,
  `mcr.microsoft.com/mssql/server:2017-CU12-ubuntu`, `gvenzl/oracle-free:23-slim`); Derby is the network server
  bundled with GlassFish.
- OpenJPA 4.3.0 also passes the TCK 3.2.0 on the same databases, with the same number of tests,
  [GitHub Actions run 52776519524](https://github.com/apache/openjpa/actions/runs/52776519524).
