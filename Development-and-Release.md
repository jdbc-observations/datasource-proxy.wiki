Setting up local development environment for datasource-proxy.

## Requirement

java6+ for runtime.

For development, JDK8 is required to be compatible with JDBC4.2 API(from java8).

In compilation phase, target is set to 1.6, thus distribution(jar file) runs with java5+.

---

# Release
for my reminder

## Prerequisite

- install PGP
- configure ~/.m2/settings.xml

### PGP installation

**install for mac**
```shell
> sudo port install gnupg
```

**generate key-pair**
```shell
> gpg --gen-key
Real name: Tadaya Tsuyukubo
Email address: tadaya@ttddyy.net
Comment:
```

keys are stored in ```~/.gnupg```


**confirm generated key**
```shell
> gpg --list-keys
> gpg --list-secret-keys
```

_to get public key-id, use `gpg --list-keys`:_
```shell
> gpg --list-keys
...
pub   2048R/[KEY_ID] 2013-10-04
...
```

**distribute public key**
```shell
> gpg --keyserver hkp://pool.sks-keyservers.net --send-keys [KEY_ID]
```

**Reference**
- sonatype document : https://docs.sonatype.org/display/Repository/How+To+Generate+PGP+Signatures+With+Maven


## settings.xml configuration

- need to provide credential for sonatype's staging repository

**add to `~/.m2/settings.xml`**
```xml
<settings>
  ...
  <servers>

    <!-- for release version staging -->
    <server>
      <id>sonatype-nexus-staging</id>
      <username>your-jira-id</username>
      <password>your-jira-pwd</password>
    </server>

    <!-- for snapshot -->
    <server>
      <id>sonatype-nexus-snapshots</id>
      <username>your-jira-id</username>
      <password>your-jira-pwd</password>
    </server>

  </servers>
  ...
</settings>
```

- use JIRA _(https://issues.sonatype.org)_ ID and pass.

### for Bintray
add this to setting.xml

```xml
  <server>
    <id>bintray</id>
    <username>[MY_BINTRAY_USERNAME]</username>
    <password>[MY_API_KEY]</password>
  </server>
```

add "distributionManagement" to pom.xml
```xml
  <distributionManagement>
    <repository>
      <id>bintray</id>
      <url>https://api.bintray.com/maven/[MY_BINTRAY_USERNAME]/maven/[ARTIFACT_NAME]</url>
    </repository>
  </distributionManagement>
```
\* Reference "set me up" help on bintray's repository setup page.

## Release procedure

- sonatype user guide: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide
- sonatype JIRA my account: https://issues.sonatype.org/browse/OSSRH-3541

**commands**
```shell
> git clone git@github.com:ttddyy/datasource-proxy.git dsp-release
> cd dsp-release
> git config user.email tadaya@ttddyy.net
> git config user.name "Tadaya Tsuyukubo"

# first check with dry run
> JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_07.jdk/Contents/Home mvn release:prepare -DdryRun=true
> JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_07.jdk/Contents/Home mvn release:clean

# this will create commits in github
> JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_07.jdk/Contents/Home mvn release:prepare

# upload artifacts to sonatype
> JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_07.jdk/Contents/Home mvn release:perform
```

**javadoc**
```shell
> git checkout gh-pages
> cp -R target/apidocs javadoc/v[VERSION]
> git add javddoc/v[VERSION]
> git commit -m "..."
> git push
```
- [create project webpage (gh-pages branch)](https://help.github.com/articles/creating-project-pages-manually)

### release to maven central
- login to https://oss.sonatype.org
- click "Staging Repositories"
- find a repository which was created by `mvn release:perform`
    - the repository name should be something like "netttddyy-..."
    - the repository contains newly uploaded artifacts
- select the repository
- "Close" the repository
- refresh from the left bar "Staging Repositories"
- select the repository
- "Release" the repository (after released, it'll be synced to the central repository in few hours)
    - email will be sent
    - check the maven central search page : http://search.maven.org/#search|ga|1|net.ttddyy

### publish bintray

goto bintray and publish uploaded artifact.


## Javadoc

to publish javadoc only.

```sh
> git clone git@github.com:ttddyy/datasource-proxy.git
> cd datasource-proxy

# generate javadoc
> git checkout [VERSION_TAG]
> JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_07.jdk/Contents/Home mvn javadoc:javadoc

# add javadoc to github pages
> git checkout gh-pages
> cp -R target/site/apidocs javadoc/v[VERSION]
> git add javddoc/v[VERSION]
> git commit -m "..."
> git push  # or git push origin gh-pages

# update github javadoc wiki page
#  https://github.com/ttddyy/datasource-proxy/wiki/Javadoc

```