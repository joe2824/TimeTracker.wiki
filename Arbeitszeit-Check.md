# Arbeitszeit-Check

Standardmäßig aktiv, abschaltbar unter **Einstellungen → Bericht → „Arbeitszeit-Check
anzeigen"**. Die Karte steht im Tab **Bericht** unter der Auswertung und geht **nicht** in die
E-Mail.

Im Mittelpunkt steht § 3 Abs. 1 Satz 2 ArbZG: Ein Tag darf bis zu **10 h** haben, im
**Durchschnitt über 24 Wochen** aber höchstens **8 h werktäglich**. Das ist die Grenze, in die
man hineinläuft, ohne es zu merken – und weil das Fenster **rollt**, steigt der Schnitt nicht
einfach, sondern hat einen Verlauf: alte schwere Tage fallen hinten heraus, während vorne neue
hineinlaufen. Die Karte simuliert diesen Verlauf Tag für Tag und beantwortet drei Fragen:

1. **Wo stehe ich?** Schnitt und Puffer im Fenster, das heute endet.
2. **Wenn es so weitergeht?** Aus den letzten **16 Wochen** — zwei Dritteln des
   Ausgleichszeitraums, umschaltbar auf 4, 8 oder 12 — wird ein Tempo in Stunden je Arbeitstag
   abgeleitet und 26 Wochen weit fortgeschrieben. Bewusst träge: der Umkehrpunkt liegt bei
   normaler Arbeit Monate voraus, es ist also reichlich Zeit gegenzusteuern, und dann wäre ein
   nervöser Maßstab der falsche. Vier Wochen schlagen schon bei zwei zufällig langen Wochen
   aus, und wer diese Warnung zweimal gesehen hat, sieht die dritte nicht mehr an.

   Die Kehrseite: je näher der Bezugszeitraum an die 24 Wochen rückt, desto mehr nähert sich
   das Tempo dem Fensterschnitt selbst an — die Prognose wird flacher und sagt im Grenzfall nur
   noch „so wie bisher bleibt es, wie es ist“. Wer den Verdacht hat, gerade laufe eine heiße
   Phase, schaltet auf **4 Wochen** und sieht den ungeglätteten Stand.
3. **Bis wann kann ich es noch drehen?** Der **Umkehrpunkt**: der späteste Tag, an dem man
   anfangen kann herunterzugehen und trotzdem unter der Grenze bleibt. Gerechnet wird der
   günstigste Fall — bis dahin im aktuellen Tempo, danach gar nichts mehr.

Die Kurve im Diagramm **steigt**, wenn das aktuelle Tempo über dem bisherigen Schnitt liegt:
das rollende Fenster tauscht Woche für Woche ältere, kürzere Tage gegen Tage dieses Tempos.
Bleibt es dabei, endet der Schnitt genau beim aktuellen Tempo. Das steht als Satz unter dem
Diagramm, weil eine steigende Linie sonst wie ein Trend aussieht statt wie eine Folge der
Annahme.

## Wann gewarnt wird

Nicht danach, **ob** die Grenze überschritten ist, sondern danach, **ob es noch umkehrbar
ist**. Ein paar Minuten über acht Stunden sind kein Notfall: das Fenster rollt, und wer kürzer
tritt, holt es wieder ein. Ernst wird es erst, wenn Kürzertreten nicht mehr reicht. Die Stufen
richten sich deshalb nach dem Umkehrpunkt:

| Lage | Anzeige |
|---|---|
| Kein Umkehrpunkt nötig, Kurve bleibt unter 8 h | „Im grünen Bereich“ · neutral |
| Kurve streift die 8 h | „Dicht an der Grenze“ · neutral |
| Umkehrpunkt weiter als eine Woche entfernt | „Umkehrpunkt in etwa X Wochen“ · neutral |
| Umkehrpunkt in **≤ 7 Tagen** | „Gegensteuern in X Tagen“ · **rot** |
| Umkehrpunkt verstrichen | „Nicht mehr aufzuhalten“ · **rot** |
| Schnitt bereits über 8 h | „Grenze bereits gerissen“ · **rot** |

**Farbe heißt Handlungsbedarf** — und sonst nichts, auch bei den Kennzahlen darunter. Solange
der Umkehrpunkt in der Ferne liegt, leuchtet auch ein Schnitt von 8:00 h nicht rot; er ist ja
einzuholen. Wo gewarnt wird, sagt die Zeile darunter zuerst, worauf sich die Warnung stützt:
nebeneinander gelesen wirkten sonst eine rote Warnung und ein „gesetzlich unkritisch“ wie ein
Widerspruch.

