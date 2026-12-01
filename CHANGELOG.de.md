# Aloy Changelog

Was sich in jedem Aloy-Release geändert hat, das neueste zuerst.

## v0.7.2 — 2026-12-01

Kleine Verbesserungen an der Login-Seite und der Einladungs-E-Mail.

### Geändert

- **„What's new in Aloy" listet Releases.** Die Login- und die Sign-up-Seite
  zeigen eine Zeile pro Release: die Version, das Datum und eine kurze
  Zusammenfassung. Wähle ein Release aus, um die vollständigen Release Notes
  auf der Aloy-Website zu lesen.
- **Die Einladungs-E-Mail zeigt das Aloy-Logo.** Vorher stand dort der Name
  als Text.

### Behoben

- Die Liste „What's new in Aloy" zeigt keine Formatierungszeichen mehr.

## v0.7.1 — 2026-12-01

Korrekturen an Setup, Einladungen und neuen Workspaces.

Wir haben sie bei den ersten Sign-ups mit v0.7.0 gefunden. E-Mails von Aloy
kommen jetzt von einer Aloy-Adresse.

### Geändert

- **E-Mails von Aloy kommen von einer Aloy-Adresse.** Einladungen,
  Benachrichtigungen für Collaborators und Anmelde-E-Mails kommen von
  `noreply@mail.usealoy.com`, und eine Antwort erreicht unser Support-Team.
- **Eine neue Einladungs-E-Mail.** Sie nennt, wer dich eingeladen hat und
  wozu, hat genau einen Button und sagt, mit welcher E-Mail-Adresse du dich
  anmeldest.
- **Zeitzone per Eingabe finden.** Gib im Setup und in den Settings eine Stadt
  oder eine Zeitverschiebung ein. Ohne Suchtext zeigt die Liste eine Stadt für
  jede gängige Zeitverschiebung.
- **Personen beim Erstellen eines Workspace hinzufügen.** Das Panel
  New workspace listet die Personen deiner Organisation. Wähle die Personen
  und ihre Rolle aus: Sie bekommen Zugriff, sobald der Workspace erstellt ist.

### Behoben

- Der Profil-Schritt im Setup nennt jetzt das Konto, mit dem du dich
  angemeldet hast, und eine Anmeldung mit Slack übernimmt dein Slack-Foto.
- Die Einladungsseite hat genau einen Button Continue und funktioniert mit
  jeder Anmeldemethode, nicht nur mit Google.
- Im Panel New workspace füllt das Namensfeld nicht mehr das ganze Panel.
- Unter Organization › Members bleiben die Spaltenüberschriften sichtbar,
  während das Panel Invite offen ist.

## v0.7.0 — 2026-12-01

Donna, Account Health, Credits und ein neues Sign-up.

Donna antwortet jetzt in deinen AI sessions, Account Health zeigt, wer bei
jedem Account wichtig ist, und du kannst Aloy mit Credits bezahlen. Das
Sign-up ist neu: Melde dich mit Google, Microsoft oder Slack an. Sobald wir
dein Unternehmen freigegeben haben, führt dich das Setup durch deine
Organisation, deinen ersten Workspace und dein Team.

### Neu

- **Donna antwortet in einer AI session.** Sie liest deinen Workspace
  (Accounts, Issues, Contacts, Segments, Feature Requests und die
  Wissensdatenbank), zeigt bei der Arbeit, was sie gerade liest, und nennt
  ihre Quellen. Sie ändert nichts und sendet nichts: Eine Antwort an einen
  Kunden ist ein Entwurf am Issue. Jede Anfrage zeigt, wie lange Donna
  gearbeitet hat und wie viele Credits sie kostet (1, 4 oder 12). An der
  Kostengrenze einer Anfrage macht Donna als neue Aktion weiter, und du kannst
  sie stoppen. Bei 60 Credits fragt sie vorher, und ein Admin kann diese Zahl
  senken.
- **Memory an vier Stellen.** Account Memory, Contact Memory, deine eigenen
  Präferenzen für Donna und Workspace Memory, die Admins für das ganze Team
  pflegen. Donna liest sie und schlägt neue Memory-Einträge vor, die du
  freigibst.
- **Help improve Donna.** Unter Workspace › General › Donna wählt ein Admin,
  ob Aloy die Daten des Workspace nutzen darf, um Donna zu verbessern. Die
  Option ist standardmäßig an, und die Daten bleiben in der EU.
