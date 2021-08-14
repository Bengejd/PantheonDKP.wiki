These are some of the planned features that I have for PDKP. If you think of or discover a feature in another addon that you wish to be present in PDKP that isn't present in this list, feel free to submit a feature request or DM me in discord.

# Thought Out Features

### Auctioning

- [ ] Add the ability for the DKP officer to remove "faulty" or "troll" bids.
- [ ] Add ability to re-calculate who the winner was if someone cancels their bid after the auction timer has finished.
- [ ] Add Bid Headers to the bidding frame (Name | Bid | Cost)?
- [ ] Add a PDKP Bid tooltip when hovering over eligible loot items

### DKP

- [ ] Allow Phase decay's to occur (50%).
- [ ] Add the Lockouts tab interface
- [ ] Add the options tab interface
    - [ ] Opt: Auto Accept Invite Option
    - [ ] Opt: Enable / Disable invite whisper filters
    - [ ] Opt: Enable / Disable Comm Cache when in non-guild instances
    - [ ] Opt: Enable / Disable Comms when in a non-guild party, raid or battleground (would disable the above opt).
- [ ] Allow for new Adjustment reasons to be added on the fly.
- [ ] Allow for Boss Kills (+10) & Decay (-10%) amounts to be altered by the Guild Master.
- [ ] Enable PUG DKP totals to be seen in the member's list.

### Misc
- [ ] Ability to create weekly "Rosters" within the addon.

# Ideas

### Optimize Raid Groups
- [ ] Allow for a single-click button to optimize the raid groups for maximum DPS from the Raid-Tools window.
    - [ ] Group 1 will always be the tank group, and the goal is survivability.
    - [ ] Groups 2-8 will always prioritize DPS over anything else.

### Guild Member Rankings
- [ ] Allow officers to "Rank" the guild members from most reliable to least reliable (👎) in each particular class/role.

### Raid Assignments
- [ ] Allows you to assign particular people to healing (MainTank, RaidHealers, etc...)
- [ ] An interface of what healers are in the raid (Paladins, Priests, Druids, Shamans)
- [ ] Recommended healers based on what their class is / how many healers are already assigned & the content you are doing.
- [ ] RaidWarning when certain healers are dead ("MainTank Healer XYX is down")
- [ ] Allows healing assignments to change per fight / boss
- [ ] Allow assignments for dispels, de-curses, de-posions.
- [ ] Allow assignments for sheep / hibernate.
- [ ] Auto mark targets based on name and mouse-overs (Hibernates / Sheeps based on target name).

### Benched Players?
Players can set themselves as being "benched" in-game, this requires them to login onto the character they were benched on, and mark themselves as "benched".

They can then, play any other character on their account that has the PDKP addon enabled, and is in the guild. They must be online within +- 10 minutes of a boss kill in order to receive automatic benched DKP for that kill.
Officers can request that they join the raid group via a "request" button. The benched list will be accessible via the raid-tools frame.

# Addon Development
- [ ] Version checker that disables your addon if it is incompatible with the latest release.
- [ ] Create a link somewhere in the addon that will give you the link to the issue tracker.
- [ ] Create a system that will allow for detection of "Catastrophic Failures" of the addon, and provide the developer with the necessary addon information.
- [ ] Unregister WhoIsDKP after it has already been set, but re-register when joining a group.

***
[Previous Page](https://github.com/Bengejd/PantheonDKP/wiki/Guild-Permissions)