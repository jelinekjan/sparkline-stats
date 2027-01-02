# Changelog

What is new in each version of the Sparkline Stats addon, newest first.

## 0.7.1 (2027-01-02)

From level 20 the addon tells your guild about your new levels by itself, a click on a chart of the strip opens just that graph, and the numbers and averages follow the hours you choose.

### Added

- Click a chart of the strip to open it alone in the graph window: twice as high, with its legend and the zone table, and with the same hours as in the strip. Another click closes it, and a click on another chart switches to that one. You can choose other hours there; the strip and the window with all the graphs keep theirs. A click on the corner readout or on the scorecard shows all the graphs again. The click works in combat and with a locked strip, too; in combat the graph takes in new data after the fight.

### Changed

- From level 20 the addon tells your guild about a new level by itself, in one line, for example "Sparkline Stats: level 56 in 7h 30m - 24.1k XP/h, 7.6g/h". This is on after the update, unless you had chosen Never. To switch it off, untick Level-up to guild under Sharing in the settings (right-click menu > Settings). The line goes only to your guild, after the fight and at most once in ten minutes, and it leaves the gold out when you spent more than you earned. The first time, a message only you can see says that it went out and where to switch it off. The card that asked you after a new level is gone.
- The number above a chart of the strip is now your average over the hours chosen above it, not always over your last 15 minutes of play. The two average lines follow the same hours, in the strip and in the graph window: one is the average over a quarter of them, the other over all of them, so 1 and 4 hours when you choose 4h. The corner readout and the scorecard keep their times.
- What you share from a graph is from the hours you chose for it and says so, for example "Sparkline Stats: level 56, 50% - XP/h 30.4k last 4 hours" or "Sparkline Stats: Gold/h 7.6g last 4 hours - session 1g 20s".
- The reputation graph has a line for each of the four factions that changed the most. It starts at zero and adds up what you gain, a loss takes it down, and nothing is cut off at the top any more. Hover it for what came in at that moment and the total so far, for the other factions too.
- Each faction keeps its colour: the same in the strip, in the graph window and over any hours. Only when two factions in one graph would have the same colour does the one that changed less get another one there.
- The labels of the scorecard are just XP/h, Gold/h and Honor/h. Hover it to see which time the numbers are from.
- In the game's own list of addons, the description now mentions your honor and reputation, too.

### Fixed

- On Forever and Retail, DPS and HPS below 1,000 in the now column had decimals during a fight and could be cut off. Now they are whole numbers.
- On Forever and Retail, when you reloaded the interface during a battleground, kills that gave no honor were counted as well. Now a kill counts only when honor came with it.
- Awarded in the legend of the honor graph was cut off. Now the whole word fits, in every language.
- A search in the game's settings could end with a message that Sparkline Stats had been blocked. Now the addon's buttons stay out of that search.
- In Czech, the texts about battlegrounds had the wrong preposition.

## 0.7.0 (2026-12-31)

The addon now tracks your honor and your reputation with each faction, in a battleground your kills and honor take the place of gold, and at the maximum level honor or reputation takes the place of XP.

### Added

- Honor per hour. While you gain honor, the corner readout has a row Honor/h for your last 15 minutes, 1 hour, 4 hours and 8 hours of play, and the graph window a graph of honor: from kills, awarded and other, with the 15 and 60 minute averages. On Classic Era the game only estimates the honor of a kill, so the number is marked est.
- Reputation by faction. The graph window shows every faction you gain or lose reputation with, losses below the line. Hover a column for the amounts and for the time to the next standing at the pace of the time shown. The scorecard lists up to three factions under its numbers, with their reputation per hour over your last 15 minutes of play.
- At the maximum level, or with XP gain switched off, honor takes the place of XP in the strip, the graph window and the scorecard. When you gained no honor in that time, it is reputation, and without either the place stays empty.
- In a battleground your kills take the place of gold on the scorecard, and the gold chart of the strip and of the graph window makes room for your honor there. Only kills that gave honor count, so the game's scoreboard can show more. On the Classic clients the columns have the class colours of the players you killed. On Forever and Retail they show honor from kills and awarded honor, and after the match the hover text lists the deaths of the enemy team by class. Gold comes back when you leave.
- New charts for the strip: Strip: Honor, Strip: Reputation and, on Forever, Strip: Rank Points, in the right-click menu and in the settings. The strip holds at most three charts, so switch one off first.
- The session summary has rows for honor, honorable kills and up to five factions, on Forever and Retail also for the deaths of the enemy team by class.
- The graphs of honor, reputation and the battleground have share icons, for example "Sparkline Stats: Warsong Gulch 12m - 9 kills, 640 honor". The scorecard is now under Share in the right-click menu, too.

