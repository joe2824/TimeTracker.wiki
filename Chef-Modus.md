# Chef-Modus

Für Vorgesetzte, die die Berichte ihres Teams selbst per Mail bekommen. Einschalten unter
**Einstellungen → Chef-Modus** (Karte weit unten); dort werden auch das Team (Name + E-Mail) und
das Betreff-Merkmal hinterlegt. Der Schalter liegt in `settings.json` und bleibt damit über
Neustarts erhalten.

Im Tab **Team** wird ein Monat gewählt und „Berichte einlesen“ gedrückt. Gesucht wird im
Posteingang (auf Wunsch samt Unterordnern) vom Monatsersten bis zum 20. des Folgemonats nach
Mails mit dem Betreff-Merkmal. Das Ergebnis ist eine Liste: wer hat abgegeben (mit Datum), wer
fehlt. Dazu CSV-Export und eine Sammel-Erinnerung an die Fehlenden.

Zuordnung zur Person: E-Mail-Adresse, sonst Absendername, sonst der Name aus dem Betreff.

Reiner Lesezugriff: es wird keine Mail verschoben, markiert oder gelöscht.

## Warum ohne Stunden?

Der Chef-Modus liest **nur den Briefumschlag** – Betreff und Empfangszeit –, nicht den Inhalt
der Mails. Das ist kein Versehen, sondern die Konsequenz aus dem, was Outlook per COM herausgibt.

Die Integration spricht COM, also das **klassische** Outlook (siehe unten) – derselbe Weg wie
beim Erstellen des Berichts-Entwurfs. Entwürfe *schreiben* ist unkritisch; vorhandene Mails
*lesen* schränken Sicherheitsrichtlinien dagegen ein. Ist der programmatische Zugriff gesperrt,
liefert das Objektmodell nur noch die Hülle: Betreff und Empfangszeit kommen an, **Body,
Absendername und -adresse bleiben leer** (`PropertyAccessor` ist dann `null`, `DownloadState`
meldet dauerhaft „nur Kopfzeilen“). Typische Auslöser sind die Gruppenrichtlinien unter
`HKCU\Software\Policies\Microsoft\Office\16.0\Outlook\Security`
(`adminsecuritymode = 3`, `promptoomaddressinformationaccess = 0`).

Daran ändert weder ein laufendes klassisches Outlook noch ein Sync, `Display()`, `GetInspector`
oder `Folder.GetTable()` etwas – das ist durchgemessen. Freigeben kann das nur die IT.

Eine Stundenauswertung wäre unter diesen Bedingungen dauerhaft leer. Statt einer Tabelle voller
Nullen zeigt der Chef-Modus deshalb nur, was wirklich ankommt. Die fertige Auswertung der
Stundentabellen liegt in Commit `90f6aa1`, falls der Zugriff je freigegeben wird.
