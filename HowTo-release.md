GraphStore releases are hosted on Sonatype so the artifacts are available on Maven central:
[https://oss.sonatype.org/content/repositories/releases/org/gephi/graphstore/](https://oss.sonatype.org/content/repositories/releases/org/gephi/graphstore/)

### Step by step
1. Make sure you have GnuGPG installed 
2. Follow [instructions](http://central.sonatype.org/pages/working-with-pgp-signatures.html) to generate and register GPG keys (need to be done only once)
3. Make sure all changes are committed to the master branch
4. Remove "-SNAPSHOT" in project's pom
5. Run "mvn clean deploy -P release"
6. Add and commit the modified pom
7. Run "git tag -a v{VERSION} -m 'Version {VERSION}'"
8. Increment version and add "-SNAPSHOT" in project's pom
9. Add and commit the change
10. git push origin master
11. git push --tags

Verify the release appears on sonatype's [repository](https://oss.sonatype.org/content/repositories/releases/org/gephi/graphstore/).

### References
* http://central.sonatype.org/pages/ossrh-guide.html
* http://central.sonatype.org/pages/requirements.html
* http://central.sonatype.org/pages/working-with-pgp-signatures.html