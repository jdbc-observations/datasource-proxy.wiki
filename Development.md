Setting up local development environment for datasource-proxy.

## Requirement

java5+ for runtime.

For development, JDK7 is required to be compatible with JDBC4.1 API(from java7).

In compilation phase, target is set to 1.5, thus distribution(jar file) runs with java5+.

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


## Javadoc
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
```