Fristen stehen auf **Wochen gerundet und mit „etwa“**. Nahe der Schwelle nähert sich die Kurve
fast tangential; ein Tempounterschied von einer Viertelstunde verschiebt den Tag um Wochen.
Aus demselben Grund gilt eine Toleranz von drei Minuten je Werktag.

„Höchstens X h je Arbeitstag“ ist ein **Tempo**, keine Tagesration: der Wert wird über Fenster
ab vier Wochen Vorlauf bestimmt. In den ersten vier Wochen kann der Schnitt die Grenze deshalb
streifen, obwohl man sich daran hält — diese Fenster sind von bereits gearbeiteten Stunden
bestimmt. Über sechzig zufällig erzeugte Halbjahre gemessen lag die größte Überschreitung bei
elf Minuten; ein Test deckelt sie bei einer Viertelstunde.

## Zwei Lesarten

Gerechnet wird **8 h × Werktage**, und Werktage sind nach dem Gesetz **Mo–Sa**. 24 Wochen
ergeben so 144 Werktage = 1152 h Budget; bei 7,5 h an fünf Tagen kommen davon rund 900 h
zusammen. Die gesetzliche Grenze ist damit für eine normale Fünf-Tage-Woche **praktisch
unerreichbar** – man müsste ein halbes Jahr lang 48 h/Woche arbeiten.

Deshalb zeigt die Karte beides:

- **gesetzlich (Mo–Sa)** – die Rechtslage, meist weit im Grünen.
- **streng (nur deine Arbeitstage)** – 120 statt 144 Werktage. Keine Gesetzeslage, sondern der
  **Frühwarnwert**; nur diese Zahl warnt früh genug, um noch etwas ändern zu können. Die
  Empfehlung beruht auf ihr und sagt das auch.

## Hinweis beim Tracking

Getrennt schaltbar unter **Einstellungen → Bericht → „Hinweis beim Tracking"** (standardmäßig
an). Oben auf der Tracking-Seite erscheint dann **eine** Zeile, die in den Tab „Bericht“
führt und dort direkt zur Karte scrollt – aber nur, wenn tatsächlich etwas zu tun ist, also
wenn der Umkehrpunkt in Reichweite ist. Alles davor bleibt der Karte vorbehalten: eine Dauerwarnung
auf der meistgesehenen Seite liest nach einer Woche niemand mehr, und dann fällt auch die
nicht mehr auf, die etwas will.

Zwei weitere Bedingungen, damit der Hinweis nicht lügt: Er wartet, bis **alle zwölf Monate
geladen** sind (währenddessen sähe er nur den laufenden Monat und meldete Vielarbeitern
zuverlässig einen Fehlalarm), und er verlangt **mindestens acht Wochen** Erfassung. Die Karte
darf über eine kürzere Basis rechnen, weil sie sie ausweist und weil man sie aufsucht — ein
Hinweis, der von selbst erscheint, darf das nicht.

## Was sonst geprüft wird

Unter der Prognose stehen die Tagesregeln: **> 10 h** (§ 3, die eine Grenze, die sich *nicht*
über den Durchschnitt ausgleichen lässt), **Ruhezeit unter 11 h** zwischen Feierabend und
nächstem Beginn (§ 5) und **Sonntagsarbeit** (§ 9). Ein Klick auf den Tag springt in die
Einträge.

## Grenzen

- Erfasst werden **Projektzeiten, keine Stempelzeiten**. Das Ergebnis ist eine Annahme, kein
  Nachweis, und kein Rechtsrat – maßgeblich bleibt die Zeiterfassung des Arbeitgebers.
- **Ruhepausen (§ 4)** werden nur geprüft, wenn der [automatische
  Pausenabzug](Pausen-und-Regeln) **abgeschaltet** ist. Ist er an, rechnet die App wie
  LOGA und zieht die Pause ohnehin ab; ein Timer, der über die Mittagspause durchläuft, dürfte
  dann keinen Verstoß auslösen. LOGAs Spalte „Verstoß Ruhepause" speist sich aus echten
  Stempeln und lässt sich in diesem Modus **nicht** vorhersagen.
- **Feiertage** kennt die App nicht. Ein gebuchter Feiertag ist eine Ganztags-Abwesenheit und
  fällt damit aus der Rechnung; an einem *ungebuchten* Feiertag gearbeitete Zeit erkennt der
  Check nicht als § 9-Fall.
- **Abwesenheiten** fallen aus dem Nenner, nicht nur aus dem Zähler – ein Urlaubstag bringt kein
  Acht-Stunden-Budget mit. Sonst ließe sich der Ausgleich schlicht erurlauben.
- Reicht die Erfassung keine 24 Wochen zurück, weist die Karte das aus und rechnet über den
  tatsächlich abgedeckten Zeitraum. Künftiger Urlaub ist nicht bekannt und wird als „keiner"
  angenommen – die vorsichtige Seite.