### Changed

- The lines of the corner readout, the DPS graph and the gold graph are easier to read and say which time they are about, for example "Sparkline Stats: XP/h 186k current, 169.2k average - Gold/h 16.2g last hour, 6g average - 302 DPS - 402 HPS". Current is your last 15 minutes of play, average your last 4 hours. In the line of the DPS graph, Current is the zone you are in.
- The zone table no longer sends DPS to guild, party or raid. To say, yell or a chat channel it sends the zone you are in, in the same words as the corner readout and with numbers from that zone alone.
- The lines of the corner readout, the DPS graph and your current zone leave out a DPS or HPS that hardly counts, such as the few hits of a healer.
- In a battleground the scorecard sends only your XP, because it does not show gold there.
- In a battleground the right-click menu of the party meter says Report to Battleground, which is where the numbers go.
- When you reach the maximum level, XP disappears from the corner readout and the scorecard at once, even in combat. The strip and the graph window follow after the fight.
- German, Italian, Spanish, Brazilian Portuguese and Traditional Chinese use more of the words players use themselves.

### Fixed

- On Forever and Retail, when you reloaded the interface in the middle of a fight, the rest of that fight was missing from your own numbers. Now all of it counts, once, and the time the interface needs to load does not lower your DPS and HPS. In the fight log such a fight can have more than one row.
- On Retail, when you went straight from one group to another, or joined a group right after a fight of your own, the first fight with the new group could be missing from the party meter. Now it counts.
- On Retail, dispels of your own fight were lost when you reloaded the interface right after it, and after Reset they could turn up in your next fight. Now they stay with their fight.

## 0.6.3 (2026-12-30)

You can share your XP and gold right from the scorecard, a fight right after a flight counts for the zone where you land, and the party meter keeps fights it used to lose.

### Added

- The scorecard has the same share icons as the corner readout: hover it to see them. They send its two numbers to your guild, party or raid, to say, yell or a chat channel, for example "Sparkline Stats: XP/h 57k current - Gold/h 12.6g last hour". A number that is 0 or not shown is left out, so at the maximum level only the gold goes out. Show share icons in the settings turns them off together with the others.

### Changed

- On the Classic clients, Total of the party meter in a battleground now grows every second while you fight, not only when the fight ends.

### Fixed

- A fight that began in the first moment after you landed from a flight path stayed with the zone you had left: its row in the fight log and the healing right after it, on Retail also its damage, healing and time in combat. Now all of it counts for the zone where you landed. Rows that are already in your fight log stay as they are.
- On Forever and Retail, the party meter lost a whole fight when you reloaded the interface more than once during it. Now the fight counts, and only once.
- On Retail, your last fight was missing from the party meter when you left the group within about two seconds after it. Now it counts for that group or, when the game no longer shows what the others did, for you alone.
- On Retail, the party meter missed your dispels in a fight without damage or healing right after you logged in. Now they count, a moment after the fight.
- In a battleground, the hover text of the Report button said "Report to the raid". Now it says "Report to the battleground", which is where the numbers go.
- The description of Show share icons in the settings said that everything goes out in one line. Now it says that the zone table sends a line for each zone to guild, party or raid.

## 0.6.2 (2026-12-30)

In a raid your numbers reach the whole raid, a flight counts for the zone where you land, and the party meter no longer counts pauses as combat.

### Added

- The game's own list of addons describes Sparkline Stats in the language of your game, in all the game's languages the addon speaks.

### Changed

