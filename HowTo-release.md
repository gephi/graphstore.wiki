GraphStore releases are hosted on Sonatype so the artifacts are available on Maven central:
[https://oss.sonatype.org/content/repositories/releases/org/gephi/graphstore/](https://oss.sonatype.org/content/repositories/releases/org/gephi/graphstore/)

### Step by step
1. Make sure you have GnuGPG installed 
2. Follow [instructions](http://central.sonatype.org/pages/working-with-pgp-signatures.html) to generate and register GPG keys (need to be done only once)
3. Make sure all changes are committed to the master branch
4. Remove "-SNAPSHOT" in project's pom
5. Run "mvn clean deploy -P release"
6. Run "git tag -a v{VERSION} -m 'Version {VERSION}'"
7. Increment version and add "-SNAPSHOT" in project's pom
8. Add and commit the change
9. git push --tags

### References
* http://central.sonatype.org/pages/ossrh-guide.html
* http://central.sonatype.org/pages/requirements.html
* http://central.sonatype.org/pages/working-with-pgp-signatures.html