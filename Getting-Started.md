# ⚡ Erste Schritte

## 📦 Dependency einbinden
[![Maven Version](https://img.shields.io/maven-metadata/v?metadataUrl=https://repo.repsy.io/mvn/9b6rhjvj/translationapi/net/quantic/TranslationAPI/maven-metadata.xml)](https://repsy.io/9b6rhjvj/maven/translationapi)

Füge dies zu deinem `pom.xml` hinzu:
```xml
<repository>
    <id>repsy</id>
    <url>https://repo.repsy.io/mvn/9b6rhjvj/translationapi</url>
</repository>

<dependency>
    <groupId>net.quantic</groupId>
    <artifactId>TranslationAPI-Paper</artifactId>
    <version>LATEST_VERSION</version> <!-- Aktuelle Version ermitteln -->
    <scope>provided</scope>
</dependency>
```

## 🚀 Basis-Initialisierung
```java
TranslationAPIProvider.getAPI().initialize(
    "mein-plugin",  // Eindeutiger Identifier
    "net.meinplugin.translations"  // Package mit Sprachklassen
);
```
