# Creating a custom item json

TODO

# Unlocking your custom Item

Saves in Haste are done using "Facts", which are basically keys in the save file.

This fact allows the item to be displayed in the item list as an unlocked item.
```cs
FactSystem.SetFact(new Fact("[CustomItem]_ShowItem"), 1.0f);
```

This fact allows the item to be used and purchased in the shop.
```cs
FactSystem.SetFact(new Fact("item_unlocked_[CustomItem]"), 1.0f);
```

Below is a sample code that unlocks your items every time a save file is loaded :

This should be in your constructor.
```cs
On.SaveSystem.Load += (orig) => {
    HasteSave save = orig();
    UnlockItems();
    return save;
};
```

Put this method anywhere you feel like.
```cs
static void UnlockItems()
{
    FactSystem.SetFact(new Fact("[CustomItem]_ShowItem"), 1.0f);
    FactSystem.SetFact(new Fact("item_unlocked_[CustomItem]"), 1.0f);
}
```