- The time on a flight path now counts for the zone where you land, not for the one you left: in the zone table, in the colours of the graphs and in the session summary. It moves there when you land, also after a /reload or a logout on the way. Earlier flights stay as they are.
- In a raid group, To party is now To raid and the icon P is R: your numbers reach the whole raid, not only your own subgroup. In a battleground they go to the battleground chat.
- In a battleground, the party meter's report and your zones are a heading and at most five lines, also with Shift.
- In a battleground the party meter shows only Total, for the whole visit. The group fights there almost without a pause, so its last three fights said little. On the Classic clients the numbers there come after each of your fights, not during it.
- In a dungeon, a raid or a battleground the title of the party meter is just the name of the place, so a long name fits better.
- The cross and the lock of the corner readout are level with its column headings.

### Fixed

- On Forever and Retail, Total and the length of a fight in the party meter could be far too long after a pause, for example in a battleground or with a boss after a break, and DPS and HPS too low. Now only the time the group really fought counts. A Total that is too long already stays so until a new group, a new visit or Reset in the right-click menu of the window.
- On the Classic clients, healing in the first 5 seconds after a fight was lost. Now it belongs to that fight, as on Forever and Retail, in the party meter for everyone in the group.
- After slow play, new XP and DPS columns could all be cut off at the same height. Now the scale follows your latest columns.
- The zone you are in could change its colour while you were there. Now it keeps it, and a zone that looks too much like it gets another one.
- The fight log could open over the graph window when you had moved that window. Now it opens beside it, unless you have moved the fight log yourself.
- The names of supporters could have boxes in place of letters the game's font cannot show. Now the addon writes the nearest plain letter.

## 0.6.1 (2026-12-29)

The graph window shows up to your whole history, each chart of the strip has its own range, and the party meter also works without a group.

### Added

- The graph window can show your last 1, 4, 8 or 24 hours of play or, with All-time, everything since you first played the character with the addon. Click a range at the top: the graphs, the legend and the zone table all follow, and each character remembers its choice. It starts at 1 hour, as before. The addon now keeps this history for good. Of play before this update it knows only up to your last 25 hours in detail; older columns show the average of each level, without zone colours.
- The party meter also works without a group, with one bar for you. Total is your visit to the dungeon you are in, elsewhere your time without a group. If you do not want it, untick Show party meter in the right-click menu or in the settings.
- You can send your zones to guild or party. The G and P icons at the zone table, and Share > Zone in the right-click menu, now send the five zones where you spent the most time, a line for each, in the range chosen in the graph window. Shift-click sends all eight. Say, yell and chat channels still get one line about the zone you are in.
- A small lock beside the cross of each window, the scorecard, the corner readout and the strip locks just that part. The lock of the strip keeps its size too. Lock position in the right-click menu or in the settings still locks or unlocks everything at once.
- A click on the scorecard opens or closes the graph window, like a click on the corner readout.
- A chart with no data yet no longer stays empty without a word: it counts down to its first data, or says that DPS and HPS begin with your next fight.

### Changed

- Each chart of the strip has its own range: a click on 1h, 4h, 8h or 24h switches only that chart. Strip range in the right-click menu switches all of them. After the update all three start with the range the character had.
- The zone table shows the range chosen in the graph window. The numbers it had until now, for the character's whole history, are under All-time.
- The graphs and the strip show HPS only for a character that heals, and leave out DPS for one that does almost nothing but heal.
- After you leave a group, its numbers stay in the party meter until you do something in a fight of your own. The group's total stays even then, as Last group: click the line under the title to get to it. It is gone when another group has its first fight.
- The handles for the size of the strip are easier to see: lighter, over the whole height of the strip, and yellow under the mouse.
- When you lose the connection and log in again within 15 minutes, your session goes on. Until now a new one began.
- On Forever and Retail, when you leave combat and come back while your group is still fighting, HPS in the now column shows your healing over the group's whole fight instead of a dash.
- New default places: on the Classic clients the strip is narrower and leaves the target frame free, with the corner readout under it, and on Retail the strip is a little lower and further from the minimap. When you update, everything stays where you have it; Reset positions takes it to the new places.

### Fixed

