###Alle
* /join ID - Fragt beim Spielleiter vom RPG ID an, ob man mitspielen darf
* /leave ID - Verlässt RPG ID (Man muss natürlich Mitspieler sein)
* /rpgList - Zeigt alle laufenen RPG (in allen Channels)
* /rpglist all - Zeigt alle gespeicherten RPGs (auch die, die grade nicht laufen)
* /rpglist my - Zeigt alle eigenen RPGs
* /showRPG ID - Zeigt alle Infos zum RPG ID
* /topChannel - Zeigt eine Liste der Channel und ihrer Spielzeit
* /topPlayer - Zeigt eine Liste der Spieler samt Spielzeit

###NUR Spielleiter
* /acceptPlayer ID:NICK - Akzeptiert NICK im RPG ID als Spieler (bei Anfragen)
* /addPlayer ID:NICK - Fügt NICK zum RPG ID hinzu oder zum eigenen RPG
* /changeHost ID:NICK - Gibt den Spielleiter an NICK ab
* /closeForJoin ID - Für Mitspiel-Anfragen geschlossen (Standard)
* /declinePlayer ID:NICK - Lehnt Anfrage von NICK zum RPG ID ab
* /end ID - Beendet das RPG - Es bleibt bestehen und kann später fortgesetzt werden **Auch für CMs - Bitte nur nutzen wenn Spielleiter off**
* /openForJoin ID - Öffnet das Spiel für Mitspiel-Anfragen (/join)
* /removePlayer ID:NICK - Entfernt NICK aus dem RPG ID oder dem Eigenen
* /setDescription ID:BESCHREIBUNG - Setzt die Beschreibung des RPG ID (des Eigenen) zu BESCHREIBUNG
* /setName ID:NAME - Setzt den Namen des RPG ID (des Eigenen) zu NAME
* /setTheme ID:THEME - Setzt das Thema des RPG ID (des Eigenen) zu THEME
* /start ID - Startet das RPG (Beim Erstellen ist das RPG sofort gestartet)

###Mods (Privilegierte User) [& CMs]
* /create NICK - Startet ein RPG mit NICK als Spielleiter

###CMs
* /addMod NICK - Fügt NICK als Mod hinzu (NICK kann nun RPGs erstellen)
* /app - Verlinkt diese Seite
* /chans - Zeigt alle offenen Channels samt anwesender CMs
* /forceP - Zeigt die Liste aller User, die momentan durch /forceP gemutet sind
* /forceP NICK1,NICK2,... - Mutet NICK1, NICK2, etc. und schickt ihnen einen Link zu einem /pp Fenster. Die User sollen ihre privaten Probleme privat klären und sich dann melden, wenn sie damit fertig sind.
* /forceP !NICK1,NICK2,... - Entfernt den Mute bei den genannten Nicks (Kann auch nur einer sein)
* /juschu NICK - Ermahnt NICK, dass das sexuelle Anschreiben Jugendlicher zur Sperrung führen kann
* /klammern NICK - Ermahnt NICK Klammern um seine Texte zu setzen
* /remove ID - **LÖSCHT** das RPG ID - Nur benutzen, wenn die Spieler es ausnutzen oder das RPG nie wieder fortgesetzt werden soll
* /removeMod NICK - Entfernt NICK als Mod (darf keine RPG mehr erstellen)
* /removeWindow NICK - Entfernt die RPG Hinweis Box bei NICK
* /showMods - Zeigt alle Mods
* /timeout - Zeigt die Liste aller User, die momenten einen Time-Out haben
* /timeout NICK[:ZEIT] - Mutet NICK temporär für ZEIT Minuten. Wenn keine Zeit angegeben wird, ist die Standard Zeit 5 Minuten
* /timeout !NICK - Entfernt den Time-Out von NICK