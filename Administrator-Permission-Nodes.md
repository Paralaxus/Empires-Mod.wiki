### Command Permissions Nodes

***

## Administrators:
**_[All Permission Nodes Come with - (exception) and * (all) support]_**
***

> Node:
>> Command Syntax:
>>> Brief Description:
***


> **Empires.adm.cmd**
>> /empireadmin
>>> Parent Permission For Administrator Commands.
***
> **Empires.adm.cmd.config**
>> /empireadmin config <command>
>>> Parent Permission For Administrator Config Commands.
***
> **Empires.adm.cmd.config.reload**
>> /empireadmin config reload
>>> Reloads The Configuration File Into The Server.
***
> **Empires.adm.cmd.config.reset**
>> /empireadmin config reset
>>> Parent Permission For Configuration Reset Commands.
***
> **Empires.adm.cmd.config.reset.defaultRanks**
>> /empireadmin config reset ranks
>>> Resets Default Ranks
***
> **Empires.adm.cmd.config.reset.wild**
>> /empireadmin config reset wild
>>> Resets Wilderness Configuration
***
> **Empires.adm.cmd.config.reset.defaultFlags**
>> /empireadmin config reset defaultFlags
>>> Resets defaultFlags Configuration
***
> **Empires.adm.cmd.desc**
>> /empireadmin desc <empire> <newdesc>
>>> Let's An Administrator Alter The Description Of An Empire.
***
> **Empires.adm.cmd.update**
>> /empireadmin update <command>
>>> Parent Permission For Update Commands
***
> **Empires.adm.cmd.update.ranks**
>> /empireadmin update ranks
>>> Updates Ranks
***
> **Empires.adm.cmd.add**
>> /empireadmin add <Citizen> <Empire> [Rank]
>>> Adds A Citizen To An Empire With An Optional Specified Rank.
***
> **Empires.adm.cmd.delete**
>> /empireadmin delete <Empire>
>>> Forcibly Deletes An Empire (No Questions Asked)
***
> **Empires.adm.cmd.new**
>> /empireadmin new <name>
>>> Creates An Administrator Empire.
***
> **Empires.adm.cmd.kick**
>> /empireadmin kick <Citizen> <Empire>
>>> Kicks A Citizen From A Specified Empire.
***
> **Empires.adm.cmd.res**
>> /empireadmin res <command>
>>> Parent Command For Citizen Related Commands.
***
> **Empires.adm.cmd.blocks**
>> /empireadmin blocks <command>
>>> Parent Permission For Block Related Commands.
***
> **Empires.adm.cmd.blocks.info**
>> /empireadmin blocks info <empire>
>>> Returns Information About An Empire's Territory.
***
> **Empires.adm.cmd.blocks.extra**
>> /empireadmin blocks extra <command>
>>> Parent Permission For Editing An Empire's Blocks.
***
> **Empires.adm.cmd.blocks.extra.set**
>> /empireadmin blocks extra set <empire> <amount>
>>> Sets The Extra Claims Of An Empire. (deprecated)
>>>> Soon: Converting claims to be solely dependent on power.
***
> **Empires.adm.cmd.powerboost**
>> /empireadmin powerboost <citizen> <amount>
>>> Increases power of a Citizen
***
> **Empires.adm.cmd.blocks.extra.add**
>> /empireadmin blocks extra add <empire> <amount>
>>> Adds Extra Claims To An Empire. (deprecated)
>>>> Soon: Converting claims to be solely dependent on power.
***
> **Empires.adm.cmd.blocks.far**
>> /empireadmin blocks far <command>
>>> Parent Permission For Adding Far Claims.
***
> **Empires.adm.cmd.blocks.far.set**
>> /empireadmin blocks far set <empire> <amount>
>>> Sets Far Claims For An Empire To A Specific Value.
***
> **Empires.adm.cmd.blocks.far.add**
>> /empireadmin blocks far add <empire> <amount>
>>> Adds Far Claims To An Empire's Current Amount.
***
> **Empires.adm.cmd.blocks.far.remove**
>> /empireadmin blocks far remove <empire> <amount>
>>> Removes Far Claims From An Empire's Current Amount.
***
> **Empires.adm.cmd.res.blocks**
>> /empireadmin res blocks <command>
>>> Parent Permission For Citizen Claim Modifiers
>>>>Deprecated
***
> **Empires.adm.cmd.res.blocks.extra**
>> /empireadmin res blocks extra <command>
>>> Sub-Parent Permission For Citizen Claim Modifiers
>>>>Deprecated
***
> **Empires.adm.cmd.res.blocks.extra.set**
>> /empireadmin res blocks extra set <citiEn> <amount>
>>> Sets Extra Claims For A Citizen To A Specific Value.
>>>>Deprecated
***
> **Empires.adm.cmd.res.blocks.extra.add**
>> /empireadmin res blocks extra add <citiEn> <amount>
>>> Adds Extra Claims To An Citizens Current Amount.
>>>>Deprecated
***
> **Empires.adm.cmd.res.blocks.extra.remove**
>> /empireadmin res blocks extra remove <citizen> <amount>
>>> Removes Extra Claims From A Citizen.
>>>>Deprecated
***
> **Empires.adm.cmd.ranks**
>> /empireadmin ranks <command>
>>> Parent Permission For Editing The Ranks Of Empires.
***
> **Empires.adm.cmd.ranks.add**
>> /empireadmin ranks add <empire> <name> <template_rank>
>>> Creates A New Rank For The Specified Empire.
***
> **Empires.adm.cmd.ranks.remove**
>> /empireadmin ranks remove <empire> <name>
>>> Removes A Rank For The Specified Empire.
***
> **Empires.adm.cmd.ranks.set**
>> /empireadmin ranks set <empire> <name> <type>
>>> Changes A Rank's Type For A Specified Empire.
***
> **Empires.adm.cmd.ranks.perm**
>> /empireadmin ranks perm <command>
>>> Parent Permission For All Nested Rank Permissions.
***
> **Empires.adm.cmd.ranks.perm.add**
>> /empireadmin ranks perm add <empire> <rank> <node>
>>> Adds A Permission Node To The Specified Empire Rank.
***
> **Empires.adm.cmd.ranks.perm.remove**
>> /empireadmin ranks perm remove <empire> <rank> <node>
>>> Removes A permission Node From The Specified Empire Rank.
***
>**Empires.adm.cmd.ranks.reset**
>> /empireadmin ranks reset <empire>
>>> Resets An Empire's Ranks To Default Values
***
>**Empires.adm.cmd.ranks.perm.list**
>> /empireadmin ranks perm list <empire> <rank>
>>> Lists The Permissions Nodes Of An Empire's Rank.
***
>**Empires.adm.cmd.safemode**
>> /empireadmin safemode <on/off>
>>> Triggers SafeMode (Whitelists Server/Kicks All).
***
>**Empires.adm.cmd.db**
>> /empireadmin db <command>
>>> Parent Permission For Database Related Commands.
***
>**Empires.adm.cmd.db.purge**
>> /empireadmin db purge
>>> Wipes All Citizens/Empires From The Universe.
***
>**Empires.adm.cmd.db.reload**
>> /empireadmin db reload
>>> Reloads The Database.
***
>**Empires.adm.cmd.perm**
>> /empireadmin perm <command>
>>> Parent Permission For Altering Empire Permissions.
***
>**Empires.adm.cmd.perm.empire**
>> /empireadmin perm empire <command>
>>> Parent Permission For Altering Empire Permissions.
***
>**Empires.adm.cmd.perm.empire.list**
>> /empireadmin perm empire list <empire>
>>> Lists All Permissions Of A Specified Empire.
***
>**Empires.adm.cmd.perm.empire.set**
>> /empireadmin perm empire set <empire> <flag> <true/false>
>>> Sets A Flag To True/False For A Specified Empire.
***
>**Empires.adm.cmd.perm.empire.toggle**
>> /empireadmin perm empire toggle <empire> <flag>
>>> Toggles A Flag For An Empire.
***
>**Empires.adm.cmd.perm.empire.whitelist**
>> /empireadmin perm empire whitelist <empire>
>>> Toggles Whitelister Tool Of Specified Empire.
***
>**Empires.adm.cmd.perm.wild**
>> /empireadmin perm wild <command>
>>> Parent Permission For Wilderness Permission Cmds.
***
>**Empires.adm.cmd.perm.wild.list**
>> /empireadmin perm wild list
>>> Lists All Wilderness Flag Permissions.
***
>**Empires.adm.cmd.perm.wild.set**
>> /empireadmin perm wild set <flag> <value>
>>> Sets Wilderness Flag Permissions
***
>**Empires.adm.cmd.perm.wild.toggle**
>> /empireadmin perm wild toggle <flag>
>>> Toggles Wilderness Flag Permissions
***
>**Empires.adm.cmd.claim**
>> /empireadmin claim <empire> [Range]
>>> Claims Territory For An Empire.
***
>**Empires.adm.cmd.claim.chunkload**
>> /empireadmin claim chunkload
>>> Chunkloads A Claim.
***
>**Empires.adm.cmd.claim.chunkunload**
>> /empireadmin claim chunkunload
>>> Un-chunkloads A Claim.
***
>**Empires.adm.cmd.claim.chunkload.all**
>> /empireadmin chunkload all <empire>
>>> Chunkloads All Claims Of An Empire.
>>>> WARNING: Can Cause Massive Lag.
***
>**Empires.adm.cmd.claim.chunkunload.all**
>> /empireadmin chunkunload all <empire>
>>> Un-Chunkloads All Claims Of An Empire.
>>>> WARNING: Can Break Things In An Empire...
***
>**Empires.adm.cmd.unclaim**
>> /empireadmin unclaim
>>> IF Within A Claim, It Will Be Unclaimed.
***
>**Empires.adm.cmd.help**
>> /empireadmin help [page]
>>> Displays All Administrator Related Commands.
***
>**Empires.adm.cmd.syntax**
>> /empireadmin syntax <command>
>>> Displays Correct Syntax For The Command.
***
>**Empires.adm.cmd.debug**
>> /empireadmin debug <command>
>>> Parent Permission For Debugging Commands.
***
>**Empires.adm.cmd.debug.item**
>> /empireadmin debug itemClass
>>> Returns The Classpath For A Held Item.
***
>**Empires.adm.cmd.plot**
>> /empireadmin plot <command>
>>> Parent Permission For Plot Admin Commands.
***
>**Empires.adm.cmd.plot.show**
>> /empireadmin plot show <empire>
>>> Shows An Empire's Plot
***
>**Empires.adm.cmd.plot.perm**
>> /empireadmin plot perm <command>
>>> Parent Permission For Empire Plot Perms.
***
>**Empires.adm.cmd.plot.perm.set**
>> /empireadmin plot perm set <empire> <plot> <flag> <value>
>>> Sets The Permission Flag For An Empire's Plot.
***
>**Empires.adm.cmd.plot.perm.toggle**
>> /empireadmin plot perm toggle <empire> <plot> <flag>
>>> Toggles The Permission Flag For An Empire's Plot.
***
>**Empires.adm.cmd.plot.perm.list**
>> /empireadmin plot perm list <empire> <plot>
>>> Lists All Permission Flags For An Empire's Plot
***
>**Empires.adm.cmd.plot.rename**
>> /empireadmin plot rename <empire> <plot> <newname>
>>> Renames An Empire's Plot.
***
>**Empires.adm.cmd.plot.add**
>> /empireadmin plot add <command>
>>> Parent Permission For Adding Owners/Members.
***
>**Empires.adm.cmd.plot.add.owner**
>> /empireadmin plot add owner <empire> <plot> <citizen>
>>> Adds An Owner To The Empire's Plot.
***
>**Empires.adm.cmd.plot.add.member**
>> /empireadmin plot add member <empire> <plot> <citizen>
>>> Adds A Member To The Empire's Plot.
***
>**Empires.adm.cmd.plot.remove**
>> /empireadmin plot remove <empire> <plot> <citizen>
>>> Removes A Citizen From An Empire's Plot.
***
>**Empires.adm.cmd.plot.info**
>> /empireadmin plot info <empire> <plot>
>>> Returns Information About An Empire's Plot.
***
>**Empires.adm.cmd.plot.delete**
>> /empireadmin plot delete <empire> <plot>
>>> Deletes A Empire's Plot.
***
>**Empires.adm.cmd.plot.hide**
>> /empireadmin plot hide
>>> Vanishes The Plot.
***
>**Empires.adm.cmd.plot.borders**
>> /empireadmin plot borders <command>
>>> Parent Permission For Plot Borders
***
>**Empires.adm.cmd.plot.borders.show**
>> /empireadmin plot borders show <empire>
>>> Displays The Borders of An Empire's Plots.
***
>**Empires.adm.cmd.plot.borders.hide**
>> /empireadmin plot borders hide <empire>
>>> Hides The Borders of An Empire's Plots.
***
>**Empires.adm.cmd.plot.rename**
>> /empireadmin plot rename <empire> <newname>
>>> Renames An Empire's Plot.
***
>**Empires.adm.cmd.spawn**
>> /empireadmin spawn <empire>
>>> Teleport To The Spawnpoint of An Empire.
***