- Choosing another language no longer reloads the interface by itself: the game does not allow addons to do that, so the Reload button did not work. The addon now tells you to type /reload. The language also changes with your next login.
- On Retail, a character that reached level 10 had no DPS, HPS or party meter until the next /reload or login. Now they start right away. Below level 10 the DPS charts and the party meter say No damage data yet, with the game's reason.
- Zones that touch in a graph, in its legend or in the zone table could have the same colour or one that looked almost the same. Now the zone where you have spent less time gets another colour. Some of your zones may change colour after the update.
- After a break, the first XP columns could all be cut off at the same height. Now the scale leaves room for them. The same goes for DPS.
- A narrowed chart of the strip could have an empty strip at its left edge. Now its columns always fill it.
- When you made a chart wider with the strip at the right edge of the screen, the strip moved to the left. Now it stays where it is, and the chart grows only as far as there is room.
- Messages that count down the seconds said "in 1 seconds". In Brazilian Portuguese, raid had the wrong gender.

## 0.6.0 (2026-12-28)

The addon speaks eleven languages, you choose the size of the strip, and healing right after a fight counts for that fight.

### Added

- Besides English, the addon now speaks German, Spanish (EU and Latin America), French, Italian, Brazilian Portuguese, Korean, Simplified and Traditional Chinese and Czech. It starts in the language of your game. Language in the settings picks another one for all your characters, from those your game can show; the addon asks first and then reloads the interface for you. What it sends to other players is always in English.
- You can change the size of the strip. Drag the right edge of a chart to make that chart wider or narrower, or the bottom right corner of the strip to make all the charts taller or shorter. The handles appear when you hover the strip, unless you locked the position or you are in combat. Double-click a handle for the default size.
- Strip range in the right-click menu switches the strip between 1, 4, 8 and 24 hours, like a click above a chart.

### Changed

- Each character now remembers its own range of the strip and which of its charts are on. A character that has not chosen yet starts with what you had before.
- A column of the strip now stands for as many minutes as the width of its chart needs, from 1 to 48, and the hover text says how many. At the default width nothing changes.
- When you click another range during a fight, it lights up at once. The charts follow after the fight.
- When the strip is in the upper half of the screen, its hover text opens below it and no longer covers the charts.
- The strip has a new default place near the top right corner of the screen, and on the Classic clients the corner readout has one below it. When you update from 0.5.3, your windows stay where they are, even if you have never moved them; Reset positions takes them to the new places.
- The numbers of your last group are now gone from the party meter only when your new group has its first fight. If the new group ends before that, they come back.
- The session summary leaves out Levels gained when it would say +0.0.

### Fixed

- On Forever and Retail, healing in the first seconds after a fight was added to your next fight. Now it belongs to the fight that has just ended, as in the game's own damage meter.
- Show party meter stayed ticked after you closed the window with its cross, so it took two clicks to bring it back. Now the cross takes the tick away too, and one click is enough.
- After a large quest, the average line could run along the top edge of the XP graph. Now the scale leaves room for it, in the strip and in the graph window.
- A thin light line could appear between two columns of the same zone in the strip.

## 0.5.3 (2026-12-28)

The party meter keeps counting when a player is replaced, the strip fits smaller screens, and two more parts have a cross.

### Added

- The scorecard and the corner readout have a cross that hides them. Show scorecard and Show corner readout in the right-click menu or in the settings bring them back.
- The Report button of the party meter has a hover text in a party and without a group too. It says where the report goes, and that a right-click reports elsewhere.

### Changed

- When three charts of the strip would take more than 60% of your screen's width, the whole strip is now drawn smaller: width, height and text together. Until now only the charts got narrower, once they did not fit. The corner of the strip stays where you put it, and on a wide screen nothing changes.
- The charts of the strip are now directly in the right-click menu, as Strip: XP, Strip: Gold and Strip: DPS and HPS. The Strip submenu is gone.
- In a party, Total of the party meter now has everyone who did something, also the players who left, even when that makes more than five. A member who has done nothing yet is there only while there is room. Report sends the same list; with six players or more it goes out one line a second.
- On the Classic clients, the strip now starts under your player frame and the corner readout to the left of the minimap. If you have moved them, they stay where you put them; Reset positions takes them to the new places.
- Gold per hour over the last 8 hours no longer jumps each time an hour of play ends. For a character you played with 0.5.1 or older, this begins once the addon has 8 hours of play minute by minute.
- The Pace line you share leaves out values that are 0. When no value is left, you cannot share it.
- While you wait for the next share, the third share icon counts down the seconds.
- When a message has nowhere to go, for example because you are not in a group, the addon now says that first, and not how many seconds you have to wait. Report of the party meter then also tells you to right-click the meter for guild, say or yell.

