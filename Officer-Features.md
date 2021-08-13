## Deleting Entries
Sometimes you make a mistake, or someone decides they no longer want an item after you've already taken away their DKP. That's ok, you can delete entries by opening up the PDKP addon via the minimap, selecting the appropriate tab (Loot for items, History for all other entries), expanding the entry, and Shift Right-Clicking the Reason text. This will pop up a box allowing you to "delete" the entry. The offending entry will be marked as deleted (hidden), and the addon will automatically create a new entry with the appropriate DKP given back to the player(s) in question. 

## DKP Officer
The DKP officer is the person in your raid who will be giving DKP out to the raid as you kill bosses and as items are being sold. Only officers are allowed to edit/be the DKP Officer. To mark someone as the DKP Officer, simply form a raid group, and right-click their unit frame, and select "Promote to DKP Officer" as shown below. This can be changed at any time by either promoting someone else or simply demoting the DKP officer.

![Promote_To_DKP_Officer](https://github.com/Bengejd/PantheonDKP/blob/release/Media/Github/Promote_to_dkp.jpg)

## Automatic Boss Kill Detection & DKP Award Popup.

By default when a boss is killed in a 25 man raid, the DKP officer will receive a popup saying "Gruul the Dragonkiller was killed! Award 10 DKP?" and they can either accept or decline that award. If accepted, everyone in the raid will automatically receive 10 DKP for that boss kill.

## Starting Item Auctions

To start an item auction, simply hold down the `Alt` key while clicking the item in the boss-loot frame, or in your personal bags. This will start a 30-second auction timer. During this time, players can place their bids in the designated bidding window that appears on their screen or they can whisper you from one of the commands listed in the [Bidding On Items](https://github.com/Bengejd/PantheonDKP/wiki/Bidding-on-Items) page.

The auction can be extended for however long you need, in increments of 10s, and can be ended early by the Master Looter, DKP Officer or Raid Leader if necessary. 

![Bid_Started_Example_Window](https://github.com/Bengejd/PantheonDKP/blob/release/Media/Github/Bid_Window_Example.jpg)

Once the auction timer has finished, you will automatically send out a raid warning with the winner's name and DKP amount. Please refer to the [Bidding On Items](https://github.com/Bengejd/PantheonDKP/wiki/Bidding-on-Items) page for specifics on how this is determined.

You can also view the bids by clicking the ">" arrow in the bidding window. While an auction is active, this will only show the player's names in the order that the bids were received, but after the auction finishes, this will show all bid amounts, in descending order, with the winner at the top.

![Bid_Finished_Example](https://github.com/Bengejd/PantheonDKP/blob/release/Media/Github/Bid_Finished_Example.jpg)

This will automatically create an entry with the appropriate item and bid amount in the DKP Adjustments window, within the addon, but you will need to select the winner & manually submit the DKP change.

![Item_Win_Example](https://github.com/Bengejd/PantheonDKP/blob/release/Media/Github/PantheonDKP_Item_Win_example.jpg)