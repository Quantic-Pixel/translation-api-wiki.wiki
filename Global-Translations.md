# 🔄 Globale Übersetzungen

Für nicht-spielergebundene Inhalte (Items/Entities):
```java
ITranslation translation = ...;
IGlobalReplaceableText global = translation.getGlobal();

// Platzhalter ersetzen
global.replace("player", player.getName());

// ItemStack anpassen
global.modifyItemStack(itemStack);

// Als Komponente erhalten
Component component = global.toComponent();

itemStack.editMeta(meta -> meta.displayName(component));
```

## 🛠️ Methodenübersicht
| Methode                 | Verwendung                          |
|-------------------------|------------------------------------|
| `replace()`             | Ersetzt Platzhalter               |
| `modifyEntity()`        | Passt Platzhalter im Entity an   |
| `modifyItem()`          | Passt Platzhalter im Itemstack an |
| `toComponent()`         | Gibt Adventure-Component zurück   |
```