### Fixed

- Party meter on Forever and Retail: when a player left the group and another one took the place, the meter stopped counting until the game's own damage meter was reset. Now it goes on, and the lengths of boss fights are right in such a group too.
- Party meter on Forever and Retail: the beginning of your group's first fight could be missing when the game's own damage meter was empty before it.
- On the Classic clients, the hit that starts a fight was missing from your damage, because the game puts you in combat only after it. Your hits and your pets' from the 2 seconds before a fight now count in it, also in the party meter.

## 0.5.2 (2026-12-27)

XP per hour, 1 to 24 hours in the strip, and a party meter that stays after the group.

### Added

- The strip can look back 1, 4, 8 or 24 hours of play. Click 1h, 4h, 8h or 24h above a chart and all the charts switch. It starts at 4 hours, as before, and the addon remembers your choice. A column stands for 1, 2, 4 or 12 minutes. Until now the addon kept only your last 5 hours minute by minute, so after the update 8h and 24h fill up as you play.
- Right-click the party meter for a menu that reports what the window shows to your party (or raid or battleground), guild, say or yell. Say and yell get one line with as many of the first players as fit into it, the others a line for each player; from a raid it is the first five. The 15 seconds between shares apply here too.
- Reset in the same menu starts Total of the party meter again at once, without a question. The last three fights stay.
- The addon shows its version: in the first row of its settings, and next to its name when you hover the minimap button.

### Changed

- XP is now per hour instead of per minute, like gold: in the readout, the scorecard, the graphs, the strip, the zone table, the session summary and the lines you share. The numbers are 60 times higher, so 390 XP/min is now 23.4k XP/h. A column of the graphs is still one minute, and hovering it still shows the XP you gained in that minute.
- The party meter stays on the screen after you leave the group, with Total and the last three fights, also after you log out and in, until you close it with its cross or a new group begins. Report is grey without a group, but the right-click menu still reports to guild, say and yell.
- The scorecard hides XP when you gained none in the last 15 minutes of play. The gold stays where it is, and your next XP brings the number back.
- At the maximum level, or with XP gain turned off, XP is now gone from the last two places that still showed it: the zone table and the card after a level-up.
- The charts of the strip are a fifth narrower than in 0.5.1.
- On Forever and Retail, the rows of the fight log no longer light up under the mouse, because a click on them does nothing there. The numbers and the share icons still appear.
- The command /sparkline debug is gone. The addon now keeps only a short record of its own errors and starts, without the names of characters or realms, and cuts an older, longer one down to that.

### Fixed

- Party meter: Report no longer sends a list of zeros when nobody in the group has done any damage yet.
- Party meter on Forever and Retail: a boss fight could include the pause before the pull. Its length and the length of Total came out too long, and everyone's DPS and HPS too low.
- On Forever and Retail, healing and damage that the game counted after your last fight could still be lost when you logged out. It now belongs to the session you just ended.
- On Forever and Retail, the addon could read zero for you around a loading screen, although the game's meter had your numbers. It now finds them.
- When you logged in during a flight, the rest of the flight counted for the zone below you. Now the whole flight belongs to the zone you left.

## 0.5.1 (2026-12-27)

The party meter with bars, now in raids and battlegrounds too, and a much wider strip.

### Added

- The party meter now also works in raid groups of up to 40 players and in battlegrounds. The window shows the first ten players and, when you are not one of them, your own bar with your place below them; the mouse wheel scrolls to the others. Total is your visit to the raid or the battleground, and a party that turns into a raid keeps its numbers.
- Report in a raid sends the first five players to the raid chat, or to the instance chat in a battleground. Shift-click it for the complete report: healing lists only the healers, damage everyone else. Long reports go out one line a second, so a full raid takes about 40 seconds, and a new fight ends the report.

