# 👋 Willkommen beim Quantic TranslationAPI Wiki!

Diese Wiki dient als zentraler Anlaufpunkt und Dokumentation für die **Quantic TranslationAPI**, einer Bibliothek zur Vereinfachung der Mehrsprachigkeit in Java-Anwendungen (speziell im Kontext von Bukkit/Spigot).

## 🤔 Was ist die TranslationAPI?

Die **TranslationAPI** ermöglicht es Entwicklern, Texte auf eine elegante, typsichere Weise zu verwalten und bereitzustellen. Statt manuell mit Text-Schlüsseln zu hantieren, definierst du deine Texte direkt im Code mithilfe von **Annotationen**. Die API kümmert sich darum, diese Definitionen zu verarbeiten und zur Laufzeit verfügbar zu machen.

## ✨ Kernfunktionen (Basierend auf den bereitgestellten Informationen)

*   **Annotation-basiert:** Definiere Übersetzungen direkt in deinem Java-Code mit `**@LanguageField**`.
*   **Typsicher:** Greife über statische Felder vom Typ `**ITranslation**` auf deine definierten Texte zu.
*   **Einfache Initialisierung:** Schnelles Setup über `**ITranslationAPI.initialize()**`.
*   **Platzhalter-Unterstützung:** Ersetze dynamische Werte in deinen Texten einfach mit `**.replace()**` (in `IGlobalReplaceableText` gezeigt).
*   **Kontextabhängige Texte:** Unterscheidung zwischen Texten für spezifische Kontexte (Spieler, Locale - `**.getFor()**`) und globalen Texten (`**.getGlobal()**`).
*   **Automatische Erkennung:** Scannt angegebene Java-Packages nach Klassen, die mit `**@LanguageClazz**` markiert sind.
*   **Direkte Objektmodifikation:** Methoden wie `**.modifyEntity()**` und `**.modifyItemStack()**` für globale Texte.

## 🗺️ Navigation

*   **[[Installation]]** ⚙️: Wie du die API als Abhängigkeit einrichtest.
*   **[[Initialisierung]]** ▶️: Wie du die API für dein Modul startest.
*   **[[Übersetzungen definieren]]** 📝: Wie du Sprachklassen (`@LanguageClazz`) und Übersetzungsfelder (`@LanguageField`) erstellst.
*   **[[Übersetzungen verwenden]]** 💬: Wie du deine definierten Texte im Code abrufst und nutzt (`getFor`).
*   **[[Globale Übersetzungen]]** 🌍: Spezielle Verwendung für Items, Entities und andere globale Kontexte (`getGlobal`).
*   **[[Aufbau der Übersetzungsschlüssel]]** 🔑: Details zur Struktur der `@LanguageField`-Schlüssel (`key1` bis `key9`).