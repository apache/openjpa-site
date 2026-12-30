Title: OpenJPA 4.3.0 TCK Results

# Jakarta Persistence 3.2 TCK Results for OpenJPA 4.3.0

The Jakarta Persistence 3.2 TCK run for Apache OpenJPA 4.3.0 finished without failures or errors on PostgreSQL, MySQL,
MariaDB, Microsoft SQL Server, Oracle and Apache Derby.

## Summary

- Product: Apache OpenJPA 4.3.0, [downloads](downloads.html)
- Specification: [Jakarta Persistence 3.2](https://jakarta.ee/specifications/persistence/3.2/)
- TCK: Jakarta Persistence TCK 3.2.0,
  [jakarta-persistence-tck-3.2.0.zip](https://download.eclipse.org/jakartaee/persistence/3.2/jakarta-persistence-tck-3.2.0.zip),
  SHA-256 `db74101c3f52f737f57804271ea9c845cb1941f2a0685284c54c4ad4fa1f05c7`
- TCK challenges: none
- Tested commit: [`f49d7302d`](https://github.com/apache/openjpa/commit/f49d7302d58ceb6fc65eca17798f5442bcad03cf) on the
  release branch, built as `4.3.0-SNAPSHOT` (see [Notes](#notes))
- Runner: `openjpa-integration/tck/run-tck32.sh` of the tested commit, GlassFish 8.0.0
- Java: Azul Zulu 21.0.13+1.2 (OpenJDK)
- OS: Ubuntu 26.04.1 LTS, x86_64 (GitHub-hosted runner, image `ubuntu-26.04` 20261214.36.1)
- Run: 2026-12-27, one full TCK run per database, [GitHub Actions run 52123889094](https://github.com/apache/openjpa/actions/runs/52123889094)

## Results

Each run has 2134 tests. The 4 skipped tests are the same on every database.

| Database | Version | Passed | Failed | Errors | Skipped | Log |
|---|---|---|---|---|---|---|
| PostgreSQL | 15.20 | 2130 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52123889094/job/161174889025) |
| MySQL | 8.4.8 | 2130 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52123889094/job/161174889053) |
| MariaDB | 12.3.4 | 2130 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52123889094/job/161174889107) |
| Apache Derby | 10.17.1.0 (network server) | 2130 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52123889094/job/161174889038) |
| Microsoft SQL Server | 2017 CU12 (14.0.3045.24) | 2130 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52123889094/job/161174889027) |
| Oracle Database Free | 23.26.4.0.0 | 2130 | 0 | 0 | 4 | [job](https://github.com/apache/openjpa/actions/runs/52123889094/job/161174889041) |

MySQL has no sequences, so the run on MySQL sets `db.supports.sequence=false`. With this setting 11 TCK tests that need
a sequence return without testing anything; the TCK counts them as passed.

## Notes

- The run tested the commit from which the release was prepared, not the released jar. Between this commit and the
  [4.3.0 tag](https://github.com/apache/openjpa/tree/4.3.0) only `pom.xml` files, `CHANGES.txt` and
  `RELEASE-NOTES.html` changed
  ([comparison](https://github.com/apache/openjpa/compare/f49d7302d58ceb6fc65eca17798f5442bcad03cf...4.3.0)).
- The databases ran in Docker on the runner (images `postgres:15`, `mysql:8.4.8`, `mariadb:12.3`,
  `mcr.microsoft.com/mssql/server:2017-CU12-ubuntu`, `gvenzl/oracle-free:23-slim`); Derby is the network server
  bundled with GlassFish.
