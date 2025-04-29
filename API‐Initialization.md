# 🔑 API-Initialisierung

## 🛠️ Erweiterte Konfiguration
```java
ITranslationAPI api = TranslationAPIProvider.getAPI();

// Plugin-spezifische Einstellungen
api.initialize(
    "myplugin",  // Muss eindeutig sein!
    "com.myplugin.translations",
    config.getBoolean("use-cache"),
    config.getInt("cache-ttl")
);
```

## ⚠️ Fehlerbehandlung
- `IllegalStateException` bei doppelter Initialisierung
- Automatischer Scan aller `@LanguageClazz`-Klassen im Package