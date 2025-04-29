# 🧩 Annotationen

## @LanguageClazz
Markiert eine Klasse als Sprachcontainer:
```java
@LanguageClazz
public class MenuTranslations {
    // ...
}
```

## @LanguageField
Definiert ein Übersetzungsfeld mit hierarchischem Schlüssel:
```java
@LanguageField(
    key1 = "inventory",
    key2 = "language_menu",
    key3 = "display",
    key4 = "title",
    defaultMessage = "<blue><large>Select Language"
)
private static ITranslation GUI_TITLE;
```

| Parameter         | Beschreibung                          |
|-------------------|--------------------------------------|
| `key1`-`key9`     | Hierarchische Schlüsselstruktur      |
| `defaultMessage`  | Fallback-Text (Englisch)             |