- **Account Health.** Setze für jeden Account einen Health-Score, oder lass
  Aloy ihn aus den Personen berechnen, mit denen du sprichst: aus Vibe, Risk
  und Buying role jedes Contacts. Scores bekommen Labels (Healthy, At risk,
  Urgent), die du in Segments nutzen kannst, und einen Workflow-Trigger
  „Score changed".
- **Relationship map.** Der Tab Humans eines Accounts ordnet jede Person nach
  Einfluss und Health an, zeichnet ein, wer an wen berichtet und wer
  zusammenarbeitet, und zeigt, wie die Chemie ist. Wähle Retire für eine
  Person, die das Unternehmen verlassen hat: Sie bleibt 90 Tage auf der Karte
  und zählt nicht mehr für Health.
- **Signals.** Trage bei einem Contact einen Anruf, ein Meeting oder ein
  Ereignis ein, das Aloy nicht sehen kann, und bewerte es als Positive,
  Neutral oder Risk.
- **Mit Microsoft oder Slack anmelden.** Neben Google kannst du dich mit einem
  Geschäfts- oder Schulkonto von Microsoft oder mit Slack anmelden. Nimm bei
  jeder Anmeldung dieselbe Methode. Bei Microsoft schickt dir Aloy eventuell
  zuerst einen Link, um deine E-Mail-Adresse zu bestätigen.
- **Setup nach der Freigabe.** Vier Schritte: dein Profil, deine Organisation
  (Name, Zeitzone, Sprache und Join with a verified domain), dein erster
  Workspace und Einladungen für dein Team. Deine 14-tägige Testphase startet
  mit 1.000 Credits, sobald du das Setup abschließt.
- **Ein Slack-Channel mit dem Aloy-Team für jede Organisation.** Jedes
  Mitglied kann jederzeit beitreten, über **Settings** → **Organization** →
  **General** → **Join on Slack**. Slack schickt die Einladung per E-Mail, und
  die Zeile zeigt ihren Status.

### Geändert

- **Aloy mit Credits bezahlen.** **Billing** hat ein neues Layout: dein
  Guthaben nach Quelle und wann es abläuft, dein Plan mit **Change plan**,
  eine Credit history, die du filtern kannst, und deine Rechnungen. Jedes
  Mitglied kann ein Abo abschließen, solange es keinen bezahlten Plan gibt,
  und Extra Credits kaufen. Einen bezahlten Plan ändern Owner und Admins der
  Organisation. Zahlungsseiten öffnen sich in einem neuen Tab. Ein jährliches
  Upgrade gibt dir die Credits für den Rest des Monats sofort. Billing zeigt,
  wie du eine fehlgeschlagene Zahlung behebst. Wird eine Zahlung erstattet,
  laufen die Credits ab, die sie bezahlt hat, und eine offene
  Kartenrückbuchung pausiert die Workspaces, bis sie endet.
- **Sign-up, Login und Bewerbung sind neu.** Die Bewerbung ist eine einzige
  Seite und fragt nur nach dem Namen deines Unternehmens und ein paar
  Antworten. Während wir sie prüfen, kannst du dem gemeinsamen Slack-Channel
  mit unserem Team beitreten: Slack schickt dir die Einladung per E-Mail, und
  die Seite zeigt, wann du beigetreten bist. Mit der Freigabe öffnet sich Aloy
  sofort.
- **Beitreten.** Nachdem du eine Einladung angenommen hast, prüfst du dein
  Profil, und Aloy öffnet deinen Workspace. Eine Person ohne Workspace wählt
  Workspaces und sendet eine Anfrage für alle; Admins entscheiden in
  **Access requests** über jeden Workspace einzeln. Admins können eine Person
  auch ohne Workspace einladen und eine entfernte Person erneut einladen.
- **Settings.** Jede Seite gruppiert ihre Einstellungen in Blöcken und hat
  dieselbe Breite. Ein Admin der Organisation ohne Workspace öffnet die
  vollständigen Einstellungen der Organisation. **Settings** →
  **Organization** → **General** zeigt, wo deine Daten gespeichert sind: EU
  (Frankfurt). Der Name der Organisation lässt sich nach dem Setup nicht mehr
  ändern.

### Behoben

- Billing zeigt die Preise, die die Zahlungsseite berechnet.
- Extra Credits kosten bei einem jährlichen Plan den jährlichen Preis pro
  Credit.
- Ein geplantes Downgrade bleibt bestehen, wenn ein Upgrade nicht bezahlt
  wird.
