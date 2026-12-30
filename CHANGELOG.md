# Changelog

## 0.1.47
- Bag clean-up: with SexyQuestHelper installed, items that a quest in your log still needs are no longer offered for destroying; the dialog says how many are hidden.

## 0.1.35
- Bag clean-up: if your bags were full while looting, destroying an item in the dialog now picks up the remaining loot automatically.
- Bag clean-up: grey items are always at the top of the list, followed by the others from cheapest to most expensive.
- "Bags almost full" notice: the "Clean up" button sits further right (same margin as the bag icon on the left; the space for the hidden close cross is gone).
- "Recently looted": `/sl mine clear` (or `/sl clear`) empties the list and restarts the session timer, and Shift + right click on the title band does the same (the tooltip tells). Until now only the button in the settings did.

- Gold ledger: new period "Session" (before "Today"), like in the quest ledger of SexyQuestHelper. It counts from the login (a /reload does not reset it) and shows income, expenses, net, the kinds, the categories and the single bookings of the session; the button "Reset session" starts it anew.
- Console commands: `/sl hide`, `/sl show`, `/sl toggle` and `/sl list` hide, show or list the windows of SexyLoot. Add a window name (or part of it) to address a single window, e.g. `/sl hide feed`. The same works for all Sexy addons (needs the new SexyEditMode), also together via `/sem hide|show|toggle|list [addon] [window]`.
- Roll window: the class icon stands before each player's name (player list, result strip and tooltip, also in the preview). Option "Class icons before the names" (on).
- Roll window: after you have chosen, while the roll is still running, the card shrinks to a result strip (proposal C): item, your choice as a label (with your roll) at the top right, the timer bar, and below it all rolls in one wrapping line (best first, the highest roll in gold, passes grayed). With two rolls at once the window stays low. A click on the head shows the whole card with the player table again (and back); hovering the rolls shows the full list. Option "After rolling: result strip instead of the full card" (on). Cards where you still have to choose stay as they were.
- Docking in Edit Mode: dropping a window right next to another one (also a window of another Sexy addon) docks it there, with the side and alignment taken from where it was dropped (needs the new SexyEditMode). Shift while dragging: no docking.
- Docking: besides the own windows, the windows of the other Sexy addons (SexyQuestHelper, SexyInterrupter, SexyHarvester ...) can be chosen as the docking target in "Dock to", as far as they are loaded. A stored target of another addon stays and applies as soon as that addon is loaded. Docking to each other in a ring is excluded across addons too.
- Loot window: the hotkey is shown on the "Take all" button in the preview too, and the key from the game's key bindings (Options > Key Bindings > AddOns > SexyLoot) is shown on the button when no own hotkey is set.
- The loot window preview uses the card colour of the theme (no more brown cards).
- Loot window settings: everything about the "Take all" button (show, full width, width, height, font size, hotkey) is grouped under its own heading "Take all" button. The chosen answer in the roll window keeps its golden border; only its background is the primary colour. The previews follow the theme colours too (cards).
- Loot window: the font size of the "Take all" button can be set ("Button font size", 0 = automatic); with an automatic button width it grows with the text.
- Group roll window: the chosen answer (Need / Greed / Pass) has the primary colour of the theme as its background (Stars: blue, with the text colour of the theme's primary button) and a border in the same colour. The preview shows an example.
- Themes: the window background and the title band follow the theme when you have not set your own colour (Stars: dark blue instead of brown); the roll buttons and the grey info line in the roll window use theme colours too. A background colour you set yourself stays.
- Loot window: the "Take all" button can be made bigger: new settings "Button height" (18–48), "Button width" (0 = automatic, up to 300) and "Button across the full width" (stretches it across the whole footer). The footer grows with the height.
- Loot window: the "Take all" hotkey is now a real key binding (like the quest hotkeys in SexyQuestHelper) instead of a keyboard listener. The client handles the key itself, so it is no longer also passed to the game (the space bar no longer jumps in combat). The binding is active while the loot window is open; if it opens in combat, the key works after the fight. The key is also in the game's key bindings (Options > Key Bindings > AddOns > SexyLoot, new `Bindings.xml`, not listed in the .toc): needs a full restart of the game.
- First-time setup: taking a window's tick out turns the window off completely (before: only hidden); a hidden window from an earlier setup still counts as off
- Every window can be turned off now (the On/Off switch at the top right next to the title in the settings window; roll, loot, winner, free rolls, group feed, recently looted, loot popup, money and the disenchant button). Off: nothing is shown or recorded, and Blizzard's own window is left alone: the roll window and loot window only replace Blizzard's frames when they are on (the change applies after /reload). The bags warning keeps its own switch
- Recently looted: the item icons have the thin icon border of the theme as well
- Fix: the icon border of the roll window (group loot) is visible again; it lay in the same layer as the card background and was covered by it
- The title of the loot window is a fixed "Loot" (before: the name of your target, mostly cut off and easy to take for an item name)
- Fix: the item name in the loot window has the quality color again (green, blue, purple ...); with the golden icon border it had become a dark brown for every item
- Item icons in the loot window, the loot popup and the roll window have the thin golden icon border of the theme (with the shared style its icon border) instead of the quality color; the quality shows in the name color. In the loot window and the loot popup the icon is a bit smaller and vertically centered. The preview of the loot window is titled "Loot window" instead of "Test loot".
- The loot window, roll window, winner display and free rolls lie on the frame strata DIALOG, so they are no longer hidden behind the group frames of other addons (Daylight UI). The always-on displays and the loot popup and bag warning lie on MEDIUM like Daylight UI, with frame level 100 above its unit and action bars.
- First-time setup: the small switches (grey items, money, fast looting, winner sound, animations) refresh their window at once, like the regular settings.
- First-time setup (SexyEditMode, `/sem setup SexyLoot`; opens once after the update): switch the roll window, winner display, loot window, group feed, "Recently looted", loot popup, money, bag warning and disenchant button on or off (off hides the window, its position and settings stay); every window sits on its own tile with its preview inside; "Free rolls" has a tile; small tiles switch "pick up grey items", "fast looting", "pick up money automatically", "winner sound" and the animations of the roll window; the price source (auction or vendor price) and the bag warning threshold (8 / 4 / 2 free slots) are chosen on tiles with a picture. Needs the new SexyEditMode.
- The badge in the title band (e.g. the session timer of "Recently looted") uses the shared badge look of SexyEditMode (`lib.Style:Badge`): the pill look of the label "N differences" of SexyQuestHelper (amber text on a dark amber fill, thin black outline).
- Badges and pills (also the badge in the title band) have a light black 1 px outline.
- Window titles in the title bands have a black outline.
- The disenchant button is 40 px by default, the same size as the quest ledger button (was 44; a size you set yourself stays).
- The disenchant window and its small strip have a close cross again (in the theme's style, like the bag clean-up dialog).
- The red close crosses are gone from all windows (loot window, disenchanting and the bag banner; the ledger and the bag clean-up dialog keep their cross); the dialogs still close with Esc.
- Ledger windows: a click brings the window to the front with all its content, so two overlapping ledgers (quest ledger over money ledger) no longer mix their parts.
- Default opacity of all windows is now 100 % (before 96 %); the opacity sliders stay. Saved values are kept; the settings dialog, the ledgers and the title bands are opaque by default too. The window fill is now a solid texture: the tooltip texture used before was translucent even at 100 %.
- Ledger: the footer line with the number of entries (also in "Kategorien") now sits at the bottom of the window instead of right below the list.
- Ledger, view "Buchungen": the entries are tinted alternately (zebra), like the quest list of the SexyQuestHelper ledger.
- Quest items in rolls: with SexyQuestHelper (from 1.0.38) the roll card says who in the group still needs the item for a quest, in gold under the item name ("Quest: Anna needs 2", "Quest: you need 1", several as "Quest: Anna 2, you 1"), in front of "Binds when picked up", and again in the item tooltip. It counts you through your whole quest log and members with SexyQuestHelper through the goals they send (same client language). New setting "Who needs the item for a quest (SexyQuestHelper)" in the roll window, on; also in the preview. The line under the item name now ends in front of the remaining time.

## 0.1.30

- Settings ordered like in all Sexy addons: the look of every window is sorted into Content, Size and spacing, Font, Colors and background (by the key of each setting, so new settings fall in place by themselves), behavior follows in its own group. The price source (auction or vendor price) is set once on the new page "SexyLoot: General" instead of separately at four windows. "Hide button" of the disenchant button is gone: it did the same as the built-in "Hide"; a saved choice moves there.
- Fix: with two group members sharing a first name (Forever: the group list only knows "Arak", the chat says "Arak Ragerunner" and "Arak Stonefist"), the pick of the other one counted as yours and locked your roll buttons, and their win played your "I won" sound. SexyLoot now works with full names: `ns.UnitFullName(unit)` reads first and last name from the GUID info (`GetPlayerInfoByGUID`, like SexyEditMode's profiles), so your own name, the group list and the roll list use "Arak Ragerunner" and match the chat exactly. `ns.IsMe` compares the full name; a bare first name only counts while nobody in the group shares it. The self forms in chat ("You have selected Need", "You won") and `isSelf` in the game's roll data still come first.
- Shared style: the font sizes of the windows are no longer taken from it; every window keeps its own font size settings (visible with the shared style too). The style still sets the fonts and the size of the titles.
- Bars (roll timer, free rolls, disenchant cast bar) use the bar texture of the shared style of SexyEditMode while SexyLoot uses it. The disenchant cast bar now has the same Sexy fill as the other bars (before: Blizzard's status bar texture).
- Window titles use the game font Morpheus (before: Marcellus), like all Sexy windows.
- Bag clean-up: the dialog that opens by itself next to the loot window when your bags are full while looting now closes again with the loot window (`LOOT_CLOSED`). Opened yourself (`/sl bags`, the banner) it stays open.
- Sounds come from SexyEditMode (`SEM:SoundOptions`, `SEM:PlaySound`): the same list in all Sexy addons (game sounds and every LibSharedMedia sound, also the two sounds of SexyInterrupter). Saved sounds stay valid; new choices are stored as `"kit:NAME"` or `"lsm:NAME"`. The own sound list and its texts are gone.
- Shared style (SexyEditMode): new tick "Use the shared style (SexyEditMode)" at the top of each window's look settings (it applies to all SexyLoot windows). While it is on, font, font sizes (each window's default plus the style's difference; "Auto" stays automatic), window border, border and background color and opacity come from the page "Shared style" in SexyEditMode, also in the previews; the own settings for opacity, colors and font sizes are hidden (they stay saved). Icon frames keep their quality color. `ns.cfg[key]` is now an empty proxy (reads: shared style, saved value, default; writes: saved value). Texts whose font is only set when a window is created switch completely after /reload.
- Ledger, new view "Categories": one row per category (vendor sales and purchases count together) with entries, average per entry, a small per-day chart (income up, expenses down; 7 or 30 days like the other charts), share of turnover and net, income and expenses. The tooltip adds largest income and expense, days with entries and average per day; a click shows the category's entries. The ledger now also stores per day and kind the income, expenses, count and largest entry; days booked before fall back to the stored entries.
- Ledger, entries: fixed column headers (time, kind, description, character, amount), a scroll bar on the right (drag, click or mouse wheel), the day line of the topmost entry stays at the top while scrolling, and the list ends above the footer (the footer covered the last row). "Group share" is only written when the chat line says so ("Your share of the loot is ..."); before, money looted alone with fast loot or auto loot (loot window already closed) was marked as group share.
- Ledger window (`/sl ledger` or a click on the money frame, 680 × 660): period (today, yesterday, 7 days, 30 days), character (all or one), income / expenses / net, and three views: "Trend" (gold at the end of each day as a line, below it the kinds of the period), "Days" (income up, expenses down per day, net as a line; click a day to see its kinds) and "Entries" (grouped by day with the day's sum as a badge; kind labels in one color per kind, amounts as green/red badges, also under "By kind"; columns time, kind, what it was, character and amount; search and income/expense filter, mouse wheel scrolls). The ledger now also keeps the last 500 entries per character (sold and bought items, auction sales from the mail, sender or recipient of mail money, quest, trainer, flight destination) and the gold at the end of each day.
- Money frame: new ledger. Every change of your gold is sorted by what it was for: loot (also your share when someone else in the group loots), quests, vendor sales and purchases, repairs, auction house (also auction sales taken from the mail), mail, trade, flights, trainers, other. It is sorted by the window that is open (and shortly after it closes), the repair button and the money line in the chat. The tooltip shows today's amounts per kind for all characters and the income and expenses of the last 7 days. Kept per character as daily sums for 30 days (`SexyLootDB.ledger`); "reset characters" clears it too. New setting "Income and expenses in the tooltip (ledger)", on by default. Idea from NaowhForever.
- Fast loot: only tries once per loot window now. With full bags every pick-up fails and the server may send the loot again; without this guard that could repeat as fast as the network allows. If the same loot comes again within 10 seconds the normal loot window is shown instead.
- "Recently looted": the session tooltip (time, items, value per hour) became huge with many empty lines because it is refreshed every second. It is its own tooltip now (not the shared game tooltip), the lines are cleared each time, the font is smaller and the size is recalculated.
- Fix: the profit per day in the money tooltip could be wrong by the whole gold of a character (for example "yesterday: -40 gold"). Right after the login the game sometimes reports 0 gold, and that value was taken as the starting value of the day. The last saved amount counts until the game reports money or ten seconds have passed. The wrong starting value of today is discarded once (the numbers start again from now).
- Group roll window: the remaining roll time is shown as seconds ("%ds left") next to the bar while the roll is still open, not only after it ended ("Closes in %ds"). Follows the existing setting for the timer text.
- Fix: switches that an older version had migrated as the number 0 (instead of "off") counted as on. That was why "Recently looted" did not stack equal items ("Do not stack equal items" looked on). Such values are converted to on/off at load now, and the migration no longer produces them.
- "Recently looted": the session survives /reload. The list, the looted items (tooltip with value per hour) and the session time come back after a reload; a new login or a character switch starts a new session. The time of the reload counts as part of the session. The timer also continues when nothing has been looted yet (before, an empty session was dropped).
- Money frame: the tooltip with your characters uses a smaller font (its own tooltip, other tooltips are not affected).
- Money frame: the tooltip shows the profit today and yesterday for the whole account (green plus, red minus; money moved between characters cancels out). The starting value of each day is the total of all characters the first time it is calculated that day, so the numbers start with the day you install this version. The last 8 days are kept. The English tooltip showed "Master" instead of "Total"; fixed.

## 0.1.29

- Loot window: new option "Fast loot". With auto loot active, everything is picked up at once and the window stays closed. If something does not fit (full bags), the window shows the rest.
- Button labels use a font object, so they no longer stay invisible after a fresh login.
- Bag clean-up: quest-class items that have a vendor price (like the Shredder Operating Manual pages, which keep dropping after the quest) are listed now. Real quest items cannot be sold and stay out.

## 0.1.25

- Loot window: the footer (with "Take all") is brown like the other windows, and there is some space between the title band, the list and the footer.
- Roll buttons: the rim matches the other windows and the icons sit exactly in the middle; the preview in the settings window looks the same.
- "Announce winner": the button shows the channel only when it is not set to automatic.

- Buttons (Take all, Announce winner, disenchant and clean-up buttons) look like those in the SexyEditMode settings window: title band color, gold text, rounded gold border. "Announce winner" no longer shows "(Automatic)" when the channel is automatic.

- Recently looted, loot popup and winner display: the anchor (the rectangle you place and dock to) is now as big as what is shown instead of the largest possible size, so there is no gap when you dock another window to it. The window grows with its content; growing down keeps the top edge in place, growing up keeps the bottom edge (the saved position follows the height).

- Disenchant window "Next up": a cast bar shows the cast time of Disenchant (name and seconds left); idle it is an empty dark bar. The window is a bit taller for it.

- Loot popup: the rows no longer re-sort. New items attach at the bottom (oldest on top), a repeated item keeps its place and only its count grows; if more items arrive than rows fit, the oldest ones at the top drop out first.

- Loot popup: looted gold is its own area at the very top (one line, three with "Show money separately"), above the items, with a small gap in between; new items no longer push it down. The preview shows it the same way.

- Disenchant window "Next up": when nothing is left to disenchant the window closes by itself (skipped items still count as left, then the window stays).

- Disenchant window: the hotkey disenchants right away, also while the list is open (before, the first press only opened the window "Next up"). The window then opens.

- Disenchant window "Next up": hovering the icon, name or labels of the next item shows the item tooltip.

- Disenchant window: the list is grouped by quality (a row with a label per quality and the sum of its value). "Disenchant all" now opens the window "Next up": the next item big with its value, a button that disenchants it (every click one spell, the hotkey does the same), "Skip" (the item stays in the bag and is not offered again in this round; when only skipped items are left, the same button offers them again), a progress bar, the remaining value and "Back to list".

- Settings window: the other windows have their own preview windows with their own logic (free rolls, loot window, group feed, my loot, loot popup, winner display, money, bags hint, disenchant button; new file SamplesMore.lua, Live.lua is gone: needs a full client restart). They are built with the same blocks as the real windows, follow the settings, and every part is clickable. The first settings group ("Look") holds only what changes the preview; behavior, tests and actions sit in a second group ("Behavior").
- New look settings: window opacity, background color and border color for the roll window, winner display, free rolls, loot window, group feed, my loot, money, bags hint and disenchant button (the cards of the loot window follow the opacity). Winner display: glow around the card, labels. Free rolls: rank label, time bar, announce button. Loot window: labels, "Take all" button. Group feed: line spacing. My loot: row height, icons. Loot popup: width, row height, quality stripe. Money: sell value, width, font size, labels. Disenchant button: size. Many more: winner display (icon size, item and name font size, width, gap between the cards, width of the slim cards), free rolls (width, line spacing, check, alternate shading), loot window (width, name size, row spacing, "Take all" button), group feed (outlined text, timestamp color), my loot (width, font size, count), loot popup (icon size, name size, row spacing, count), bags hint (width, icon size, icon, clean-up button). In the roll window "Grow new windows upward" and the maximum list height now sit in the behavior group. The clickable parts of the previews are measured at the real parts (icon, name, labels, buttons, gaps) instead of estimated. Each setting has its own spot in the preview.
- Roll window: many more look settings (card opacity, item name size, armor label, "Binds when picked up", time bar, time left, button labels, check on the best roll, alternate shading, line spacing); the preview follows and each part is clickable.
- Roll window settings: the "Start test roll" button is gone (`/sexyloot test` still works). Turning on "Animations" plays a roll in the preview: the card flies in, the players pick one after another (icon fades in, rolls count up) and the winner lights up (no yellow light streak any more, also not in the real roll window; the rolls count up in the real window as well).
- Settings window: the roll window page shows a live sample in a panel on the right side of the window (window, header, item, time bar, buttons, player list, spacing). Hover a part to outline it, click it to jump to its settings; the sample follows every change. New file Samples.lua: needs a full client restart.
- New checkbox "Hide header" for the roll window, free rolls, loot window, group feed and my loot: the title band disappears and the content moves up.
- Roll window: picks, rolls and the winner now also come from the loot history of the client (like DaylightUI), faster and more reliable than the chat lines. Your own pick shows as soon as the game closes its roll window. The buttons stay clickable while the client has not yet told what you may roll (before, a roll could sometimes not be rolled), and the permissions are read again after 0.4 s and 1.5 s. "All rolls cancelled" closes the open rows.
- Roll buttons: a nicer hover (the surface lightens slightly, thin gold border, brighter text) instead of the square glow.
- Bars (roll timer, free-roll timer) have a glassy gloss like the XP bar, the roll timer has rounded ends (needs the SexyEditMode addon).
- Roll window: the players' picks show as an icon (die, coin, pass) in front of the name instead of a text badge. The expand/collapse icon is gone: a click on the header of an item expands or collapses its list.
- SexyEditMode is now a required dependency (CurseForge installs it automatically).
- Docking: new selection "Alignment" next to the side. Windows docked below or above can line up with the left edge, the center or the right edge of the target; windows docked left or right with the top edge, the center or the bottom edge.
- Loot toast: animations (switched with "Animations" in the roll window settings): new items fly in from the right with a light streak in the quality color, epic and quest items pulse once, repeated items count up, money counts up, rows slide into their new place and glide out to the right when they expire.
- Roll window: animations (can be turned off with "Animations" in the roll window settings): cards slide and fade in and out, grow and shrink smoothly, shift to their new place, player rows glide when the order changes, new picks fade in, rolls count up, the winner gets a light streak (twice if it is you), and the timer bar pulses when time is running out.
- Roll window: the roll buttons always look normal (no dimming); the one you clicked gets a gold border.
- Roll window: the armor class (Cloth, Leather, Mail, Plate) is shown as a badge below the item name; "Binds when picked up" sits next to it.
- Roll window: the Need / Greed / Pass buttons now sit side by side below the progress bar (icon and text) instead of at the top right; the item name uses the full width.
- The disenchant options (rows, quality, protect sets, key for "Disenchant all", reset hidden items) moved from the bag hint to the "Disenchant button" window, where they belong.
- Disenchant: "Disenchant all" has a key, default CTRL + D (change or remove it in the settings window, Disenchant section). While the window is open, every press disenchants the next item of the list (WoW allows one spell per press, an automatic repeat is not possible). The key is shown on the button.
- Minimap button, right click: Edit Mode only for the windows of SexyLoot (the others stay as they are). Needs the SexyEditMode addon.
- Edit Mode: Windows that belong together have tabs at the top of their dialog (rolls: roll window, winner, free rolls, group feed; loot: loot window, my loot, loot toast, money; tools: bag hint, disenchant button). Needs the SexyEditMode addon.
- Edit Mode: The dialogs of the windows now look like the settings window and show only visual options (look, size, position, docking, visibility). Behavior (display times, automatic looting, hotkey, prices, sounds, announce channel, clean-up and disenchant options) is in the settings window (/sem). Without SexyEditMode everything stays in the dialogs.
- Minimap button: left click opens the settings window (SexyEditMode) at the first area of SexyLoot, right click toggles Edit Mode.
- Winner: a sound can be played when you are the winner yourself ("Sound when I win"): game sounds plus the sounds of LibSharedMedia (now embedded). Picking a sound or channel plays it. The volume follows the chosen sound channel, WoW cannot set the volume of a single sound.
- "Gruppenloot-Markierung ab Qualität" ist jetzt eine Auswahl (Grün, Blau, Episch) statt eines Reglers mit Zahlen.
- Ansage-Kanal (Freie Würfe) ist jetzt ein Auswahlfeld mit Beschriftung statt eines Wechsel-Knopfs mit Chatmeldung.
- Hotkey für „Alles nehmen“: Beschriftung und ein Knopf, der die gewählte Taste zeigt (Klick startet die Abfrage, „Taste drücken …“ während des Wartens), daneben ein X zum Entfernen.
- Andocken: Statt zweier Wechsel-Knöpfe mit Chatmeldung gibt es jetzt zwei Auswahlfelder mit Beschriftung: "Andocken an" (Fenster oder "Nicht angedockt") und "Seite" (unten, oben, links, rechts).
- Meldet sich beim neuen Addon SexyEditMode an: Ist es installiert, erscheinen die Fenster von SexyLoot im gemeinsamen Einstellungsfenster (/sem). Ohne das Addon ändert sich nichts.

## 0.1.23

- Blizzards "GroupLootContainer" wird jetzt ebenfalls dauerhaft ausgeblendet; er blockierte nach einem Gruppenloot in der Bildschirmmitte die Maus.
- Neuer Minimap-Knopf: Linksklick öffnet bzw. schließt den Edit Mode. Ausblenden mit `/sl minimap`.
- Gruppenwurf: Die Spalte mit dem Würfelergebnis war zu schmal, eine 100 wurde abgeschnitten. Sie ist jetzt breiter.
- Neue Preisquelle Mastercraft: Auktionspreise aus den gespeicherten Scans von Mastercraft (nach Auctionator, vor TSM). Prüfen mit `/sl price [Item]`.

## 0.1.21

- Loot-Einblendung: Der Geldbetrag steht immer an derselben Stelle (rechts in der Wertspalte wie bei Items); links steht "Geld".
- Beutefenster: Es baut sich von oben nach unten auf. Die Oberkante bleibt an der im Edit Mode gewählten Stelle stehen, statt dass das Fenster mit jeder Zeile nach oben wuchs.
- Positionen: Beim Umstieg auf den neuen Edit-Mode-Dialog wurden die alten Positionen mancher Spieler nicht übernommen und die Fenster standen wieder an der Startposition. Die Übernahme prüft jetzt später erneut und bleibt robust, wenn der Name des Layouts beim Laden noch unbekannt ist; die alten Daten werden nicht mehr gelöscht. Bereits zurückgesetzte Fenster müssen einmal neu platziert werden
- Klicks auf Gegner und Leichen unter SexyLoot-Fenstern: Ein mit "Ausblenden" oder "Im Kampf ausblenden" versteckter Container ist jetzt ganz weg (vorher nur durchsichtig und weiter klickbar), und eine ausblendende Zeile der Loot-Einblendung fängt keine Klicks mehr ab.

## 0.1.20

- Loot-Einblendung, Entzauber-Fenster und Aufräum-Dialog zeigen bei einem Auktionspreis darunter klein auch den normalen Händlerpreis.
- Neu: Entzauber-Fenster (/sl de oder Knopf im Edit Mode). Es listet entzauberbare Waffen und Rüstung in den Taschen (Qualität einstellbar, Ausrüstungssets geschützt); ein Klick auf "Entzaubern" wirkt den Zauber direkt auf das Item. Jede Zeile zeigt den Wert (Auktionspreis eines Preis-Addons in Blau, sonst Händlerpreis). Nur außerhalb des Kampfes bedienbar. Der Knopf "Alle entzaubern" unten zielt immer auf das nächste Item der Liste: Du klickst wiederholt auf dieselbe Stelle, jeder Klick entzaubert ein Item (Blizzard erlaubt nur einen Zauber je Klick). Das Fenster hat eine feste Höhe (Zeilenzahl einstellbar) und wird bei wenigen Items nicht kleiner. Dazu ein Knopf, den du im Edit Mode platzierst und skalierst (Symbol des Zaubers, Anzahl entzauberbarer Items, optional nur sichtbar wenn welche da sind) und der das Fenster öffnet. Selbst hergestellte Items (Berufe) erscheinen jetzt ebenfalls in Loot-Einblendung und "Meine Beute". Items, die sich nicht entzaubern lassen (z. B. die Zauberstäbe des Verzauberers), kannst du per Rechtsklick auf die Zeile dauerhaft ausblenden; im Edit Mode lassen sie sich zurücksetzen. Der Knopf lässt sich ausblenden (Option im Edit Mode). Den Knopf gibt es nur, wenn du Entzaubern kennst (Verzauberkunst). Neuer Befehl /sl price [Item] zeigt, was jedes Preis-Addon für ein Item liefert; Ausrüstung fällt auf den Preis der Basis-ID zurück.
- Neu: Taschen aufräumen. Bei fast vollem Inventar erscheint ein Hinweis; "Aufräumen" oder /sl bags öffnet einen Dialog mit den günstigsten Items (Auktions- oder Händlerpreis), die sich mit Bestätigung wegwerfen lassen. Die Liste scrollt mit dem Mausrad; neue Optionen "Nur Junk anzeigen" und "Berufs-Items ignorieren". Meldet das Spiel beim Looten "Inventar ist voll", öffnet sich der Dialog direkt neben dem Beutefenster (abschaltbar).
- Gewinner-Anzeige: Gewinnt jemand anderes, erscheint statt der großen Karte ein schmaler Toast (Symbol, Gegenstand, Gewinner mit Etiketten, Rahmen in Qualitätsfarbe). Bei deinem eigenen Gewinn bleibt die große Karte mit Schein.

## 0.1.19

- Edit Mode: Oben im Dialog verweisen Knöpfe auf zusammengehörige Fenster (Rollfenster, Gewinner-Anzeige, Freie Würfe, Gruppen-Feed; Beutefenster, Loot-Einblendung, Meine Beute, Geld); ein Klick zeigt deren Einstellungen.
- Neue Option "Preisquelle" (Loot-Einblendung, Zuletzt gelootet, Geld): Verkaufswerte zeigen jetzt den Auktionspreis, wenn Auctionator, TSM, Oribos Exchange oder Auctioneer installiert ist, sonst den Händlerpreis. Umschaltbar auf nur Händlerpreis.
- Loot-Einblendung zeigt jetzt auch gelootetes Geld (Münzsymbol und Betrag; mehrere Beträge innerhalb der Anzeigedauer werden addiert, mit der Option "Geld einzeln anzeigen" bekommt jeder Betrag eine eigene Zeile).
- Neuer Edit-Mode-Dialog im Look der Sexy-Addons mit einklappbaren Abschnitten (Darstellung, Andocken, Position und Größe, Sichtbarkeit) aus der eigenen Bibliothek SexyEditMode; EditModeExpanded entfällt. Einstellungen gelten jetzt für alle Edit-Mode-Layouts gemeinsam. Position und Optionen (Schalter, Regler) aus der alten Bibliothek werden einmalig übernommen; nur die Skalierung beginnt wieder bei 100 %.
- Hintergrund- und Randfarbe lassen sich nicht mehr einstellen: Die Buttons "Hintergrundfarbe wählen", "Randfarbe wählen" und "Farben zurücksetzen" entfallen, gespeicherte Farbwahlen werden nicht mehr benutzt.
- Würfelfenster: Nach dem Wurf zeigt das Item wieder seinen Tooltip (vorher blieb er leer, weil die Roll-ID dann ungültig ist; jetzt gilt der Item-Link)
- Die Fenster haben jetzt denselben Rahmen wie SexyQuestHelper (Tooltip-Rand mit abgerundeten Ecken, gold gefärbt) statt der flachen 2-px-Linie. Hintergrund- und Randfarbe bleiben im Edit Mode einstellbar.

## 0.1.16

- Neuer Look im Stil von SexyQuestHelper für Gewinner-Anzeige, Freie Würfe, Gruppenbeute (Feed), "Zuletzt gelootet", Geld-Rahmen und Loot-Einblendung: dunkelbraune Fläche, 2-px-Goldrand und Titelband mit Badge, farbige Etiketten und ein grüner Aktionsknopf. Auch Rollfenster und Beutefenster haben den neuen Look.
- Rollfenster: ein Fenster "Gruppenwurf" mit Band und Anzahl der Gegenstände, darin je Gegenstand eine Karte. Die Wahl der Spieler steht als Etikett (Bedarf grün, Gier bernstein, Passen grau, "wartet" grau) vor dem Wurf; die Würfelknöpfe haben eine dunkle Fläche. Hintergrund- und Randfarbe gelten jetzt für das ganze Fenster.
- Beutefenster: Band mit Zielname und Anzahl, Zeilen als Karten mit Etikett "Gruppenloot" (blau) oder "Freie Beute" (grau), Fußleiste mit grünem "Alles nehmen"-Knopf.
- Gewinner-Anzeige: eckige Karte mit Band "Gewinner", Symbolrahmen und Schein in Qualitätsfarbe, Wurfart und Ergebnis als Etiketten. Mehrere Karten zeigen ihre Stapelposition im Badge.
- Freie Würfe: Platz als Etikett (Sieger bernsteinfarben), Zeitleiste unter dem Band, grüner Ansage-Knopf.
- "Zuletzt gelootet": Sitzungsdauer als Badge im Band, Gesamtwert in einer Fußleiste.
- Loot-Einblendung: Questitems tragen zusätzlich ein Etikett "Quest".
- Neue Schriften: Marcellus für Titel und Gewinnername, Inter für den übrigen Text (mitgeliefert, SIL Open Font License, Lizenzen in media/fonts). Clients in Russisch, Koreanisch und Chinesisch behalten die Spielschrift.
- Neue Standardfarben (Fläche und Randfarbe) für diese Fenster. Selbst gewählte Farben bleiben erhalten, "Farben zurücksetzen" setzt auf den neuen Standard.

## 0.1.15

- Release-Workflow repariert: Der Packager brach bei jedem Lauf mit "Found future tag" ab, darum wurde nichts gepackt oder hochgeladen. Der Push-Lauf startet den Paketbau jetzt per workflow_dispatch auf dem Tag.

## 0.1.14

- Behoben: Seit dem flachen Look fehlte die Edit-Mode-Vorschau in den meisten Fenstern, und Rollfenster und Freie Würfe lösten Lua-Fehler aus (das Feld "bar" des Panels kollidierte mit der Zeitleiste). Der Balken links heißt jetzt "accent". Ein Fehler in einer Vorschau blockiert die anderen nicht mehr.
- "Zuletzt gelootet": Tooltip über dem Gesamtwert mit Dauer, Anzahl und Wert der gelooteten Items der Sitzung, das teuerste Item sowie Wert und Items pro Stunde (Hochrechnung ab 30 Sekunden). Die Zahlen gelten für die ganze Sitzung, auch für Einträge, die nicht mehr in der Liste stehen.
- "Zuletzt gelootet": Links neben dem Gesamtwert steht die Dauer der Sitzung (seit Login oder dem letzten Leeren der Liste), abschaltbar mit "Sitzungsdauer ausblenden".
- Loot-Einblendung und "Zuletzt gelootet": Questitems tragen ein gelbes Ausrufezeichen am Symbol.
- Neu: Fenster lassen sich aneinander andocken. Im Edit Mode gibt es pro Fenster "Andocken: Ziel wechseln" (schaltet durch Aus und die anderen Fenster) und "Andocken: Seite wechseln" (unten, oben, links, rechts). Das angedockte Fenster wandert mit; wer es im Edit Mode selbst zieht, löst es ab.
- Neuer Look für alle Fenster im Stil der Loot-Einblendung: flache, dunkle, leicht durchsichtige Fläche mit schmalem Balken links (Randfarbe) statt des eckigen Tooltip-Rahmens. Eigene Farben bleiben erhalten, "Farben zurücksetzen" setzt auf den neuen Standard.
- Rollfenster und Beutefenster blenden weich ein.
- Geld-Rahmen: Tooltip mit dem Geld aller Charaktere deines Accounts (nach Geld sortiert, mit Gesamtsumme). Ein Charakter erscheint, sobald du ihn einmal gespielt hast. Neuer Button "Gespeicherte Charaktere zurücksetzen".
- Loot-Einblendung: Mit der Maus über einer Zeile bleibt sie eingeblendet und zeigt den Item-Tooltip (Shift-Klick verlinkt das Item im Chat).
- Neu: Loot-Einblendung (Symbol, Name, Anzahl, Verkaufswert) für gerade gelootete Items. Zeilen blenden nach einstellbarer Zeit aus, gleiche Items werden zusammengezählt (`/sexyloot toast` zum Testen).
- "Zuletzt gelootet": Button "Wachstumsrichtung wechseln (oben/unten)" (Standard: nach oben). Die Einstellung gilt für alle Edit-Mode-Layouts.
- Neu: Kleiner Rahmen "Geld" mit aktuellem Geld und Verkaufswert aller Items in den Taschen (Position und Farben im Edit Mode).

## 0.1.9

- Beutefenster: Geld (und Währung) wird automatisch eingesammelt, abschaltbar mit "Geld nicht automatisch einsammeln". Erkannt über GetLootSlotType, denn LootSlotHasItem meldet auch bei Geld "ja".
- Beutefenster-Hotkey: Das Loslassen anderer Tasten wird nach einem Hotkey-Druck nicht mehr verschluckt (der Charakter lief sonst weiter).
- Gewinner-Anzeige: Abgerundete Karte mit rundem, weichem Schein, abgerundetem Symbol mit Qualitätsring (eigene Texturen in media/, erzeugt mit tools/make_textures.py).
- Gewinner-Anzeige: Pulsierender Schein in Qualitätsfarbe, glühendes Symbol mit Stern, Zierlinie, Ein- und Ausblend-Animation.
- Gewinner-Anzeige: Gewinnen mehrere kurz hintereinander, stehen die Karten untereinander (neueste oben), jede mit eigenem Timer. Neuer Regler "Gleichzeitig angezeigte Gewinner" (1 bis 5, Standard 3).
- Freie Würfe: Schaltfläche "Gewinner ansagen" schreibt den Gewinner in einen einstellbaren Kanal (Automatisch, Sagen, Gruppe, Schlachtzug, Instanz, Gilde, Schreien, Chatkanal-Nummer).
- Neu: Fenster "Freie Würfe" für manuelle /roll-Würfe (z. B. bei Kisten). Ab zwei Würflern erscheint die Liste, der höchste Wurf steht oben. Nach einer einstellbaren Zeit ohne neuen Wurf wird sie geleert und ausgeblendet (`/sexyloot freeroll` zum Testen).
- Rollfenster: Nach dem Wurf zeigt die Leiste einen Countdown bis zum Verschwinden, dazu steht "Schließt in Ns" im Kopf.

## 0.1.8

- Behoben: Bedarf/Gier/Passen reagierten bei echten Würfen nicht, wenn die Zeile vorher als Edit-Mode-Vorschau gedient hatte (altes preview-Flag blieb im Pool stehen). Danach funktionierte auch die Gewinner-Anzeige für diese Zeile nicht.
- Rollfenster: Jede Zeile lässt sich per Klick auf den Kopf ein- und ausklappen (Plus/Minus-Symbol).
- Rollfenster: Bei vielen Items gleichzeitig klappen ältere Zeilen ein, sobald die einstellbare Maximalhöhe überschritten wird (Kurzzeile mit Tooltip). Die Liste ragt nicht mehr aus dem Bildschirm.
- Rollfenster: Neue Darstellung der einzelnen Würfe als Tabelle (Symbol, Name, Wurf rechts, Gewinner golden mit Haken, gedimmtes Passen; ein Ergebnisstreifen erscheint nur, wenn alle gepasst haben).
- Behoben: Das Rollfenster verschwand manchmal, obwohl andere noch würfelten (Cancel-Ereignis nach der eigenen Wahl). Es bleibt jetzt, solange der Wurf läuft.
- Rollfenster: Transmog-Würfe werden unterstützt (der Gier-Button würfelt dann auf Transmog). Gesperrte Buttons zeigen jetzt ihren Tooltip mit dem Grund.
- Behoben: Nach einem Reload fehlten die schon gefallenen Wahlen und Würfe eines laufenden Wurfs. Sie werden jetzt aus der Loot-Historie des Clients geladen, auch die eigene Wahl.
- Beutefenster: Für "Alles nehmen" lässt sich im Edit Mode ein Hotkey festlegen (und wieder entfernen). Er gilt, solange das Beutefenster offen ist. Der Hotkey läuft über einen eigenen Tastatur-Frame, der nur die Hotkey-Taste abfängt und alle anderen Tasten weiterreicht (wie bei Dialogue UI), auch im Kampf (dort geht die Taste zusätzlich ans Spiel, weil sich die Weitergabe im Kampf nicht ändern lässt). Auch Leertaste ist möglich.

## 0.1.7

- Meine Beute: Statt der Zeit steht jetzt der Verkaufswert pro Eintrag da, bei Stapeln für den ganzen Stapel. Die Option "Zeitangabe ausblenden" heißt jetzt "Wert pro Eintrag ausblenden", der Gesamtwert "Gesamtwert ausblenden".
- Behoben: Mitspieler standen beim Würfeln doppelt in der Liste (mit und ohne Realm-Namen, kurzer und langer Name wie "Arak" und "Arak Ragerunner").
- Übersetzung: Deutsch und Englisch. Nicht-deutsche Clients zeigen Englisch, Bedarf/Gier/Passen kommen aus dem Spiel.

## 0.1.5

- Neu: Gewinner-Anzeige mitten auf dem Bildschirm (Größe und Dauer im Edit Mode einstellbar, `/sexyloot winner` zum Testen).
- Rollfenster: Würfe stehen untereinander, sortiert, mit einstellbarer Schriftgröße.
- Rollfenster bleibt nach dem Wurf einstellbar lange stehen (Standard 12 Sekunden).
- Ein laufender Wurf wird nach einem Reload wiederhergestellt.
- Jedes Fenster: Hintergrund- und Randfarbe (mit Deckkraft) per Farbwähler im Edit Mode wählbar, dazu "Farben zurücksetzen".
- Gruppen-Feed: Nachrichten blenden nach einstellbarer Zeit aus (Standard 20 Sekunden, abschaltbar). Scrollen blendet sie wieder ein.
- Gruppen-Feed: Tooltip und Klick gelten nur noch über dem Item-Link, nicht mehr über der ganzen Zeile.
- Gruppen-Feed: Breite und Höhe sind einstellbar (ersetzt den Regler "Sichtbare Zeilen").
- Der Edit-Mode-Rahmen des Rollfensters umfasst jetzt mehrere Zeilen.
- Behoben: Fehler beim Auswerten der Würfe (führender Link `|Hlootroll`).
- Behoben: Eigener Gewinn stand doppelt im Feed ("You" und der eigene Name).

## 0.1.4

- Behoben: Lua-Fehler im Edit Mode und bei `/sexyloot test` auf dem Forever-Client (fehlende Globals `GetItemQualityColor`, `GetItemInfo`, `GetItemInfoInstant`; jetzt Zugriff über `C_Item` mit Fallback).

## 0.1.0

- Erste Version: Rollfenster mit Würfen am Item, Beutefenster, Gruppen-Feed und Liste „Meine Beute“.
- Alle Fenster über den Edit Mode einstellbar (EditModeExpanded-1.0).
