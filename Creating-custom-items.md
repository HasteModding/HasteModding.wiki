# Creating a custom item json

## Via the F1 Editor

TODO

## Via the `.hasteitem.json` file

<details>

<summary>An example dummy Item JSON</summary>

### `QuantumLeap.hasteitem.json` 

> This item is a barebones version of the Quantum Leap item from [Convergence](https://github.com/Leetram519/Haste-Convergence/tree/main)

```json
{
  "minorItem": false,
  "rarity": 0,
  "itemTags": [
    0,
    3,
    200,
    101
  ],
  "itemName": "QuantumLeap",
  "title": {
    "m_TableReference": {
      "m_TableCollectionName": "ConvergenceItems"
    },
    "m_TableEntryReference": {
      "m_KeyId": 0,
      "m_Key": "QuantumLeap_Title"
    },
    "m_FallbackState": 0,
    "m_WaitForCompletion": false,
    "m_LocalVariables": []
  },
  "usesTriggerDescription": true,
  "triggerDescription": {
    "m_TableReference": {
      "m_TableCollectionName": "ConvergenceItems"
    },
    "m_TableEntryReference": {
      "m_KeyId": 0,
      "m_Key": "QuantumLeap_trigger"
    },
    "m_FallbackState": 0,
    "m_WaitForCompletion": false,
    "m_LocalVariables": []
  },
  "usesEffectDescription": true,
  "description": {
    "m_TableReference": {
      "m_TableCollectionName": "ConvergenceItems"
    },
    "m_TableEntryReference": {
      "m_KeyId": 0,
      "m_Key": "QuantumLeap_desc"
    },
    "m_FallbackState": 0,
    "m_WaitForCompletion": false,
    "m_LocalVariables": []
  },
  "flavorText": {
    "m_TableReference": {
      "m_TableCollectionName": "ConvergenceItems"
    },
    "m_TableEntryReference": {
      "m_KeyId": 0,
      "m_Key": "QuantumLeap_flavor"
    },
    "m_FallbackState": 0,
    "m_WaitForCompletion": false,
    "m_LocalVariables": []
  },
  "iconScaleModifier": 1.0,
  "statsAfterTrigger": false,
  "cooldown": 20.0,
  "triggerType": 7,
  "triggerConditions": [],
  "effects": [],
  "stats": {
    "maxHealth": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "runSpeed": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "airSpeed": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "turnSpeed": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "drag": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "gravity": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "fastFallSpeed": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "fastFallLerp": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "lives": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "dashes": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "boost": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "luck": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "startWithEnergyPercentage": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "maxEnergy": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "itemPriceMultiplier": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "itemRarity": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "sparkMultiplier": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "startingResource": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "energyGain": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "damageMultiplier": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "sparkPickupRange": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "extraLevelSparks": {
      "baseValue": 0.0,
      "multiplier": 1.0
    },
    "extraLevelDifficulty": {
      "baseValue": 0.0,
      "multiplier": 1.0
    }
  },
  "effectEvent": {
    "m_PersistentCalls": {
      "m_Calls": [
      ]
    }
  },
  "keyDownEvent": {
    "m_PersistentCalls": {
      "m_Calls": [
      ]
    }
  },
  "keyUpEvent": {
    "m_PersistentCalls": {
      "m_Calls": [
      ]
    }
  },
  "references": {
    "version": 2,
    "RefIds": []
  }
}
```

</details>

| Key  | Default Value | Usage |
| ---- | ------------- | ----- |
| `minorItem`  | false | Whether this item is an actual item and not a "?" event reward. Most of the times, you want it to be false. |
| `rarity`  | 0 | The rarity of this item, from 0 (Common) to 3 (Legendary). |
| `itemTags`  | [] | This is used to qualify an item (Courier, SciFi...). We recommend editing those from the F1 editor until a proper tool or table is made. |
| `itemName`  | "yourItem" | The internal item name used for your item. |
| `title`  | --- | This is a translatable string that corresponds to the **Name** of your item. |
| `usesTriggerDescription`  | false | Whether to use your custom trigger description rather than the default generated trigger description. |
| `triggerDescription`  | --- | This is a translatable string that corresponds to the **Trigger Description** of your item. |
| `usesEffectDescription`  | false | Whether to use your custom effect description rather than the default generated effect description. |
| `description`  | --- | This is a translatable string that corresponds to the **Effect Description** of your item. |
| `flavorText`  | --- | This is a translatable string that corresponds to the **Flavor text** of your item. |
| `iconScaleModifier`  | 1.0 | The scale of your item icon. 0.1 means 10x smaller, 1.0 means default size, 10.0 means 10x bigger, and anything in between is valid |
| `statsAfterTrigger`  | false | Whether to display the stat changes **after** (true) the trigger, or **before** (false). |
| `cooldown`  | 15.0 | The cooldown of your item. |
| `triggerType`  | 8 | What triggers your item. We recommend editing this from the F1 editor until a proper tool or table is made. |
| `triggerConditions`  | [] | Conditions for your item to be activated successfully. If *one or more* condition returns false, your item won't be activated. |
| `effects`  | [] | Effects that happen once your item is activated successfully. |
| `stats`  | --- | All the stats that can be modified by your item. Default values for each stat are `"baseValue": 0.0, "multiplier": 1.0` |
| `effectEvent`  | --- | Relates to the `effects` value. See section below for more information. |
| `keyDownEvent`  | --- | This is used to call one or more C# methods on **key pressed**. This is used by the grappling hook and the teleport item for instance. |
| `keyUpEvent`  | --- | This is used to call one or more C# methods on **key released**. This is used by the grappling hook and the teleport item for instance. |
| `references`  | --- | All references to the effects are indicated here. See further for more information. |

### References and Events

**References and Events are Haste's way of embedding C# code into the `hasteitem` system.**

In `triggerConditions` or `effects`, you can indicate a `rid` field, as such
> Excerpt from CooldownReductionOnPerfectLanding.hasteitem.json
```json
...
"triggerConditions": [
    {
        "rid": 1000
    }
],
"effects": [
    {
        "rid": 1001
    }
],
...
```

The `rid` field is a unique identifier for a reference. Here, rid 1000 and 1001 are used to reference behavior defined later in the JSON.

> [!TIP]
> To remember what `rid` is, think of ***R***eference ***ID***entifier.
> Make sure that your `rid` is unique, otherwise you will run into issues.

The actual behavior of your item is defined in the references section of the JSON. Each reference entry contains:
- Type Information: This specifies the corresponding C# class (e.g., LandingType_IT, AddVariable_Effect) that holds the behavior logic.
- Data Object: This includes all the parameters (e.g. landingType, minAirTime, or amount) that customize the behavior for that particular item and method.

A reference entry might look like:
> Excerpt from CooldownReductionOnPerfectLanding.hasteitem.json
```json
{
    "rid": 1000,
    "type": {
        "class": "LandingType_IT",
        "ns": "",
        "asm": "Assembly-CSharp"
    },
    "data": {
        "landingType": 3,
        "compareType": 0,
        "minAirTime": 0.0,
        "maxAirTime": Infinity,
        "streak": 0,
        "resetStreakOnTrigger": true
    }
}
```

# Adding custom C# code for your item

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