### Changed

- The party meter shows bars instead of a table of numbers: one for each member in the colour of their class, the highest at the top, with the total and the value per second. The button at the top switches between Damage and Healing, which also shows dispels. Click the line under the title to go from Total to each of the last three fights. Report sends what the window shows.
- The cross of the party meter now hides the window only until your next group. To switch it off for good, untick Show party meter in the right-click menu or in the settings.
- The Reset button of the party meter is now Reset party meter in the Data section of the settings. It starts Total again after its own confirmation and leaves the last three fights.
- The charts of the strip are about three times as wide and look like the ones in the graph window: columns with the 15- and 60-minute averages as lines, and the zones as coloured bands behind them. XP is stacked by kind, HPS sits on top of DPS, and gold has two lines. When the charts do not fit on your screen, they all get narrower, so you always see the whole strip.
- The list of supporters has a page of its own in the game's settings: Supporters, right under Sparkline Stats in Options > AddOns. Addon supporters in the right-click menu still opens the window.
- The right-click menu and the menu of the third share icon are now the addon's own, with the same entries as before. Ticking a box leaves the menu open. The addon no longer uses the menus the game shares with all addons, because that may be what caused errors in the right-click menus of other players in dungeons.
- The party meter and the scorecard start in a slightly different place, further from the right edge of the screen. If you have moved them, they stay where you put them.

### Fixed

- On Forever and Retail, the damage of your first fight could come out too low after you had played another character, or after the game had reset its own damage meter, when your group was already fighting.
- Party meter: a group member the game could not name yet was listed as Unknown. Now they get their bar as soon as the game knows their name.
- On the Classic clients, clicking a long fight in the fight log now opens the graph window even when the strip shows its DPS and HPS chart.

## 0.5.0 (2026-12-27)

A party meter, a new look of the strip, a scorecard and the list of supporters.

### Added

- Party meter: in a party of up to five players, a small window shows what every member did: damage, DPS, healing, HPS and dispels, in total and in the last three fights, highest DPS first. Total is the dungeon you are in, or outside a dungeon the time since you joined the group; its Reset button starts it again. The window opens by itself in a party and hides when you are alone or in a raid. Switch it off with its cross, in the right-click menu or in the settings.
- On Classic Era, Burning Crusade Classic Anniversary and Mists of Pandaria Classic the party meter counts during the fight. On Forever and Retail the game hides these numbers from addons until the fight is over, so it says Fight in progress and shows the numbers afterwards.
- Party report: Total and each of the fights have two buttons, Damage and Healing, which send that part to the party chat, a heading and one line for each member. A report counts as one share for the 15 seconds between shares.
- Scorecard: two large numbers in the bottom right corner of the screen, your XP per minute over the last 15 minutes and your gold per hour over the last hour of play. At the maximum level it shows only the gold. It is on after the update; drag it where you want it, or hide it in the right-click menu or in the settings.
- List of supporters in the addon: Addon supporters in the right-click menu now opens a window with the names, and the settings panel has a Supporters section for it. The names come with each version, and nothing is downloaded. In this version the list is still empty.

### Changed

- The strip has a new look: up to three small charts side by side, XP, Gold and DPS with HPS. A cross in the corner of each chart switches it off; the others keep their size and the strip gets narrower. New installations start with all three charts. After an update the strip stays as you had it, and it switches on only when the addon can tell that you have never changed its settings.
- XP by kind: the addon now goes by the game's own message about each XP gain, when it can read it. A message that names an enemy makes the XP Kills, even when your group finishes the enemy long after your own fight. XP for discovering a place counts as Other, even right after a fight.
- On a flight path the zone no longer changes on the way. The whole flight belongs to the zone you left, and the new zone begins when you land.
- A fight shorter than 5 seconds shows only its damage and healing in the fight log and in the line you share, without DPS and HPS. Your DPS and HPS over time still count it.
- An HPS below 1 is now a dash in the fight log, in the hover texts of the graphs and the strip, and above the strip's DPS and HPS chart.