- Die Seite für pausierte Workspaces nennt eine offene Kartenrückbuchung.
- Credit history zeigt Erstattungen und verlorene Kartenrückbuchungen als
  solche, nicht als abgelaufene Credits.
- Die Slack-Einladung von der Seite zur Prüfung deiner Bewerbung kommt per
  E-Mail an, und die Seite zeigt ihren Status.
- Wenn wir dein Unternehmen freigeben, während die Seite zur Prüfung offen
  ist, zeigt sie sofort **Start Setup**. Vorher konnte sie dunkel werden, bis
  du sie neu geladen hast.

## v0.6.0 — 2026-11-26

Organizations, eine neue Account-Seite und die Expansion Pipeline.

Dein Unternehmen ist in Aloy jetzt eine Organisation, die mehrere Workspaces
enthalten kann und ein gemeinsames Guthaben an Credits hat. Dieses Release
bringt außerdem eine neue Account-Seite, Segments, die immer aktuell sind, die
Expansion Pipeline, neue Settings und ein klareres Layout auf jeder Seite.

### Neu

- **Organizations.** Dein Unternehmen ist jetzt eine Organisation, die mehrere
  Workspaces enthalten kann, zum Beispiel einen für jedes Produkt. Unter
  **Settings** → **Organization** erstellen Admins Workspaces, laden Personen
  mit einer Rolle in der Organisation und Zugriff auf einen oder mehrere
  Workspaces ein, geben Zugriff und entfernen Personen. Der Owner kann die
  Inhaberschaft übertragen. Jedes Mitglied sieht die Workspaces und kann um
  Zugriff auf einen Workspace bitten.
- **Expansion.** Setze bei einem Account Potential (0 bis 100) und ein
  Sales tandem. Die Pipeline zeigt echte Opportunities als Table und als Board:
  Erstelle und bearbeite sie, zieh eine Karte, um ihre Stage zu ändern, wähle
  Keep oder Dismiss für das, was Aloy erkannt hat, und nimm jede Änderung mit
  Undo zurück. Der Tab Expansion eines Accounts listet seine Opportunities.
  Potential hat ein Label (High, Medium oder Low), das du in Segments nutzen
  kannst, und ein Workflow-Trigger „Score changed" läuft, wenn sich Potential
  ändert. Die Territory Map der Expansion Overview braucht Health. Health ist
  noch nicht verfügbar, deshalb zeigt die Overview vorerst einen Platzhalter.
- **Milestones.** Füge einem Account einen Milestone hinzu, mit Datum,
  Kategorie, Auswirkung und Notiz. Milestones erscheinen in Memory und in der
  Timeline des Accounts.
- **Direkt im Account erstellen.** Über das Menü New eines Accounts erstellst
  du in einem Seitenpanel einen Task, ein Issue, einen Contact, einen
  Milestone, einen Memory-Eintrag oder ein Callout.
- **Segments.** Filtere Accounts und Contacts nach einem oder mehreren
  Segments und füge ausgewählte Zeilen einer statischen Liste hinzu.
- **Pins.** Pinne jede Seite im neuen Bereich Pinned der Seitenleiste an. Der
  Breadcrumb ist jetzt ein Menü, über das du zu einem anderen Bereich oder zu
  einer gespeicherten Ansicht springst.

### Geändert

- **Ein Guthaben an Credits.** Alle Workspaces deiner Organisation verbrauchen
  Credits aus einem gemeinsamen Guthaben. **Settings** → **Organization** →
  **Billing** zeigt das Guthaben, wann jede Gruppe von Credits abläuft, und
  den Verbrauch jedes Workspace und jedes Teammitglieds. Owner und Admins der
  Organisation ohne Workspace können Billing ebenfalls öffnen.
- **Sign-up als Organisation.** Beim Sign-up fragt Aloy nach dem Namen deiner
  Organisation und deines ersten Workspace und danach, ob Kolleginnen und
  Kollegen mit deiner E-Mail-Domain automatisch beitreten. Sobald deine
  Organisation aktiv ist, tritt eine Person, die sich mit dieser Domain
  anmeldet, ohne Zugriff auf einen Workspace bei und bittet darum.
- **Dein Workspace steht in der Webadresse,** zum Beispiel
  `app.usealoy.com/acme/home`. Alte Links funktionieren weiter. Wenn du mehr
  als einen Workspace hast, wechselst du über den Namen oben in der
  Seitenleiste zwischen ihnen.
