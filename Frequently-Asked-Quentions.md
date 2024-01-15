Before submitting an issue, please make sure your problem cannot be solved by one of these steps.

## General
### **The addon shows as out of date on classic servers?**
> * **Short answer**: Yes. Ignore that and tag the _load out of date_ box.
> * **Long answer:** Blizzard doesn't support tagging more than one server version that an addon can run on, so we have to pick just one. I pick retail, as that has more frequent patches and thus more relevant.

### **How do I hide/show the reagent bank?**
> Click on the reagent bank slot icon. You can do the same with any other slot.

### How do I sort items to the bottom of the window?
>  Enable "Reverse slot ordering" at frame options menu.

### I cannot see the items at the bank or other characters!
> * **Short answer**: make sure you have BagBrother enabled (comes packed with Bagnon and Combuctor).
> * **Long answer**: BagBrother caches the items for offline view. Without it, the addon does not know what you have stored at your other characters or in the bank. If you cannot find it in the addons list, then something might have gone wrong with your installation. Try to uninstall and reinstall it **manually**.

### How do I deposit/withdraw items from the void storage?
> 1. Right click the items you want to move.
> 2. Click on the "Transfer" button at the lower right corner of the void storage window.
> 3. A confirmation popup will appear. Confirm your deposit.

### How do I deposit all reagents in the reagent bank?
> Right click on the sorting button at the top of the bank window.

### How do I disable the item counts in tooltips?
> 1. Open the _Game Menu_ (press _esc_)
> 1. Go to the _Interface Options_ -> _Addons_ -> _Bagnon/Combuctor_ -> _General_
> 2. Look for an _Enable tooltip item count_ option and uncheck it

### How do I make a more specific search?
> Details about the search syntax can be found [here](https://github.com/Jaliborc/LibItemSearch-1.2/wiki/Search-Syntax).

### Items are disappearing when I put them in my bank/bags!
> Make sure that you have not accidentally hidden a bag from within the window.

### I deleted a character, but his or her items are still showing up in the listing.
> The addon cannot really know when you remove a character or transferred it to other server, so you need to delete that character's information manually.

> To do so, open up a Bagnon/Combuctor frame, and click the player selector button (the icon in the top left of the window that matches your character race and gender). From there, you can select and delete information about any character that you're not currently logged onto.

### Can you add tracking items in the mailbox?
> We do not have plans on implementing support. If you want that kind of information, you should probably check out an addon that stores more information about your characters, such as [Armory](http://www.wowinterface.com/downloads/info7952-Armory.html) or [Altoholic](http://www.wowinterface.com/downloads/info8533-Altoholic.html).

### What has happened to Bagnon Forever and Tooltips?
> * **Short answer:** _Forever_ has been replaced by BagBrother, while _Tooltips_ has been included in the addon itself.
> * **Long answer:** Relax. No one has taken your precious features. Now Bagnon comes with BagBrother, a caching system shared with Combuctor, and supports other caching systems, such as [Armory](http://www.curse.com/addons/wow/armory) and [BagSync](http://www.curse.com/addons/wow/bagsync). A new option to enable the tooltip counts has been added to the general configuration.

## Specific for Bagnon
### How do I display tokens?
> * **Short answer:** Install [Bagnon Currencies](https://wow.curseforge.com/projects/bagnon-currencies)
> * **Long answer:** In Bagnon's options menu, you need to have the option "Enable databroker frame" ticked. If that is enabled, you should see an area looking like "< >" on the lower end of the bag window, next to the money display. Those "<" are arrows on which you can click to cycle through your Broker plugins, like Bagnon Currencies.
    
> When you have no other plugins, Bagnon Currenciesshould show right up, otherwise you'll have to click a few times until you see either your tracked currencies or an empty area. If the latter shows up, just mark the currencies you want to watch.

### How do I disable Bagnon's guild bank or void storage?
> 1. Go to the character selection screen (the one that shows up after entering your account name and password or after logging out a character).
> 2. Click on the "Addons" button on the lower left corner of your screen.
> 3. Look for "Bagnon GuildBank" or "Bagnon VoidStorage" option and uncheck it