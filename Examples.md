# 🗃️ Praxisbeispiele

## 📦 Sprachklasse erstellen
```java
@LanguageClazz
public class GeneralTranslations {

    @LanguageField(
        key1 = "error",
        key2 = "player_not_found",
        defaultMessage = "&cPlayer %player% not found!"
    )
    public static ITranslation PLAYER_NOT_FOUND;
}
```

## 🎯 Übersetzung abrufen
```java
// Für einen Spieler
Component msg = GeneralTranslations.PLAYER_NOT_FOUND
    .getFor(player)
    .replace("%player%", targetName)
    .toComponent();

player.sendMessage(msg);
```