- **Eine neue Account-Seite** mit sieben Tabs: Overview, Timeline, Issues,
  Tasks, Requests, Memory und Humans. Bearbeite jede Property in der Liste
  rechts. Alte Links zu den früheren Tabs öffnen den passenden neuen Tab.
- **Contacts bekommen dieselbe Tabelle wie Accounts,** mit gespeicherten
  Ansichten, Filtern, Sortierung, Gruppierung, Bearbeiten direkt in der Zelle
  und einer Auswahlleiste. Neue Accounts und Contacts legst du in einem
  Seitenpanel an.
- **Segments sind immer aktuell.** Ein dynamisches Segment zeigt, wer in dem
  Moment passt, in dem du es öffnest. Es kann Accounts oder Contacts enthalten
  und Datumswerte relativ zu heute prüfen. Ein Segment öffnet sich als Tabelle
  seiner Mitglieder, und die Seite Segments zeigt eine Liste mit Vorschau. In
  einem großen Workspace laden die Listen der Accounts und Contacts um ein
  Mehrfaches schneller.
- **Dynamische Segments haben keine manuellen Ausnahmen mehr.** Dieses Release
  entfernt alle Einträge, die von Hand hinzugefügt oder ausgeschlossen wurden.
  Um eine feste Gruppe zu behalten, nutze eine statische Liste oder friere ein
  dynamisches Segment ein.
- **Neue Settings** mit eigener Seitenleiste: Organization, Workspace,
  Connections, AI & agents und Personal, dazu eine Suche. Slack, E-Mail und
  Formulare findest du unter **Connections** → **Channels**: Aloy liest einen
  neuen Slack-Kanal erst, wenn du seinen Typ wählst. Die Fragetypen stehen
  unter **Workspace** → **Tags & labels**, das automatische Archivieren unter
  **Workspace** → **General**. Ein Formular kann ein Feature-Request-Formular
  sein. Alte Links zu den Einstellungen öffnen die neuen Seiten.
- **KI-Arbeit ist in Sessions organisiert.** Eine Session hat eine eigene
  Seite, lässt sich über „@" mit Accounts, Issues und anderen Objekten
  verknüpfen und kann archiviert und wiederhergestellt werden. Donna antwortet
  noch nicht.
- **Ein klareres Layout.** Die Navigation, die Seite und das Panel für die
  KI-Arbeit sind getrennte Flächen. Jede Seite hat denselben Kopfbereich,
  dieselben Tabs und dieselben Karten. Der Text ist eine Stufe größer, und
  kleiner grauer Text und die Ränder von Bedienelementen sind besser lesbar.
  Dialoge, Menüs, Bedienelemente und Hinweise funktionieren überall gleich,
  auch mit der Tastatur.
- **Begriffe.** Eine Person in deinem Workspace heißt jetzt „teammate";
  „agent" meint nur noch einen KI-Agenten. Das „Brain" eines Accounts oder
  Contacts heißt jetzt „Memory".
- **Wissensdatenbank und kleinere Änderungen.** Erstelle und bearbeite eine
  Sammlung im Seitenpanel, mach ein Löschen ein paar Sekunden lang rückgängig
  und pinne die Seiten der Wissensdatenbank an. Eine neue Automatisierungsregel
  verlangt einen Filter und passt nicht mehr auf alles.

### Behoben

- „View in Aloy" in einer Slack-Nachricht öffnet das Issue im richtigen
  Workspace. Eine Einladung erneut zu senden funktioniert. Aloy sagt dir, wenn
  es eine Einladungs-E-Mail nicht senden konnte. Gespeicherte Issue-Filter
  bleiben für jeden Workspace einzeln erhalten.
- Unter **Channels** → **Email** verifiziert **Send one for me** die
  Support-Adresse. Wenn du die Standardadresse für den Support entfernst,
  bleiben Absenderformat und Signatur erhalten.
- Ein Workspace, der nach Juli 2026 aktiviert wurde, hat jetzt seine fünf
  Standardspalten im Issues-Board.
