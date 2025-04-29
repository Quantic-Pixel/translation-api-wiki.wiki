# 🔑 Schlüsselstruktur der @LanguageField-Annotation

Die Annotation `@LanguageField` definiert eine **hierarchische Schlüsselstruktur** für Übersetzungen.  
**Verpflichtende Schlüssel:** `key1`-`key4` | **Optional:** `key5`-`key9`

---

## 📌 Schlüsseldefinitionen

| Parameter | Beispielwert          | Beschreibung                                                                 |
|----------|-----------------------|-----------------------------------------------------------------------------|
| `key1`   | `"inventory"`         | **Wo** wird der Text gerendert?<br>(z. B. `message`, `actionbar`, `bossbar`) |
| `key2`   | `"language_menu"`     | **Auf welcher Entität**?<br>(z. B. `player`, `zombie`, `villager`)           |
| `key3`   | `"display"`           | **Aktionstyp**<br>(z. B. `create`, `update`, `delete`, `open`)               |
| `key4`   | `"title"`             | **Eindeutiger Identifier** des Texts                                        |
| `key5`   | `"select"`            | **Unterteilung** bei komplexen Strukturen (optional)                        |

---

## 🌳 Hierarchie-Beispiel
```yaml
# Entspricht dieser @LanguageField-Annotation:
@LanguageField(
    key1 = "inventory",
    key2 = "language_menu",
    key3 = "item",
    key4 = "lore",
    key5 = "select"
)
```
```yaml
inventory:           # key1
  language_menu:     # key2
    item:            # key3
      lore:          # key4
        select: "..." # key5
```

---

## ⚠️ Wichtige Regeln
1. **Verpflichtende Schlüssel**  
   `key1`-`key4` müssen immer angegeben werden.  
   ```java
   // ❌ Falsch
   @LanguageField(key1 = "msg", key2 = "error", key3 = "player")
   // ✅ Korrekt
   @LanguageField(key1 = "msg", key2 = "error", key3 = "player", key4 = "not_found")
   ```

2. **Optionale Schlüssel**  
   `key5`-`key9` dürfen **leer gelassen** werden:  
   ```java
   @LanguageField(
       key1 = "actionbar",
       key2 = "player",
       key3 = "update",
       key4 = "health",
       key5 = "low" // Optional für weitere Unterteilung
   )
   ```

3. **Reihenfolge**  
   Schlüssel müssen **lückenlos** von `key1` beginnend gefüllt werden:  
   ```java
   // ❌ Falsch (key4 fehlt)
   @LanguageField(key1 = "a", key2 = "b", key3 = "c", key5 = "d")
   ```

---

## 🗃️ Standard-YAML-Struktur
Jeder Schlüssel entspricht einer Ebene in der Sprachdatei:
```yaml
# key1       key2          key3    key4    key5
inventory:
  language_menu:
    item:
      lore:
        select: "<gray>Klicke zum Auswählen"
```

---

## 🔄 Best Practices
- **Vermeide leere Schlüssel** zwischen `key1`-`key4`.  
- **Nutze `key5`+** nur bei tief verschachtelten Texten.  
- **Default Message** immer auf Englisch halten (für Fallback).  
```java
@LanguageField(
    key1 = "error",
    key2 = "player",
    key3 = "not_found",
    key4 = "message",
    defaultMessage = "&cPlayer %player% not found!" // 🔠 Englisch
)
```

---

Die Struktur ist **strikt** und folgt deiner Code-Definition 1:1.  
Testbar mit: [LanguageField.java](path/to/LanguageField.java)