Title: Index
Summary: Apache OpenJPA is an open source Java persistence framework that provides a production-ready implementation of the Jakarta Persistence API (JPA), usable standalone or embedded in any Java EE compliant application server.


<a name="Index-WelcometotheApacheOpenJPAproject"></a>


## Welcome to the Apache OpenJPA project

**Apache OpenJPA software** provides a complete, production-ready implementation of the
[Jakarta Persistence API (JPA)](https://jakarta.ee/specifications/persistence/) for building
portable, standards-based Java persistence applications. It can be used as a stand-alone
Java persistence layer or [integrated](integration.html) into any Java EE compliant
application server and many lightweight frameworks, such as Tomcat and Spring.

Apache OpenJPA is a Java persistence project at [The Apache Software Foundation](http://apache.org)
 that can be used as a stand-alone [POJO](http://en.wikipedia.org/wiki/POJO)
 persistence layer or [integrated](integration.html)
 into any Java EE compliant container and many other lightweight
frameworks, such as Tomcat and Spring.

### Specification support

<div class="spec-card">
    <div class="spec-item spec-current">
        <a href="downloads.html">4.3.x releases</a>
        <span class="spec-badge">Current</span>
        <span class="spec-detail">Jakarta Persistence 3.2 (Jakarta EE 11)</span>
        <a class="spec-badge spec-badge-tck" href="tck-results-4.3.0.html" title="Jakarta Persistence 3.2 TCK results of OpenJPA 4.3.0"><i class="bi bi-check-circle-fill" aria-hidden="true"></i> TCK passed</a>
    </div>
    <div class="spec-item">
        <a href="downloads.html">4.1.x releases</a>
        <span class="spec-detail">Jakarta Persistence 3.1 (Jakarta EE 10)</span>
    </div>
    <div class="spec-item">
        <a href="downloads-archive.html">4.0.x releases</a>
        <span class="spec-detail">Jakarta Persistence 3.0 (Jakarta EE 9)</span>
    </div>
    <div class="spec-item">
        <a href="downloads-archive.html">3.x releases</a>
        <span class="spec-detail">JSR-338 Java Persistence 2.2 (backward compatible with JPA 2.1, 2.0, 1.0)</span>
    </div>
    <div class="spec-item">
        <a href="downloads-archive.html">2.x releases</a>
        <span class="spec-detail">JSR-317 Java Persistence 2.0 (passes the Sun JPA 2.0 TCK)</span>
    </div>
    <div class="spec-item">
        <a href="downloads-archive.html">1.x releases</a>
        <span class="spec-detail">Java Persistence API 1.0 (JSR-220 EJB 3.0, latest 1.2.3)</span>
    </div>
</div>


<div class="feature-grid" role="list">
    <a class="feature-card" title="View Download Apache OpenJPA" href="downloads.html" role="listitem">
        <span class="feature-icon" aria-hidden="true"><i class="bi bi-download"></i></span>
        <span class="feature-body">
            <span class="feature-title">Download OpenJPA</span>
            <span class="feature-desc">Get the latest stable release of Apache OpenJPA.</span>
        </span>
        <span class="feature-arrow" aria-hidden="true"><i class="bi bi-arrow-right"></i></span>
    </a>
    <a class="feature-card" title="View Quick Start Guide" href="quick-start.html" role="listitem">
        <span class="feature-icon" aria-hidden="true"><i class="bi bi-lightning-charge"></i></span>
        <span class="feature-body">
            <span class="feature-title">Quick Start Guide</span>
            <span class="feature-desc">Be productive with Jakarta Persistence in minutes.</span>
        </span>
        <span class="feature-arrow" aria-hidden="true"><i class="bi bi-arrow-right"></i></span>
    </a>
    <a class="feature-card" title="View User's Guide" href="documentation.html" role="listitem">
        <span class="feature-icon" aria-hidden="true"><i class="bi bi-book"></i></span>
        <span class="feature-body">
            <span class="feature-title">User's Guide</span>
            <span class="feature-desc">Browse the full Apache OpenJPA documentation.</span>
        </span>
        <span class="feature-arrow" aria-hidden="true"><i class="bi bi-arrow-right"></i></span>
    </a>
</div>


<a name="Index-Resources"></a>

## Resources

* [Quick Start Guide to OpenJPA](quick-start.html)
* [Obtaining OpenJPA](obtaining.html)
* [OpenJPA Documentation](documentation.html)
* [Integration with Containers and Application Servers](integration.html)
* [Enhancing entities with Maven2](entity-enhancement.html)
* OpenJPA can be browsed (and checked out using [GIT](https://git-scm.com/)
 from): [https://github.com/apache/openjpa/](https://github.com/apache/openjpa/)
* Bugs and other issues can be reported at: [http://issues.apache.org/jira/browse/OPENJPA](https://issues.apache.org/jira/browse/OPENJPA)
* Development questions can be addressed to: [mailto:dev@openjpa.apache.org](mailto:dev@openjpa.apache.org.html)
 ([archives](https://lists.apache.org/list.html?dev@openjpa.apache.org))
* [OpenJPA development resources](openjpa-development-resources.html)




<a name="Index-eventsandnews"></a>

## Events and News

<div class="blog-post-listing">
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2026-12-30">Dec 30, 2026</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-4.3.x.html">OpenJPA 4.3.0 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 4.3.0, which implements Jakarta Persistence 3.2 and replaces OpenJPA 4.2.0. It closes gaps in the Jakarta Persistence 3.2 support that the TCK does not cover (<a href="tck-results-4.3.0.html">TCK results</a>).</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=rzo1" rel="author">Richard Zowalla</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2026-11-20">Nov 20, 2026</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-4.2.x.html">OpenJPA 4.2.0 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 4.2.0, which implements Jakarta Persistence 3.2. It passes the Jakarta Persistence 3.2 TCK on PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, Oracle and Apache Derby (<a href="tck-results-4.2.0.html">TCK results</a>).</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=rzo1" rel="author">Richard Zowalla</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2025-05-15">May 15, 2025</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-4.1.x.html">OpenJPA 4.1.1 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 4.1.1!</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=ilgrosso" rel="author">Francesco Chicchiriccò</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2025-03-24">Mar 24, 2025</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-4.1.x.html">OpenJPA 4.1.0 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 4.1.0!</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=ilgrosso" rel="author">Francesco Chicchiriccò</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2024-09-23">Sep 23, 2024</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-4.0.x.html">OpenJPA 4.0.1 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 4.0.1!</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=ilgrosso" rel="author">Francesco Chicchiriccò</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2024-02-14">Feb 14, 2024</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-4.0.x.html">OpenJPA 4.0.0 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 4.0.0!</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=struberg" rel="author">Mark Struberg</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2022-03-19">Mar 19, 2022</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-3.2.x.html">OpenJPA 3.2.2 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 3.2.2!</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=ilgrosso" rel="author">Francesco Chicchiriccò</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2020-09-04">Sep 04, 2020</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-3.1.x.html">OpenJPA 3.1.2 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 3.1.2!</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=struberg" rel="author">Mark Struberg</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2018-06-14">Jun 14, 2018</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-2.4.x.html">OpenJPA 2.4.3 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 2.4.3!</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=ilgrosso" rel="author">Francesco Chicchiriccò</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2017-01-06">Jan 06, 2017</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-2.4.x.html">OpenJPA 2.4.2 Released!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community is proud to announce the release of OpenJPA 2.4.2!</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=ilgrosso" rel="author">Francesco Chicchiriccò</a>
            </footer>
        </div>
    </article>
    <article class="card news-card">
        <div class="card-body">
            <div class="news-head">
                <span class="news-date"><time datetime="2016-08-18">Aug 18, 2016</time></span>
                <h5 class="card-title"><a class="blogHeading" href="openjpa-3.0.x.html">Work on OpenJPA 3.0.0 started!</a></h5>
            </div>
            <p class="card-text">The Apache OpenJPA community started working on OpenJPA 3.0.0! Trunk got switched over to the new effort. This version will target the JPA-2.1 specification.</p>
            <footer class="blockquote-footer">
                by <a href="https://home.apache.org/phonebook.html?uid=struberg" rel="author">Mark Struberg</a>
            </footer>
        </div>
    </article>
</div>