- Erfolgs- und Fehlermeldungen erscheinen auf jeder Seite.
- Browser-Tabs nutzen ein einheitliches Titelmuster („Issues — Aloy"), nennen
  Aloy und sind auf Englisch. Die Seite für die Slack-Verbindung und mehrere
  ältere Seiten sind jetzt auf Englisch.

## v0.5.0 — 2026-11-26

Ein neues Workspace-Layout und Properties für deine Datensätze.

Dieses Release bringt ein neues Workspace-Layout und ein einziges Wort für die
Werte, die deine Datensätze beschreiben: Property. Accounts und Contacts
zeigen jetzt nur noch die Properties, die Aloy braucht, und Workflows können
auf jede Property eines Accounts reagieren.

### Neu

- Eine Accounts-Ansicht kannst du nur für dich behalten oder mit dem ganzen
  Workspace oder mit ausgewählten Teams teilen, und du kannst ihr ein Icon
  geben. Wenn du eine geteilte Ansicht änderst, ohne sie zu speichern, bleibt
  die Änderung bei dir, bis du sie speicherst oder verwirfst.
- Die Contacts-Liste kannst du nach den Properties sortieren und filtern, die
  dein Workspace angelegt hat. Du hast dieselben Möglichkeiten wie bei den
  Standard-Properties: Text, Zahlen, Datumswerte, Ja/Nein und Auswahllisten.
  Leere Werte stehen beim Sortieren am Ende.
- Ein Workflow kann starten, wenn sich eine beliebige Property eines Accounts
  ändert, und du kannst ihn auf eine einzelne Property beschränken.
  Workflow-Bedingungen können auch die Properties prüfen, die dein Workspace
  angelegt hat.
- Die Details eines Contacts zeigen seine Slack-User-ID. So siehst du, warum
  Aloy eine Slack-Nachricht dieser Person zugeordnet hat. Partner steht jetzt
  beim Namen und bei der Domain eines Accounts.

### Geändert

- Aloy hat ein neues Layout: links eine Seitenleiste, die du andocken oder
  ausblenden kannst, eine Home-Seite und rechts ein Panel, das die laufende
  KI-Arbeit zeigt. Die Accounts-Seite ist jetzt eine Tabelle wie in einer
  Tabellenkalkulation, die du mit der Tastatur bearbeiten kannst: mit Filtern,
  Sortierung, Gruppierung, einer Auswahl der angezeigten Properties und einer
  Berechnungszeile.
- Aloy nutzt ein einziges Wort für die Werte, die einen Account, einen Contact
  oder ein Issue beschreiben: Property. In Menüs, Einstellungen und Meldungen
  steht jetzt „property", wo vorher „field" stand. Sonst ändert sich nichts.
- Accounts zeigen Status, Typ, Branche, MRR, ARR, Vertragswert,
  Vertragstermine und automatische Verlängerung nicht mehr. Contacts zeigen
  Telefon, Slack-E-Mail, LinkedIn, Zeitzone, Rolle und Einfluss nicht mehr.
  Lege eigene Properties für die Werte an, die dein Team davon nutzt. Ein
  neuer Account fragt nur noch nach dem, was Aloy braucht.
- Den Workflow-Trigger „MRR changed", die MRR-Bedingungen, die
  Workflow-Vorlagen für MRR und Verträge und die MRR-Summe bei Segments gibt
  es nicht mehr. Nutze stattdessen eine eigene Property und den neuen Trigger
  „Account property changed".

### Behoben

- Dezimalzahlen, Datumswerte und Werte mit Datum und Uhrzeit in deinen eigenen
  Properties werden jetzt gespeichert. Die Accounts-Tabelle zeigt die Werte
  deiner eigenen Properties, und Segment-Regeln auf Properties mit
  Mehrfachauswahl finden jetzt die richtigen Accounts. Die Account-Übersicht
  zeigt die richtige Zahl offener Issues.

## v0.4.0 — 2026-10-06

Ein einfacherer Weg, Aloy in Slack zu autorisieren.

Aloy fragt nur noch einmal nach allen Berechtigungen seiner Slack-App. Admins
können diese Autorisierung erneuern, ohne die Verbindung zu trennen.

### Neu

- Admins eines Workspace können Aloy unter Connected Services für den
  verbundenen Slack-Workspace erneut autorisieren. Wenn du die erneute
  Autorisierung abbrichst oder nicht abschließt, bleiben die bestehende
  Verbindung und ihre Kanäle erhalten.

### Geändert

- Wenn du Slack verbindest, muss ein Slack-Admin jetzt mehr Berechtigungen der
  App freigeben als bisher. Slack zeigt vor der Freigabe die vollständige
  Liste.
- Die erneute Autorisierung funktioniert nur für den Slack-Workspace, der schon
  verbunden ist. Um einen anderen Slack-Workspace zu verbinden, trenne zuerst
  die Verbindung.
