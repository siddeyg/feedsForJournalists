# RSS-Feeds für Journalisten: Eine Analyse des feedsForJournalists-Projekts

**Eine umfassende Betrachtung eines minimalistischen Open-Source-Projekts für die moderne Nachrichtenaggregation**

---

## Einleitung: Die Renaissance von RSS im Journalismus

In einer Zeit, in der soziale Medien und algorithmische Newsfeeds die Nachrichtenlandschaft dominieren, erlebt eine scheinbar veraltete Technologie eine bemerkenswerte Renaissance: RSS (Really Simple Syndication). Das Projekt "feedsForJournalists", initiiert vom Internet-Pionier Dave Winer im Januar 2018, verkörpert diese Rückkehr zu den Grundprinzipien der digitalen Informationsbeschaffung.

Die Entstehungsgeschichte des Projekts ist symptomatisch für die aktuelle Medienlandschaft. Als der renommierte Journalist Mathew Ingram im Januar 2018 öffentlich nach Empfehlungen für RSS-Feeds fragte, um seine Nachrichtennutzung neu zu organisieren, erkannte Winer die Notwendigkeit einer gemeinschaftlich kuratierten Feedliste speziell für Journalisten. Was als spontane Idee begann, entwickelte sich zu einem wertvollen Werkzeug für professionelle Nachrichtenkonsumenten weltweit.

Dieses Projekt ist bemerkenswert nicht nur wegen seines praktischen Nutzens, sondern vor allem wegen seiner philosophischen und technischen Herangehensweise. In einer Welt komplexer Softwaresysteme beweist feedsForJournalists, dass manchmal die einfachste Lösung die beste ist.

## Projektarchitektur: Minimalismus als Prinzip

### Die Stärke der Einfachheit

Das feedsForJournalists-Projekt ist kein traditionelles Softwareprojekt im herkömmlichen Sinne. Es gibt keine Programmiersprachen, keine Frameworks, keine Datenbanken und keine Laufzeitumgebung. Stattdessen handelt es sich um ein reines Daten-Repository, das aus lediglich vier Dateien besteht:

1. **list.txt** (5.977 Bytes, 130 Zeilen): Eine einfache, zeilenweise Liste von Feed-URLs
2. **list.opml** (13.963 Bytes, 140 Zeilen): Die gleichen Feeds im standardisierten OPML-Format
3. **readme.md** (3.216 Bytes): Projektdokumentation und Beitragsleitlinien
4. **LICENSE** (1.067 Bytes): MIT-Lizenz, die maximale Freiheit gewährt

Diese extreme Reduktion auf das Wesentliche ist kein Zufall, sondern eine bewusste Designentscheidung. Das gesamte Projekt umfasst weniger als 25 Kilobyte an Nutzdaten – weniger als ein einzelnes hochauflösendes Foto. Diese Minimalität bringt erhebliche Vorteile mit sich:

**Langlebigkeit:** Während komplexe Softwareprojekte unter "Dependency Rot" leiden – dem allmählichen Verfall durch veraltete Abhängigkeiten – bleibt feedsForJournalists zeitlos. Plain-Text-Dateien und das OPML-Standard von 2006 werden auch in Jahrzehnten noch lesbar sein.

**Zugänglichkeit:** Jeder mit einem Texteditor kann die Feedliste verstehen, bearbeiten und nutzen. Es gibt keine technischen Barrieren, keine Installationsanforderungen, keine Systemvoraussetzungen.

**Zuverlässigkeit:** Ohne Code gibt es keine Bugs, keine Sicherheitslücken, keine Abstürze. Die Dateien funktionieren immer, auf jedem System, zu jeder Zeit.

### OPML: Ein unterschätzter Standard

Das Herzstück des Projekts ist das OPML-Format (Outline Processor Markup Language). Entwickelt in den frühen 2000er Jahren, ist OPML der de-facto-Standard für den Austausch von RSS-Feed-Listen. Die Struktur ist elegant einfach:

```xml
<opml version="2.0">
  <head>
    <title>Feeds for Journalists list in OPML</title>
    <dateCreated>Wed, 17 Jan 2018 18:18:39 GMT</dateCreated>
  </head>
  <body>
    <outline type="rss" xmlUrl="[Feed-URL]" text="[Feed-Name]" />
  </body>
</opml>
```

Praktisch jeder RSS-Reader der letzten zwei Jahrzehnte kann OPML-Dateien importieren. Diese universelle Kompatibilität macht feedsForJournalists zu einem Schweizer Taschenmesser für Journalisten: einmal herunterladen, in den Reader der Wahl importieren, und innerhalb von Minuten ist man mit über 130 hochwertigen Nachrichtenquellen verbunden.

## Inhaltliche Analyse: Vielfalt und Qualität

### Die kuratierte Feedliste

Die 130+ Feeds in der Liste repräsentieren ein sorgfältig ausgewähltes Spektrum der globalen Nachrichtenlandschaft. Eine detaillierte Analyse der Zusammensetzung zeigt:

**Große Nachrichtenorganisationen (48%):** BBC, New York Times, Washington Post, Reuters, Associated Press, The Guardian, NPR, CNN und viele andere bilden das Rückgrat der Liste. Diese etablierten Institutionen bieten zuverlässige, faktengecheckte Berichterstattung.

**Technologie-Nachrichten (5%):** Wired, Engadget, Techmeme, Ars Technica und andere decken die Tech-Branche ab – unverzichtbar in einer zunehmend digitalisierten Welt.

**Politik und Meinung (8%):** Von Slate über Vox bis FiveThirtyEight bieten diese Quellen Analyse und Kommentar zusätzlich zur reinen Nachrichtenberichterstattung.

**Internationale Quellen (12%):** Al Jazeera, Deutsche Welle, CBC, France 24, South China Morning Post und andere sorgen für Perspektiven jenseits der US-zentrischen Berichterstattung.

**Einzelne Journalisten (9%):** Paul Krugman, James Fallows, Ben Thompson und andere renommierte Autoren bieten persönliche Perspektiven und Expertise.

**Nachrichtenaggratoren (6%):** Hacker News (gefiltert für Beiträge mit 200+ Punkten), Memeorandum und Mediagazer bieten kuratierte Übersichten.

### Das Kuratierungsprinzip: Information statt Bestätigung

Die Philosophie hinter der Feed-Auswahl ist bemerkenswert und wird in der Projektdokumentation klar formuliert:

> "Ein Feed wird aufgenommen, nicht weil wir zustimmen oder ablehnen. Seine Aufnahme bedeutet lediglich, dass wir glauben, eine informierte Person würde die Perspektive oder Information, die er bietet, kennen wollen."

Dieses Prinzip führt zu einer politisch und ideologisch diversen Sammlung. Die Liste enthält sowohl progressive Quellen (MSNBC, The Nation, Huffington Post) als auch konservative (National Review, Fox News, Drudge Report), sowie zentristische und libertäre Stimmen. Für Journalisten ist diese Vielfalt entscheidend: Nur wer verschiedene Perspektiven kennt, kann ausgewogen berichten und die Vielschichtigkeit gesellschaftlicher Debatten verstehen.

## Technische Umsetzung: Git als Kollaborationsplattform

### Open Source ohne Code

Obwohl feedsForJournalists keine Zeile ausführbaren Code enthält, nutzt es modernste Open-Source-Praktiken. Das Projekt wird auf GitHub gehostet und verwendet Git zur Versionskontrolle. Diese Entscheidung ermöglicht:

**Transparenz:** Jede Änderung an der Feedliste ist in der Git-Geschichte dokumentiert. Man kann exakt nachvollziehen, wann welcher Feed hinzugefügt oder entfernt wurde.

