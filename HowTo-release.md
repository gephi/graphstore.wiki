GraphStore releases are hosted on Sonatype so the artifacts are available on Maven central:
[https://oss.sonatype.org/content/repositories/releases/org/gephi/graphstore/](https://oss.sonatype.org/content/repositories/releases/org/gephi/graphstore/)

### Step by step
1. Make sure all changes are committed to the master branch
2. Remove "-SNAPSHOT" in project's pom
3. Add and commit the modified pom
4. Run "git tag -a v{VERSION} -m 'Version {VERSION}'"
5. git push origin master
6. git push --tags
6. Make sure the GitHub CI workflow completes successfully
7. Increment version and add "-SNAPSHOT" in project's pom
8. Add and commit the change

Verify the release appears on sonatype's [repository](https://oss.sonatype.org/content/repositories/releases/org/gephi/graphstore/) (it can take a few minutes until it appears).

### References
* http://central.sonatype.org/pages/ossrh-guide.html
* http://central.sonatype.org/pages/requirements.html
* http://central.sonatype.org/pages/working-with-pgp-signatures.html