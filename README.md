# Maven Repository Project
The Maven Repository Project provides Maven Repository Client/Server/Proxy modules designed to be embedded in Software-Supply-Chain-Environment services.
Additionally Artifact-Validators are available, for PGP signature and SBOM validation.

All modules were designed with security and artifact transfer-speed in mind,
to this end this project uses the Netty libraries and whenever possible tries to handle artifact streams in a zero-copy fashion.

## Modules
We recommend to always use the **newest compatible combination** of Modules to get the newest bug and performance fixes.
The **newest compatible combination** is always distributed through our Maven-style Bill-Of-Materials (BOM).
The BOM's versions can be imported into a Maven project as shown below.

### Maven Repository Project [BOM]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-project-bom/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-project-bom)

This Maven-style Bill-of-Materials (BOM) always contains the currently **newest compatible combination** of Modules, for the BOMs version we advice you to check the newest available GitHub-Release.

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>net.runeduniverse.lib.repo</groupId>
      <artifactId>maven-repo-project-bom</artifactId>
      <version>1.0.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```


### Maven Repository Project [API]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-project-api/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-project-api)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-project-api</artifactId>
</dependency>
```


### Maven Repository Project [core]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-core/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-core)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-core</artifactId>
</dependency>
```


### Maven Repository Project [client:core]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-client-core/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-client-core)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-client-core</artifactId>
</dependency>
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-client-core</artifactId>
  <classifier>tests</classifier>
</dependency>
```


### Maven Repository Project [client:http]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-client-http/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-client-http)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-client-http</artifactId>
</dependency>
```


### Maven Repository Project [server:core]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-server-core/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-server-core)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-server-core</artifactId>
</dependency>
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-server-core</artifactId>
  <classifier>tests</classifier>
</dependency>
```


### Maven Repository Project [server:http]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-server-http/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-server-http)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-server-http</artifactId>
</dependency>
```


### Maven Repository Project [proxy:core]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-proxy-core/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-proxy-core)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-proxy-core</artifactId>
</dependency>
```


### Maven Repository Project [cache:caffeine]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-cache-caffeine/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-cache-caffeine)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-cache-caffeine</artifactId>
</dependency>
```


### Maven Repository Project [validation:pgp]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-validation-pgp/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-validation-pgp)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-validation-pgp</artifactId>
</dependency>
```


### Maven Repository Project [validation:cyclonedx]
[![MvnRepository](https://badges.mvnrepository.com/badge/net.runeduniverse.lib.repo/maven-repo-validation-cyclonedx/badge.svg?label=MvnRepository)](https://mvnrepository.com/artifact/net.runeduniverse.lib.repo/maven-repo-validation-cyclonedx)

```xml
<dependency>
  <groupId>net.runeduniverse.lib.repo</groupId>
  <artifactId>maven-repo-validation-cyclonedx</artifactId>
</dependency>
```
