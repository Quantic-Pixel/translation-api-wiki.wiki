# 🔑 API-Initialisierung

## 🛠️ Erweiterte Konfiguration
```java
ITranslationAPI api = TranslationAPIProvider.getAPI();

// Plugin-spezifische Einstellungen
api.initialize(
    "myplugin",  // Muss eindeutig sein!
    "com.myplugin.translations"
);
```

## ⚠️ Fehlerbehandlung
- `IllegalStateException` bei doppelter Initialisierung
- Automatischer Scan aller `@LanguageClazz`-Klassen im Package