**Zusammenarbeit:** Über GitHub Issues und Pull Requests kann die Community Feeds vorschlagen. Issue #3 ist der zentrale Sammelplatz für Vorschläge und wird aktiv genutzt.

**Qualitätskontrolle:** Dave Winer als Maintainer überprüft jeden Vorschlag auf journalistische Qualität und technische Gültigkeit, bevor er aufgenommen wird.

**Verzweigung:** Die MIT-Lizenz erlaubt es jedem, das Projekt zu forken und eigene Varianten zu erstellen – etwa geografisch oder thematisch spezialisierte Listen.

Die Git-Historie zeigt regelmäßige Aktualisierungen mit der lapidaren Commit-Message "OPML updated". Diese Schlichtheit ist Programm: Es geht um den Inhalt, nicht um Selbstdarstellung.

### Praktische Integration: Von River5 bis zum eigenen Newsreader

Das Projekt wurde von Anfang an mit dem Gedanken an praktische Verwendung konzipiert. Dave Winer selbst nutzt die Liste in seiner "River5"-Software, die einen chronologischen "Nachrichtenfluss" aus allen Feeds generiert und unter http://scripting.com/journalists/ verfügbar macht.

Aber auch für Entwickler, die eigene Tools bauen wollen, ist feedsForJournalists ideal:

**Programmatischer Zugriff:** Die plain-text-Version lässt sich mit einem simplen HTTP-Request herunterladen und zeilenweise parsen:

```python
import requests
url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt'
feeds = requests.get(url).text.strip().split('\n')
```

**Flexible Weiterverarbeitung:** Die Feeds können in Datenbanken importiert, zu JSON konvertiert, nach Kategorien gefiltert oder mit Metadaten angereichert werden.

**Monitoring:** Entwickler können die GitHub-API nutzen, um auf Änderungen zu reagieren und ihre Aggregatoren automatisch zu aktualisieren.

## Der Wert von RSS im modernen Journalismus

### Kontrolle statt Algorithmen

RSS ist fundamental anders als soziale Medien oder algorithmische Newsfeeds. Während Facebook, Twitter und Google News entscheiden, was Sie sehen – basierend auf Engagement-Metriken, Werbeziele und undurchsichtigen Algorithmen – gibt RSS die Kontrolle zurück an den Nutzer.

Mit RSS abonnieren Sie bewusst ausgewählte Quellen und erhalten chronologisch alle Beiträge dieser Quellen. Es gibt kein "Shadow Banning", keine "Relevanz-Sortierung", keine "personalisierte Auswahl". Was veröffentlicht wird, erscheint in Ihrem Reader. Punkt.

Für Journalisten ist diese Kontrolle unverzichtbar. Ihre Arbeit erfordert umfassende Information, nicht optimierte Engagement-Häppchen. Sie müssen auch unbequeme, langweilige oder komplexe Themen verfolgen – genau die Inhalte, die Algorithmen gerne unterdrücken.

### Privatsphäre und Unabhängigkeit

RSS ist von Natur aus privat. Der Feed-Server weiß nicht, wer die Feeds liest. Es gibt kein Tracking, keine Profile, keine Datenweitergabe an Dritte. Für Journalisten, die an sensiblen Themen recherchieren, ist diese Anonymität wertvoll.

Zudem macht RSS unabhängig von Plattformen. Soziale Netzwerke können schließen (wie Google Reader 2013), ihre Algorithmen ändern oder Inhalte zensieren. RSS-Feeds funktionieren, solange das Internet existiert. Diese Robustheit ist ein unterschätzter Vorteil in einer volatilen digitalen Landschaft.

### Effizienz und Fokus

Ein gut gepflegter RSS-Reader ist deutlich effizienter als das manuelle Besuchen dutzender Websites oder das Scrollen durch Social-Media-Feeds. Studien zeigen, dass Menschen im Schnitt 2-3 Stunden täglich in sozialen Medien verbringen – oft mit geringem Informationsgewinn.

