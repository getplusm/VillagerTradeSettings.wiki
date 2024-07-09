## Default config VTS
```yml
# Settings:
#  # Sets whether shift-click will be available when buying
#  Shift_Buy:
#    Enabled: true
# Items:
#  # ID of the item (any ID)
#  random_id_1:
#    # The item that we will use as the replacement ID. If the trade recipe is for this item, then the plugin will work
#    Target_Item:
#      Item:
#        Material: BOOKSHELF
#      # You can specify the enchantment that should be on the item. This example does not use enchantment, so here []
#      # List of all enchantments: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
#      Enchants: []
#        # protection: 1 # Enchantment level. If not specified, the plugin will not work correctly!
#    # Trade configuration
#    Trade:
#      # Merchant item to be replaced with yours
#      # If you need a recipe that contains two items,
#      # you can specify them here, but you'll need to add them to the items section
#      # for the plugin to properly process the request.
#      Replace_Items:
#        # Any id
#        emerald:
#          Material: EMERALD
#      # If you do not set the quantity of the item, then we will set this number as the quantity
#      Price: 3
#      # Replacement items. Attention! The first replacement item will be the first item on this list.
#      Items:
#        # Any id
#        block:
#          Material: EMERALD_BLOCK
Plugin:
  # Command names that will be registered as main plugin commands.
  # Do not leave this empty. Split multiple names with a comma.
  Command_Aliases: villagertradesettings,vts
  # Localized plugin name. It's used in messages and with internal placeholders.
  Name: VillagerTradeSettings
  # Plugin prefix. Used in messages.
  # You can use %plugin_name_localized% placeholder for a plugin name.
  Prefix: '#ead931%plugin_name%#aaa8a8 » '
  # Sets the plugin language.
  # It will use language config from the '/lang/' sub-folder for specified language code.
  # By default it's 'en', so 'messages_en.yml' will be used.
  Language: en
Settings:
  Editor:
    Main:
      Gui:
        # Sets main editor gui name
        Name: Villager Trade Settings
    Villager:
      Trade:
        Item:
          Gui:
            # Sets the editor gui name
            Name: Villager Trade Items Settings
    Recipe:
      Gui:
        # Sets the editor gui name
        Name: Recipe Items Settings
  Villager:
    Recipe:
      # Sets whether non-custom recipes will be removed from the merchant
      Clear_Other: false
      # Sets a limit on adding custom recipes to the trader
      # Be careful, because if the chance of items is low and you have a limit,
      # then a resident may not get more than one custom recipe
      Limit: 3
      # Sets whether custom recipes will be added only when the merchant spawns or when it is updated too.
      One_Time: true
  Demand:
    # Sets whether merchant demand is enabled/disabled
    # Doc.Info:
    # Demand: This value is periodically updated by the villager that owns this merchant recipe based on
    # how often the recipe has been used since it has been last restocked in relation to its maximum uses.
    # The amount by which the demand influences the amount of the first ingredient is scaled by
    # the recipe's price multiplier, and can never be below zero.
    Enabled: false
  Special_Price:
    # Sets whether merchant special price is enabled/disabled
    # Doc.Info:
    # Special price: This value is dynamically updated whenever a player starts and stops trading with
    # a villager that owns this merchant recipe. It is based on the player's individual reputation with the
    # villager, and the player's currently active status effects (see PotionEffectType.HERO_OF_THE_VILLAGE).
    # The influence of the player's reputation on the special price is scaled by the recipe's price multiplier.
    Enabled: false
  # Disables the price multiplier for the merchant recipe
  Disable_Price_Multiplier: false
```