## 0.4.2 (2026-12-27)

Gold per hour, sharing every 15 seconds and a reset for the fight log.

### Added

- Gold per hour for every zone: the zone table has a new Gold/h column, worked out over all the time you have spent in the zone. The graph window is a little wider for it.
- Reset fight log in the Data section of the settings: it empties the list of your fights after its own confirmation, and on the Classic clients also deletes the kept curves of long fights. Your other numbers stay.

### Changed

- Gold is measured per hour instead of per minute, over your last 15 minutes, 1 hour, 4 hours and 8 hours of play. In the readout it is the last row, Gold/h, with a header line of its own; the now and 24h values of gold are gone. The gold the addon has already recorded counts in the new windows.
- The gold graph and the strip's Gold chart now draw gold per hour as two lines, the 15-minute and the 1-hour average, without columns or a line for single minutes.
- The session summary, the Gold line you share and the hover text of the minimap button show gold per hour too. The summary and the shared line write it by size: from 10 gold only gold (12g), from 1 gold gold and silver (2g 4s), below that also copper (45s 17c). Total amounts are still written in full.
- You can share once every 15 seconds (it was once a minute), still counted together for every icon, menu and channel.

### Fixed

- On Forever and Retail, a fight during which the game resets its own damage meter was left out. It now counts from the reset on: the damage, the healing and the time after it.
- On Forever and Retail, DPS and HPS are more exact around /reload, logging out and in, changing characters, loading screens and dungeon doors. A fight that ends as you go through a dungeon's door belongs to the place you came from, and when the game's meter reads wrong for a moment, the addon would rather count too little than too much.
- On Forever and Retail, the live DPS and HPS could show the numbers of your previous fight. While the game keeps counting in that fight's record, they now show a dash.
- A fight without any damage or healing could be late in the fight log, or missing, when the game's meter read zero just then. It is now there with its length.
- Dungeon in the Share menu: when you leave a dungeon for a moment and come back, the time outside no longer counts, so it does not lower the dungeon's XP per minute.

## 0.4.1 (2026-12-26)

Fixes for sharing, healing, XP by kind, deaths and dungeons.

### Changed

- Share icons and the entries of the share menus no longer show a box with the line's text when you hover them: it covered the open menu. Clicking a grey icon still tells you in your chat window why you cannot share yet.
- The readout hides its HPS row when every value in it is below 1, and the lines you share and the session summary leave out an HPS below 1. The fight log and the graphs still show it.

### Fixed

- Every entry in the menu of the third share icon now works, including the chat channels. In 0.4.0 the menu often closed before your click, and mostly only the first entry went through.
- On Forever and Retail, damage and healing the game counted after your last fight was lost when you typed /reload or logged out. It now goes to your next fight, or to the session you just ended.
- XP for discovering a place right after a fight could count as Kills. While you have rested XP, it now counts as Other.
- A death could count twice when the game briefly reported your ghost as alive.
- Dungeon in the Share menu: a dungeon now ends when you stay logged out for more than 15 minutes (it used to go on even a day later), and a visit without a fight or XP no longer replaces your last dungeon.

## 0.4.0 (2026-12-23)

Share icons, a gold graph, the fight log and XP by kind.

### Added

- Share icons: the readout, the graphs, the strip, the zone table, the session summary and the fight log have three small icons. G sends to your guild and P to your party at once; the third opens a menu with Say, Yell and the chat channels you are in. Hover an icon to see where the line goes and its exact text. Turn them off with Show share icons in the settings.
- Gold per minute graph in the graph window, under the DPS graph: the change of your money in each minute, with a zero line when a minute went below zero, and lines for the 15- and 60-minute averages.
- Fight log: your last 50 fights with how long ago, zone, length, DPS, HPS and damage; fights longer than a minute are marked. Open it with Fight log in the right-click menu or /sparkline fights.
- Fight view on Classic Era, Burning Crusade Classic Anniversary and Mists of Pandaria Classic: when a fight lasts more than a minute, the DPS graph and the strip's DPS and HPS chart show that fight second by second, with a 20-second rolling average, and switch back a minute after it ends. Click a long fight in the fight log to see it again. Forever and Retail do not give addons the numbers for this, so there the fight log lists the numbers only.
- XP by kind: the columns of the XP graph are stacked into kills, rested bonus, quests and other, hovering a minute lists them, and the session summary has an XP by kind line. Your total XP and XP per minute stay the same.
- Addon supporters and Support this addon in the right-click menu and in the Web section of the settings panel. Like the other links, they show the address of a page on the website, ready to copy.