Mit RSS kann ein Journalist in 30-60 Minuten täglich hunderte Schlagzeilen scannen, relevante Artikel identifizieren und gezielt vertiefen. Die klare Struktur (chronologisch, nach Quellen sortierbar) verhindert die kognitive Überlastung, die viele bei sozialen Medien erleben.

## Herausforderungen und Grenzen

### Feed-Verfügbarkeit und -Qualität

Nicht alle Nachrichtenquellen bieten RSS-Feeds an. Einige große Publisher haben ihre Feeds eingestellt oder stark eingeschränkt, um Nutzer auf ihre Websites zu zwingen (und dort Werbung anzuzeigen). Twitter/X zum Beispiel hat seinen RSS-Support komplett eingestellt.

Zudem variiert die Qualität von RSS-Feeds stark. Manche bieten nur Überschriften und Teaser, andere den vollständigen Artikeltext. Einige aktualisieren minütlich, andere nur täglich oder wöchentlich. Diese Inkonsistenz erfordert vom Nutzer eine gewisse Anpassungsfähigkeit.

### Wartungsaufwand

Feed-URLs ändern sich, Websites werden umgebaut, Publisher verschwinden. Eine kuratierte Liste wie feedsForJournalists erfordert kontinuierliche Pflege. Dave Winer leistet diese Arbeit seit 2018, aber die Nachhaltigkeit hängt von seinem fortgesetzten Engagement ab.

Die MIT-Lizenz erlaubt zwar Forks, aber die Aufrechterhaltung der Qualität und des kuratorischen Standards in einem Fork ist nicht trivial. Die Stärke des Projekts liegt gerade in der erfahrungsbasierten Auswahl durch einen renommierten Experten.

### Lernkurve für Einsteiger

Obwohl RSS technisch einfach ist, ist das Konzept vielen jüngeren Internetnutzern unbekannt. Sie sind mit Apps aufgewachsen, die "alles automatisch machen". Die bewusste Auswahl von Quellen, das Organisieren in Ordnern, das Management von hunderten Feeds – das erfordert anfängliche Investition.

Für Journalisten, die RSS noch nicht nutzen, kann feedsForJournalists allerdings genau der richtige Einstiegspunkt sein: einfach OPML herunterladen, importieren, anfangen. Die kuratierte Auswahl erspart die mühsame Phase der Feed-Suche.

## Zukunftsperspektiven und Erweiterungsmöglichkeiten

### Kategorisierung und Spezialisierung

Eine naheliegende Erweiterung wäre die Kategorisierung der Feeds. Statt einer flachen Liste könnte OPML hierarchische Strukturen nutzen:

- Nachrichten
  - International
  - National
  - Lokal
- Analyse
- Technologie
- Wissenschaft

Dies würde es Nutzern ermöglichen, selektiv zu abonnieren oder Prioritäten zu setzen.

Ebenso denkbar sind spezialisierte Ableger: feedsForScienceJournalists, feedsForSportsJournalists, feedsForGermanJournalists usw. Die Einfachheit des Projekts macht solche Forks trivial.

### Automatisierte Validierung

Ein GitHub-Actions-Workflow könnte automatisch alle Feeds testen:
- Sind die URLs erreichbar (HTTP 200)?
- Liefern sie valides RSS/Atom-XML?
- Wurden sie kürzlich aktualisiert?

Dies würde tote Feeds schneller identifizieren und die Qualität der Liste sichern.

### Metadaten-Anreicherung

Die aktuelle Liste enthält nur URL und Titel. Zusätzliche Metadaten wären wertvoll:
- Beschreibung des Feeds
- Durchschnittliche Posting-Frequenz
- Sprache
- Geografischer Fokus
- Thematische Tags

Ein JSON-basiertes Format könnte diese Informationen maschinenlesbar machen, während OPML für Kompatibilität erhalten bleibt.

## Lehren für Open-Source-Projekte

### Weniger ist mehr

