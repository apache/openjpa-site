Title: Downloads

<a name="Downloads"></a>
<a name="Downloads-OpenJPADownloads"></a>

# OpenJPA Downloads

Use the links below to download the current releases of Apache OpenJPA, and [verify](#verifying-releases) the files
afterwards. To use OpenJPA from Maven Central, see [Obtaining](obtaining.html); to build it from source, see
[Building](building.html).

All other releases are in the [download archive](downloads-archive.html), snapshots are on the
[nightly downloads](downloads-nightly.html) page.

## OpenJPA 4.3.x (Jakarta Persistence 3.2, Jakarta EE 11)

The current release line. See [what changed in 4.3.x](openjpa-4.3.x.html).

<table class="table table-striped table-bordered downloads-table">
<thead>
<tr><th>Release</th><th>Download</th><th>Release Date</th><th>Checksum</th><th>Signature</th></tr>
</thead>
<tbody>
<tr>
    <td>OpenJPA 4.3.0 Binary</td>
    <td><a href="https://www.apache.org/dyn/closer.lua/openjpa/4.3.0/apache-openjpa-4.3.0-binary.zip">apache-openjpa-4.3.0-binary.zip</a></td>
    <td>2026-12-30</td>
    <td><a href="https://downloads.apache.org/openjpa/4.3.0/apache-openjpa-4.3.0-binary.zip.sha512">SHA-512</a></td>
    <td><a href="https://downloads.apache.org/openjpa/4.3.0/apache-openjpa-4.3.0-binary.zip.asc">PGP</a></td>
</tr>
<tr>
    <td>OpenJPA 4.3.0 Source</td>
    <td><a href="https://www.apache.org/dyn/closer.lua/openjpa/4.3.0/openjpa-parent-4.3.0-source-release.zip">openjpa-parent-4.3.0-source-release.zip</a></td>
    <td>2026-12-30</td>
    <td><a href="https://downloads.apache.org/openjpa/4.3.0/openjpa-parent-4.3.0-source-release.zip.sha512">SHA-512</a></td>
    <td><a href="https://downloads.apache.org/openjpa/4.3.0/openjpa-parent-4.3.0-source-release.zip.asc">PGP</a></td>
</tr>
<tr>
    <td>OpenJPA 4.3.0 Release Notes</td>
    <td><a href="https://openjpa.apache.org/builds/4.3.0/apache-openjpa/RELEASE-NOTES.html">RELEASE-NOTES.html</a></td>
    <td>2026-12-30</td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td>OpenJPA 4.3.0 TCK Results</td>
    <td><a href="tck-results-4.3.0.html">Jakarta Persistence 3.2 TCK</a></td>
    <td>2026-12-30</td>
    <td></td>
    <td></td>
</tr>
</tbody>
</table>

## OpenJPA 4.1.x (Jakarta Persistence 3.1, Jakarta EE 10)

For applications on Jakarta Persistence 3.1. See [what changed in 4.1.x](openjpa-4.1.x.html).

<table class="table table-striped table-bordered downloads-table">
<thead>
<tr><th>Release</th><th>Download</th><th>Release Date</th><th>Checksum</th><th>Signature</th></tr>
</thead>
<tbody>
<tr>
    <td>OpenJPA 4.1.1 Binary</td>
    <td><a href="https://www.apache.org/dyn/closer.lua/openjpa/4.1.1/apache-openjpa-4.1.1-binary.zip">apache-openjpa-4.1.1-binary.zip</a></td>
    <td>2025-05-15</td>
    <td><a href="https://downloads.apache.org/openjpa/4.1.1/apache-openjpa-4.1.1-binary.zip.sha512">SHA-512</a></td>
    <td><a href="https://downloads.apache.org/openjpa/4.1.1/apache-openjpa-4.1.1-binary.zip.asc">PGP</a></td>
</tr>
<tr>
    <td>OpenJPA 4.1.1 Source</td>
    <td><a href="https://www.apache.org/dyn/closer.lua/openjpa/4.1.1/openjpa-parent-4.1.1-source-release.zip">openjpa-parent-4.1.1-source-release.zip</a></td>
    <td>2025-05-15</td>
    <td><a href="https://downloads.apache.org/openjpa/4.1.1/openjpa-parent-4.1.1-source-release.zip.sha512">SHA-512</a></td>
    <td><a href="https://downloads.apache.org/openjpa/4.1.1/openjpa-parent-4.1.1-source-release.zip.asc">PGP</a></td>
</tr>
<tr>
    <td>OpenJPA 4.1.1 Release Notes</td>
    <td><a href="https://openjpa.apache.org/builds/4.1.1/apache-openjpa/RELEASE-NOTES.html">RELEASE-NOTES.html</a></td>
    <td>2025-05-15</td>
    <td></td>
    <td></td>
</tr>
</tbody>
</table>

<a name="archived-releases"></a>

## Older Releases

Superseded releases and the releases for earlier versions of the specification are in the
[download archive](downloads-archive.html).

## Verifying Release Version and Revision

OpenJPA jar is self-describing and after downloading a release, you can find out the revision number included in the build by:

    % java -jar your/path/to/openjpa.jar

which will print the version and revision numbers, for example:

    OpenJPA 4.3.0
    version id: openjpa-4.3.0-r5608b63
    Apache git revision: 5608b63

which designates that the 4.3.0 release includes Apache git revision
*5608b63* as the latest.

## Verifying Releases

Verify the signature and the checksum of every file you download. Get the [KEYS](https://downloads.apache.org/openjpa/KEYS)
file, the signature (`.asc`) and the checksum from the links above, not from a mirror.

Check the signature with [GnuPG](https://www.gnupg.org/):

    % gpg --import KEYS
    % gpg --verify apache-openjpa-4.3.0-binary.zip.asc apache-openjpa-4.3.0-binary.zip

Compute the SHA-512 checksum and compare it with the content of the `.sha512` file:

    % shasum -a 512 apache-openjpa-4.3.0-binary.zip