### Changed

- You can share at most once a minute in total (it was once every ten seconds), whichever icon, menu or channel you use. The Share menu can also send to the chat channels you are in.
- A line shared from a dungeon includes your HPS when you healed there.
- The list of names is gone from the settings panel: the list of supporters is now on the website only.

### Fixed

- Entering a dungeon could count the damage of earlier fights a second time, when the game's damage meter briefly read zero and then its old total again.
- A death could count twice when your dead character left the group and the game moved it, alive, to a graveyard outside the dungeon.

## 0.3.1 (2026-12-22)

Licence files and the list of supporters.

### Changed

- The download now carries the licence files: the addon's code is under the MIT License, and the name Sparkline Stats and the logo are not covered by it.
- The list of names in the settings panel shows the names from the list on the website, names only, once there are any.

## 0.3.0 (2026-12-22)

A 24-hour column, the strip chart and a minimap button.

### Added

- 24h column in the corner readout: DPS, HPS, XP per minute and gold per minute over your last 24 hours of play, worked out the same way as the 15- and 60-minute values. After updating, it starts with the minutes the addon already kept and fills up as you play.
- Strip chart: a low, wide floating strip with up to three charts, XP, Gold and DPS with HPS, for your last 4 hours of play. A thin line shows each minute and a thick curve the 15-minute rolling average, coloured by the zone you were in. Switch each chart on in the right-click menu (Strip) or in the settings; /sparkline strip shows or hides the XP chart.
- Minimap button: left-click opens or closes the graphs, right-click opens the menu, and you can drag it around the edge of the minimap. Hovering it shows your current numbers. Hide it in the settings or with /sparkline minimap.

### Changed

- The addon now keeps 255 minutes of minute data (4 hours and 15 minutes) instead of 120, and hourly totals for your last 24 hours of play.
- Reset timeline also clears the strip and the 24-hour averages.
- The right-click menu opens from the strip and the minimap button too, and has a Strip submenu.
- The corner readout is wider for its fourth column, so the graph window's default place is now a little further to the left.

## 0.2.0 (2026-12-22)

Session summary, healing per second and gold per minute.

### Added

- Session summary: a window with your play time, levels gained, XP, damage, healing, fights, quests turned in, gold, deaths and the zone you spent most time in. It opens when you log out or quit, and any time with /sparkline session or from the menu. You can turn the logout window off in the settings.
- Healing per second (HPS): an HPS row in the corner readout while your character has healed in the last hour, healing stacked on top of damage in the DPS graph, and HPS lines for the 15- and 60-minute averages.
- Gold per minute and total gold: a Gold/min row in the corner readout (now, 15m, 60m), a Gold column in the zone table, and the gold you gained or spent in the session summary.

### Fixed

- Right after logging in, the game sometimes reports the continent instead of the zone. The addon now waits for the real zone and never records a continent as a zone; old continent entries are removed.

## 0.1.0 (2026-12-21)

First version.

### Added

- Corner readout: your DPS and XP per minute, now, over the last 15 minutes and over the last 60 minutes.
- Graph window: XP per minute and DPS for the last hour of play, minute by minute, with lines for the 15- and 60-minute averages and a background coloured by the zone you were in.
- Zone statistics for each character: time, XP, XP per minute and DPS per zone, kept for the character's whole history.
- Sharing to chat: one-line reports (pace, this level, session, zone, dungeon) to guild, party, say or yell, and an optional card after a level-up from level 10 when you are in a guild.
- Settings panel in Options > AddOns > Sparkline Stats, a right-click menu and the /sparkline command.
- Built for Forever, Retail, Classic Era, Burning Crusade Classic Anniversary and Mists of Pandaria Classic.