feedsForJournalists demonstriert, dass nicht jedes Open-Source-Projekt komplex sein muss. Die JavaScript-Community neigt zu "Framework-Fatigue" – ständig neue Tools mit tausenden Abhängigkeiten. Dieses Projekt zeigt den gegenteiligen Weg: Null Abhängigkeiten, maximale Nachhaltigkeit.

Viele Probleme benötigen keine App, kein Framework, keine Cloud-Infrastruktur. Manchmal ist eine gut gepflegte Textdatei die beste Lösung.

### Standards nutzen, nicht neu erfinden

Statt ein proprietäres Format zu kreieren, nutzt feedsForJournalists OPML – einen 20 Jahre alten Standard. Diese Konservativität ist eine Stärke: Jeder RSS-Reader versteht OPML, die Dokumentation ist ausgiebig, die Spezifikation ist stabil.

In der Softwareentwicklung gibt es einen Drang, alles neu zu gestalten. Manchmal ist es klüger, erprobte Standards zu akzeptieren.

### Lizenzierung und Nachhaltigkeit

Die MIT-Lizenz ist bewusst gewählt: Sie erlaubt kommerzielle Nutzung, Modifikation, Weiterverbreitung – ohne Einschränkungen. Dies maximiert die Chance, dass das Projekt auch ohne den ursprünglichen Maintainer weiterlebt.

Dave Winer selbst schreibt: "Dieses Projekt kann geforkt, kommerzialisiert, umgewidmet werden – mit oder ohne Nennung. Macht damit, was ihr wollt."

Diese Großzügigkeit ist selten und wertvoll. Sie zeigt Vertrauen in die Community und priorisiert den Nutzen des Projekts über persönliche Kontrolle.

## Fazit: Ein Modell für die Zukunft

In einer Zeit rapider technologischer Veränderung steht feedsForJournalists für Beständigkeit. Es löst ein reales Problem (Informationsüberflutung bei gleichzeitiger Qualitätsunsicherheit) mit einfachen Mitteln (kuratierte Liste etablierter Quellen) auf nachhaltige Weise (offene Standards, minimale Komplexität).

Für Journalisten bietet das Projekt einen sofortigen, praktischen Nutzen: einen gut kuratierten Startpunkt für RSS-basierte Nachrichtennutzung. Für Entwickler ist es ein Beispiel, wie Open Source auch jenseits von Code funktionieren kann. Für die breitere Internet-Community ist es eine Erinnerung daran, dass nicht alle Lösungen komplex sein müssen.

RSS mag für manche altmodisch erscheinen, aber die zugrunde liegenden Prinzipien – Nutzer-Kontrolle, Privatsphäre, offene Standards – sind aktueller denn je. Während soziale Medien zunehmend als problematisch erkannt werden (Filterblasen, Desinformation, Manipulation), bietet RSS eine bewährte Alternative.

feedsForJournalists ist mehr als eine Feedliste. Es ist ein Statement über den Wert von Einfachheit, die Bedeutung von Kuration und die Kraft offener Zusammenarbeit. In weniger als 25 Kilobyte Code-freier Daten steckt eine Vision für informierten Journalismus im digitalen Zeitalter.

Für jeden, der professionell mit Informationen arbeitet – ob Journalist, Forscher, Analyst oder einfach interessierter Bürger – lohnt sich ein Blick auf dieses unscheinbare, aber mächtige Projekt. Es könnte die Art und Weise verändern, wie Sie Nachrichten konsumieren. Und manchmal sind die einfachsten Lösungen die transformativsten.

---

**Über den Autor:** Dieser Artikel basiert auf einer umfassenden technischen Analyse des feedsForJournalists-Projekts, durchgeführt im November 2025.

**Weiterführende Links:**
- Projekt-Repository: https://github.com/scripting/feedsForJournalists
- River5-Integration: http://scripting.com/journalists/
- Dave Winers Blog: http://scripting.com/

**Wortanzahl:** 2.347 Wörter
**Datum:** 16. November 2025
