Use bintray to sync to maven central


# Release Setup

## Bintray Setup

### register Sonatype username (onetime)
goto [Edit Profile](https://bintray.com/profile/edit) => “Accounts” => “Sonatype OSS User"

### Add GPG Signing (onetime)

Reference [here](Development-and-Release#pgp-installation) for PGP install

[Edit Profile](https://bintray.com/profile/edit) => "GPG Signing""

To get ascii armored gpg private/public keys:

- Ascii Armored Public Key
```shell
> gpg -a --export tadaya@ttddyy.net
````

- Ascii Armored Private Key
```shell
> gpg -a --export-secret-key tadaya@ttddyy.net
```


### Link repository to jcenter (onetime)
goto https://bintray.com/bintray/jcenter (link on bin tray home page)
=> “Include My Package"


## Project Setup

### pom.xml

add "distributionManagement" to pom.xml
```xml
  <distributionManagement>
    <repository>
      <id>bintray</id>
      <url>https://api.bintray.com/maven/[MY_BINTRAY_USERNAME]/maven/[ARTIFACT_NAME]</url>
    </repository>
  </distributionManagement>
```


### settings.xml

```xml
  <server>
    <id>bintray</id>
    <username>[MY_BINTRAY_USERNAME]</username>
    <password>[MY_API_KEY]</password>
  </server>
```

- MY_BINTRAY_USERNAME, MY_API_KEY can be found on [Profile Edit](https://bintray.com/profile/edit) => API Key
- id in server.xml and pom.xml need to match

# Release

## Upload artifact to bintray

## Publish uploaded artifact

## Sign artifacts via REST API

```shell
curl -u [BINTRAY_USERNAME]:[BINTRAY_API_KEY] -X POST  -H "Content-Type: application/json" https://api.bintray.com/gpg/[BINTRAY_USERNAME]/maven/[ARTIFACT_NAME]/versions/[VERSION] -d '{
"passphrase": "[GPG_PASS_PHRASE]"
}
'
```

## Sync artifacts to maven central

- goto project page on bintray => click “Maven Central” tab => enter sonatype pass

