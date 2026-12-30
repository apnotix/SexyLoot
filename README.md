<div align="center">

# 🎲 SexyLoot

**Loot, Würfe und Beute auf einen Blick.**
Rollfenster mit den Würfen aller Spieler direkt am Item, ein Beutefenster im Stil von XLoot, ein Gruppen-Feed und eine Liste deiner letzten Funde. Alles frei einstellbar im Edit Mode.

![WoW Forever](https://img.shields.io/badge/WoW-Forever-e8c26a?style=for-the-badge)
![Interface](https://img.shields.io/badge/Interface-120100%20%7C%2016001-3b2b12?style=for-the-badge)
![Edit Mode](https://img.shields.io/badge/Edit%20Mode-ja-4fc16a?style=for-the-badge)

[🇬🇧 English version](README.en.md)

</div>

---

## 🎨 Einheitlicher Look

Alle acht Fenster sehen gleich aus und passen zu **SexyQuestHelper**: dunkelbraune Fläche, 2-Pixel-Goldrand, Titelband mit Badge (z. B. Anzahl der Gegenstände), Karten mit feinen Trennlinien, farbige Etiketten für Zustände (grün, bernstein, grau, rot, blau) und ein grüner Aktionsknopf. Schrift: **Morpheus** (Spielschrift) für Titel, **Inter** für den übrigen Text (mitgeliefert, SIL Open Font License). Clients in Russisch, Koreanisch und Chinesisch behalten die Spielschrift.

Hintergrund und Rand sind fest und lassen sich nicht einstellen.

---

## 🧭 Ersteinrichtung

Nach dem ersten Start öffnet sich ein Fenster mit einer Kachel je Fenster (Würfelfenster, Freie Würfe, Gewinner-Anzeige, Beutefenster, Gruppen-Feed, Zuletzt gelootet, Loot-Einblendung, Geld, Taschen-Hinweis, Entzauber-Knopf) samt Vorschau (Klick = ein/aus; aus blendet nur aus), dazu die Preisquelle, ab wie vielen freien Plätzen der Taschen-Hinweis kommt, und ein paar Schalter (graue Items, Geld, schnelles Plündern, Gewinner-Ton, Animationen). Mit `/sem setup SexyLoot` kommst du jederzeit zurück.

## ✨ Das kann SexyLoot

### 🎲 Rollfenster: Bedarf, Gier, Passen
Kein Rätselraten mehr, wer was gewürfelt hat. Ein Fenster „Gruppenwurf“ mit Anzahl im Badge, darin eine Karte je Gegenstand.

- 🎯 **Würfe am Item:** Wahl und Wurf jedes Spielers stehen direkt unter dem Gegenstand, in Klassenfarben.
- 🏆 **Gewinner auf einen Blick:** Der Sieger bekommt einen Haken, Bedarf schlägt Gier.
- ⏱️ **Timer-Leiste:** Sie wird rot, wenn die Zeit knapp wird.
- 🔍 **Tooltips:** Fahr über das Item und sieh den normalen Item-Tooltip des Spiels.
- 📜 **Quest-Gegenstände:** Mit **SexyQuestHelper** steht unter dem Namen, wer in der Gruppe den Gegenstand noch für eine Quest braucht („Quest: Anna braucht 2“).
- 🔒 **Ehrliche Buttons:** Sie sperren erst, wenn deine Wahl wirklich angekommen ist. Bricht du bei einem Bind-on-Pickup-Item die Nachfrage ab, kannst du noch einmal wählen.
- ⬆️ **Wachstumsrichtung** nach oben oder unten, mit einstellbarem Abstand.
- 📋 **Würfe als Tabelle:** Jeder Spieler hat eine eigene Zeile mit Name in Klassenfarbe, einem Etikett für die Wahl (Bedarf grün, Gier bernstein, Passen grau, „wartet“ grau) und dem Wurf rechts. Bestes Ergebnis oben, Passen gedimmt, der Gewinner golden mit Haken. Schriftgröße einstellbar.
- 📦 **Viele Items gleichzeitig:** Wird die Liste höher als die einstellbare Maximalhöhe, klappen ältere Zeilen auf Item, Buttons und eine Kurzzeile („2 von 5 haben gewählt“) ein. Mit der Maus über der Kurzzeile siehst du alle Würfe. Zeilen, bei denen du noch wählen musst, bleiben möglichst offen.
- ➖ **Ein- und ausklappbar:** Ein Klick auf den Kopf einer Rollzeile (Plus/Minus-Symbol) klappt die Spielerliste ein oder aus. Shift- oder Strg-Klick verlinkt weiter das Item.
- ⏳ **Bleibt nach dem Wurf stehen:** Das Fenster verschwindet erst nach einer einstellbaren Zeit (3 bis 30 Sekunden). Ein Countdown („Schließt in 7s“) und die leerlaufende Leiste zeigen, wann.
- 🔄 **Überlebt einen Reload:** Ein laufender Wurf wird danach wiederhergestellt.

### 🏆 Gewinner-Anzeige
Wer einen Wurf gewinnt, erscheint groß mitten auf dem Bildschirm.

- 🖼️ **Item mit Symbol,** Symbolrahmen und Name in Qualitätsfarbe. Der Gewinner steht in Klassenfarbe daneben, Wurfart (Bedarf, Gier, Passen) und Ergebnis als Etiketten.
- 🙋 **„Du gewinnst!“**, wenn du es bist.
- ✨ **Auffällig:** Ein pulsierender Schein in Qualitätsfarbe (bei dir selbst grün) und eine weiche Ein- und Ausblend-Animation.
- 📚 **Mehrere Gewinner:** Gewinnen mehrere kurz nacheinander, stehen die Karten untereinander, jede mit eigenem Timer (1 bis 5 gleichzeitig). Das Badge zeigt die Stapelposition („1/2“).
- 📏 **Schriftgröße** und **Anzeigedauer** einstellbar.

Gewinnt jemand anderes, erscheint statt der großen Karte ein **schmaler Toast** mit Symbol, Gegenstand, Gewinner und Wurf.

### 🎁 Beutefenster
Ersetzt das Standard-Beutefenster.

- 🌈 **Qualitätsfarben** für Symbolrahmen und Namen, Menge am Symbol. Das Titelband zeigt den Namen des Ziels und die Anzahl der Beutestücke.
- 🏷️ **Etiketten:** „Gruppenloot“ (blau) oder „Freie Beute“ (grau) unter jedem Namen.
- 🖱️ **Klick zum Looten**, Shift-Klick verlinkt das Item im Chat.
- ✅ **„Alles nehmen“** als grüner Knopf in der Fußleiste, mit einem Klick oder per **Hotkey**, den du im Edit Mode festlegst (auch mit Strg, Alt oder Umschalt).
- 🪙 **Auto-Loot** wird unterstützt.
- 🩶 **Graue Items automatisch** einsammeln (optional).
- 💰 **Geld** wird automatisch eingesammelt (abschaltbar).
- 🏷️ **Gruppenloot-Markierung:** Ab welcher Qualität ein Item als Gruppenloot beschriftet wird, stellst du selbst ein.
- 🔎 **Symbolgröße** von 24 bis 48 Pixel.

### 📜 Gruppen-Feed
Wer hat was bekommen?

- 👥 **Alle Funde der Gruppe** mit Itemlink und Klassenfarbe des Spielers.
- 🎲 **Würfel-Details im Tooltip:** Mit der Maus über dem Item-Link einer Zeile siehst du alle Wahlen und Würfe, sortiert nach Ergebnis oder Spielerreihenfolge.
- 🕐 **Zeitstempel** (abschaltbar), **Mausrad** zum Blättern.
- 🌫️ **Blendet sich aus:** Nachrichten verschwinden nach einstellbarer Zeit (5 bis 120 Sekunden, abschaltbar). Beim Scrollen kommen sie wieder.
- 🔤 **Breite**, **Höhe** und **Schriftgröße** einstellbar (die Zeilenzahl ergibt sich daraus).

### 🎯 Freie Würfe
Für Kisten und alles, wobei die Gruppe von Hand mit `/roll` würfelt.

- 👥 **Erscheint automatisch,** sobald mindestens zwei Spieler gewürfelt haben (abschaltbar).
- 🥇 **Der höchste Wurf steht oben,** mit bernsteinfarbenem Platz-Etikett, golden hinterlegt und mit Haken, bei Gleichstand mehrere. Andere Würfelbereiche als 1–100 stehen dabei und werden fair verglichen.
- 📣 **Gewinner ansagen:** Ein Button im Fenster schreibt den Gewinner (bei Gleichstand alle) in einen Kanal deiner Wahl: automatisch (Instanz, Schlachtzug, Gruppe, sonst Sagen), Sagen, Gruppe, Schlachtzug, Instanz, Gilde, Schreien oder ein nummerierter Chatkanal. Den Kanal schaltest du im Edit Mode durch.
- ⏱️ **Leert sich selbst:** Nach einer einstellbaren Zeit ohne neuen Wurf (5 bis 120 Sekunden) verschwindet die Liste, eine goldene Leiste unter dem Band und „Schließt in 12s“ im Badge zeigen wann.

### 🎒 Meine Beute
Perfekt beim Leveln: die kleine Liste deiner letzten Funde.

- 🧵 **Stapel:** Leinenstoff, Erz und Co. werden zusammengezählt („x5“).
- 💵 **Wert pro Eintrag:** Hinter jedem Item steht der Verkaufswert, bei Stapeln für den ganzen Stapel.
- 💰 **Verkaufswert** der gesamten Liste in Gold, Silber und Kupfer, in einer Fußleiste.
- 🏷️ **Preisquelle:** Auktionspreis von Auctionator, Mastercraft, TSM, Oribos Exchange oder Auctioneer (wenn installiert), sonst Händlerpreis. Im Edit Mode umschaltbar.
- 📊 **Tooltip** über dem Titelband: Dauer, Anzahl und Wert der Beute der Sitzung, das teuerste Item sowie Wert und Items pro Stunde.
- ⏱️ **Sitzungsdauer** als Badge im Titelband (seit Login oder dem letzten Leeren der Liste).
- ❗ **Questitems** tragen ein gelbes Ausrufezeichen am Symbol.
- 🔢 **3 bis 10 Einträge**, alles abschaltbar.
- ⬇️ **Wachstumsrichtung:** Die Liste wächst nach oben oder, per Einstellung, nach unten.

### ✨ Loot-Einblendung
Gerade gelootete Items erscheinen kurz als Karten mit Symbol (Rahmen in Qualitätsfarbe), Name, Anzahl und Verkaufswert und blenden dann aus. Questitems tragen zusätzlich ein Etikett „Quest“. Gleiche Items werden zusammengezählt, mit der Maus darüber bleibt die Zeile stehen und zeigt den Item-Tooltip. Einstellbar: Anzeigedauer, Anzahl Zeilen, Wert ausblenden. `/sexyloot toast` zeigt Beispiele.

Gelootetes **Geld** erscheint ebenfalls in der Einblendung, summiert oder (Option) jeder Betrag einzeln. Selbst hergestellte Items werden mit angezeigt.

### 🧲 Andocken
Jedes Fenster lässt sich im Edit Mode an ein anderes andocken: **„Andocken: Ziel wechseln“** schaltet durch Aus und die anderen Fenster, **„Andocken: Seite wechseln“** wählt unten, oben, links oder rechts. Das Fenster wandert dann mit seinem Ziel. Als Ziel stehen auch die Fenster der anderen Sexy-Addons (SexyQuestHelper, SexyInterrupter, SexyHarvester), sofern sie geladen sind. Ziehst du es im Edit Mode selbst, löst es sich wieder. Die Auswahl steht im Chat.

### 💰 Geld
Kleiner Rahmen mit deinem aktuellen Geld und dem Verkaufswert aller Items in deinen Taschen. Der Tooltip zeigt das Geld all deiner Charaktere (sobald du sie einmal gespielt hast). Position und Farben im Edit Mode.

---

### 🧹 Taschen aufräumen
Ist das Inventar fast voll (Standard: höchstens 4 freie Plätze), erscheint ein kleiner Hinweis. Mit **„Aufräumen“** (oder `/sl bags`) öffnet sich ein Dialog mit den **günstigsten Items** deiner Taschen, jeweils mit Anzahl und Wert; graue Items stehen ganz oben. Mit SexyQuestHelper werden Items, die eine Quest in deinem Log noch braucht, nicht angeboten. Meldet das Spiel beim Looten „Inventar ist voll“, öffnet sich der Dialog von selbst direkt neben dem Beutefenster (abschaltbar). Wirfst du dann etwas weg, wird die noch offene Beute automatisch genommen. Wegwerfen braucht zwei Klicks („Wegwerfen“, dann „Sicher?“); Questitems ohne Händlerpreis (also echte Questgegenstände) und Items mit Preis 0 bleiben außen vor. Den Wert liefert wahlweise ein Preis-Addon (Auctionator, Mastercraft, TSM, Oribos Exchange, Auctioneer, Preise in Blau) oder der Händlerpreis. Die Liste lässt sich mit dem Mausrad scrollen. Einstellbar: ab wie vielen freien Plätzen der Hinweis kommt, sichtbare Zeilen, höchste Qualität, „Nur Junk“ (graue Items), „Berufs-Items ignorieren“ (Handwerksmaterial, Rezepte, Reagenzien; Standard an), Items ohne Preis und Preisquelle.

---

### ✨ Entzaubern
`/sl de` öffnet eine Liste aller **entzauberbaren Waffen und Rüstungsteile** in deinen Taschen (Qualität von Grün bis Blau einstellbar, Items aus Ausrüstungssets bleiben außen vor). Ein Klick auf **„Entzaubern“** wirkt den Zauber direkt auf dieses Item, **„Alle entzaubern“** unten auf das jeweils nächste (du klickst wiederholt dieselbe Stelle, Blizzard erlaubt nur einen Zauber je Klick), die Beute erscheint im Beutefenster. Das geht nur außerhalb des Kampfes und mit der Verzauberkunst. Hemden, Wappenröcke, Schmuck und Angelruten werden nicht angeboten. Zum Öffnen gibt es außerdem einen **Knopf**, den du im Edit Mode frei platzierst und skalierst. Er zeigt das Zaubersymbol und die Anzahl entzauberbarer Items und lässt sich auf „nur sichtbar, wenn etwas entzauberbar ist“ stellen.

---

### 📒 Ledger
SexyLoot merkt sich, wofür Gold kam und ging: Beute (auch der Gruppenanteil), Quests, Händler (Verkauf, Einkauf), Reparatur, Auktionshaus, Post, Handel, Flüge, Lehrer und Sonstiges, je Charakter für 30 Tage, dazu die letzten 500 Buchungen. Der Tooltip des Geldfensters zeigt den heutigen Tag nach Art und die letzten 7 Tage. Ein **Klick** auf das Geldfenster (oder `/sl ledger`) öffnet das **Ledger-Fenster**: Zeitraum (heute, gestern, 7 Tage, 30 Tage), Charakter, Einnahmen/Ausgaben/Netto und die Ansichten **Verlauf** (Gold am Tagesende), **Tage** (Einnahmen und Ausgaben je Tag, Klick zeigt den Tag), **Kategorien** (je Kategorie Anzahl, Durchschnitt, Tagesverlauf, Anteil am Umsatz und Netto; Klick zeigt ihre Buchungen) und **Buchungen** (mit Suche und Filter).

---

## 🛠️ Alles im Edit Mode einstellbar

Öffne den **Edit Mode**, klicke ein SexyLoot-Fenster an und stell es ein. Der Dialog hat einklappbare Abschnitte (Darstellung, Andocken, Position und Größe, Sichtbarkeit) und stammt aus der eigenen Bibliothek **SexyEditMode**.

**Jedes der acht Fenster bietet:**

| Option | Wirkung |
| --- | --- |
| 📍 Position | Frei ziehen, am Bildschirmrand geklemmt |
| 🔍 Skalierung | 50 bis 200 % |
| 👁️ Ausblenden | Fenster dauerhaft aus |
| ⏻ Ein/Aus-Schalter (oben rechts im Einstellungsfenster) | Ganz abschalten: nichts wird angezeigt oder aufgezeichnet, und Blizzards eigenes Fenster bleibt unberührt (Würfel- und Beutefenster ersetzen Blizzards Fenster nur, wenn sie an sind; gilt nach `/reload`) |
| ⚔️ Im Kampf ausblenden | Nur außerhalb des Kampfs sichtbar |
| 🖱️ Nur bei Mouseover | Erscheint erst, wenn du mit der Maus darüberfährst |
| 🧭 Koordinaten | Bildschirmposition per Zahleneingabe |
| 🧲 Andocken | An ein anderes Fenster ankoppeln (Ziel und Seite wechseln) |

**Dazu die eigenen Optionen jedes Fensters:**

| Fenster | Optionen |
| --- | --- |
| 🎲 Rollfenster | Wer den Gegenstand für eine Quest braucht (SexyQuestHelper) · Würfe am Item ausblenden · Neue Fenster nach oben wachsen lassen · Animationen · Abstand zwischen Fenstern · Schriftgröße der Würfe · Maximale Höhe der Liste · Fenster nach dem Wurf anzeigen (Sekunden) |
| 🎯 Freie Würfe | Schon bei einem Würfler anzeigen · Liste leeren nach (Sekunden ohne Wurf) · Maximale Zeilen · Schriftgröße · Ansage-Kanal wechseln · Kanal-Nummer · Test-Würfe starten |
| 🏆 Gewinner-Anzeige | Schriftgröße · Anzeigedauer · Gleichzeitig angezeigte Gewinner · Test-Gewinner anzeigen |
| 🎁 Beutefenster | Graue Items automatisch einsammeln · Geld nicht automatisch einsammeln · Schnell plündern · Gruppenloot-Markierung ab Qualität · Symbolgröße · Knopf „Alles nehmen“: Höhe, Breite oder volle Breite · Hotkey für „Alles nehmen“ festlegen oder entfernen · Testbeute öffnen |
| 📜 Gruppen-Feed | Zeitstempel ausblenden · Wurfdetails nach Spielerreihenfolge sortieren · Nachrichten nicht ausblenden · Ausblenden nach (Sekunden) · Breite · Höhe · Schriftgröße · Feed leeren |
| ✨ Loot-Einblendung | Wert ausblenden · Anzeigedauer · Anzahl Zeilen · Test-Beute anzeigen |
| 💰 Geld | Nur Position · Gespeicherte Charaktere zurücksetzen |
| 🎒 Meine Beute | Sitzungsdauer ausblenden · Gesamtwert ausblenden · Wert pro Eintrag ausblenden · Gleiche Items nicht stapeln · Wachstumsrichtung wechseln · Anzahl Einträge · Liste leeren |

### 👀 Demodaten im Edit Mode
Solange der Edit Mode offen ist, zeigt jedes Fenster Beispielinhalte: zwei Würfe, eine Testbeute, Feed-Zeilen und gelootete Items. So siehst du sofort, wie Skalierung, Symbolgröße und Zeilenzahl aussehen. Beim Verlassen verschwinden sie wieder.

---

## 🌍 Sprachen
Deutsch und Englisch. Deutsche Clients zeigen Deutsch, alle anderen Clients Englisch. Bedarf, Gier, Passen und „Beim Aufheben gebunden“ kommen direkt aus dem Spiel und erscheinen in der Sprache deines Clients.

## 🔤 Schriften
Marcellus und Inter liegen in `media/fonts` (SIL Open Font License, Lizenztexte daneben). Sind sie nicht ladbar oder spielst du auf einem russischen, koreanischen oder chinesischen Client, nutzt SexyLoot die Spielschrift.

---

## 🎨 Gemeinsamer Stil
Mit dem Haken **„Gemeinsamen Stil nutzen (SexyEditMode)“** oben in der Darstellung kommen Schriften, Titelgröße, Balkentextur, Fensterrahmen, Rand- und Hintergrundfarbe und Deckkraft aller Fenster (die Icon-Rahmen behalten die Qualitätsfarbe) aus SexyEditMode (/sem › SexyEditMode › Gemeinsamer Stil). Die Schriftgröße des Inhalts bleibt die eigene. Die eigenen Optionen für den Rest sind dann ausgeblendet und gelten wieder, sobald der Haken aus ist.

---

## 📥 Installation

1. Ordner `SexyLoot` in dein `Interface/AddOns`-Verzeichnis des Forever-Clients kopieren.
2. Spiel starten oder `/reload`.
3. Edit Mode öffnen und die Fenster nach Wunsch platzieren.

## ⌨️ Befehle

| Befehl | Wirkung |
| --- | --- |
| `/sexyloot test` | Testdaten in allen Fenstern |
| `/sexyloot roll` | Testwurf |
| `/sexyloot loot` | Testbeute |
| `/sexyloot feed` | Beispielzeilen im Feed |
| `/sexyloot mine` | Beispiele in „Meine Beute“ |
| `/sexyloot toast` | Beispiele in der Loot-Einblendung |
| `/sexyloot winner` | Beispiel-Gewinner |
| `/sexyloot freeroll` | Beispiel-Würfe in „Freie Würfe“ |
| `/sexyloot bags` | Aufräum-Dialog für die Taschen öffnen oder schließen |
| `/sexyloot de` | Entzauber-Fenster öffnen oder schließen |
| `/sexyloot ledger` | Ledger-Fenster öffnen oder schließen (auch Klick auf das Geldfenster) |
| `/sexyloot price [Item]` | Zeigt, was jedes Preis-Addon für ein Item liefert |
| `/sexyloot debug` | Debug-Ausgaben zu Würfen und Klicks ein- oder ausschalten |

Kurzform: `/sl`

---

## ⚠️ Gut zu wissen

- 🧪 **Frühe Version.** Die Würfelerkennung liest die Loot-Chatnachrichten des Spiels. Zeigt dein Client andere Texte, erscheinen die Würfe nicht am Item. Melde dich dann mit einem Screenshot und dem Chat-Text.
- 👑 **Plündermeister** (Master Loot) wird vom Beutefenster nicht unterstützt.
- ⏳ Die **Wurfzeit** legt das Spiel fest, sie lässt sich nicht einstellen.
- 🏷️ Die **Gruppenloot-Markierung** ändert nur die Beschriftung im Beutefenster. Ab welcher Qualität gewürfelt wird, bestimmt der Gruppenleiter.
- 📋 Es gibt bewusst **keine Auswahllisten**, weil Addon-Frames mit `UIDropDownMenuTemplate` im Forever-Client blockiert sind. Stattdessen gibt es Schieberegler, Checkboxen und Schaltflächen.

## 🐞 Fehler melden

Fehler und Wünsche bitte als [Issue auf GitHub](https://github.com/apnotix/SexyLoot/issues) melden. Aktiviere vorher `/console scriptErrors 1` und schick die Lua-Fehlermeldung mit.

## 🙏 Danksagung

- Die eigene Bibliothek **SexyEditMode** (eingebettet unter `lib/`)
- **LibStub** (gemeinfrei)
- Schriften [Marcellus](https://fonts.google.com/specimen/Marcellus) und [Inter](https://fonts.google.com/specimen/Inter) (SIL Open Font License 1.1)
- Inspiriert von **XLoot**

---

<div align="center">

Gemacht von **apnotix** · Auch von mir: **SexyInterrupter**

</div>
