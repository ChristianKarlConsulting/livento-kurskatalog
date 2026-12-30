# Livento Kurskatalog — Handbuch & Einrichtung

Komplette Anleitung zum WordPress-Plugin **Livento Kurskatalog**: was es kann, wie man es installiert und wie man jede Funktion einstellt. Dieselben Schritt-für-Schritt-Hilfen findest du auch direkt im WordPress-Backend unter **Livento Katalog → Anleitung**.

> **Kurzfassung:** Plugin installieren → anon-Key eintragen → Permalinks speichern → Seiten mit den passenden Shortcodes anlegen. Fertig.

---

## 1. Was das Plugin macht

Das Plugin rendert Inhalte aus **Campus Connect** (und plugin-eigene Inhalte) **nativ in WordPress** — als echtes, indexierbares HTML auf `livento-bildung.de`:

| Bereich | Quelle | Shortcode |
|---|---|---|
| Kurskatalog + Kurs-Detailseiten | Campus Connect (live) | `[livento_kurse]` |
| Themen-Kacheln | Campus Connect (live) | `[livento_themen]` |
| Suchfeld | — | `[livento_kurse_suche]` |
| Kursberater (geführt) | Campus Connect + Plugin | `[livento_kurse_berater]` |
| **Förderprogramme + Detailseiten** | **Plugin (selbst gepflegt)** | `[livento_foerderungen]` |
| **Förderberater (geführt)** | **Plugin (selbst gepflegt)** | `[livento_foerder_berater]` |
| Dozentinnen und Dozenten | Campus Connect (live) | `[livento_dozenten]` |

Kurse/Themen kommen **automatisch live** aus Campus Connect (mit Cache). Förderprogramme pflegst du **selbst im Plugin** (sie ersetzen die früheren WP-Beiträge).

---

## 2. Installation & Updates

### Erstinstallation
1. WordPress → **Plugins → Installieren → Plugin hochladen** → `livento-kurskatalog.zip` wählen → **Installieren** → **Aktivieren**.

### Updates (automatisch)
Das Plugin meldet neue Versionen selbst (GitHub-Releases). Du aktualisierst es wie jedes andere Plugin:
- **Dashboard → Aktualisierungen → Erneut prüfen** → beim Livento Kurskatalog auf **Aktualisieren**.

> Nach jedem Update, das neue **URL-Muster** mitbringt (neue Detailseiten o. Ä.), einmal **Einstellungen → Permalinks → Speichern** klicken. Schadet nie, dauert 2 Sekunden.

---

## 3. Erste Einrichtung (Pflicht)

### a) anon-Key eintragen
Damit das Plugin Kurse aus Campus Connect lesen darf:
1. **Livento Katalog → Einstellungen**.
2. Im Feld **anon-Key** den öffentlichen Supabase-Schlüssel einfügen → **Speichern**. Ab Plugin v1.57.0 ist das der **Publishable Key** (`sb_publishable_…`, Supabase → Project Settings → API Keys); der bisherige anon-Key (`eyJ…`) funktioniert, bis Supabase die Legacy-Schlüssel abschaltet. **Nie** den Secret Key (`sb_secret_…`) eintragen — das Plugin weist ihn ab.
3. Kontrolle: **Livento Katalog → Übersicht** zeigt „anon-Key konfiguriert ✅" und eine Kurszahl > 0.

### b) Permalinks einmal speichern
**Einstellungen → Permalinks → Änderungen speichern** (ohne etwas zu ändern). Das aktiviert die schönen Detail-URLs (`/kurse/<slug>/`, `/foerdermoeglichkeiten/<slug>/`).

---

## 4. Seitenstruktur — welche Seite braucht welchen Shortcode

Lege je eine WordPress-**Seite** an und setze den jeweiligen Shortcode in den Inhalt:

| Seite (empfohlener Slug) | Inhalt (Shortcode) | Zweck |
|---|---|---|
| `/kurse/` | `[livento_kurse]` | Kurskatalog mit Filter + Kurs-Detailseiten |
| `/selbstlernkurse/` | `[livento_tarife]` | Tarif-Landingpage (3 Preis-Karten + Angebotsrechner) |
| `/selbstlernkurse/pflicht-ticket/` | `[livento_tarif family="pflichtticket"]` | Tarif-Detailseite (Varianten + Kursliste) |
| `/selbstlernkurse/komplett-ticket/` | `[livento_tarif family="komplettticket"]` | dito |
| `/selbstlernkurse/rollen-ticket/` | `[livento_tarif family="rollenticket"]` | dito |
| `/foerdermoeglichkeiten/` | `[livento_foerderungen]` | Förderprogramme + Detailseiten |
| z. B. `/kursberatung/` | `[livento_kurse_berater]` | Kursberater |
| z. B. `/foerderberatung/` | `[livento_foerder_berater]` | Förderberater |
| z. B. `/dozenten/` | `[livento_dozenten]` | Dozentenübersicht (Slug frei wählbar) |
| Startseite o. Ä. | `[livento_themen]`, `[livento_kurse_suche]` | Einstiege |

> **Wichtig:** Der Seiten-Slug muss zur jeweiligen Basis passen. Katalog = `kurse`, Förderungen = `foerdermoeglichkeiten`. Die Detailseiten (`/kurse/<slug>/`, `/foerdermoeglichkeiten/<slug>/`) entstehen automatisch unter dieser Seite.

### Dein Seitenintro auf den Detailseiten (ab 1.72.0)

**Auf den Detailseiten blendet das Plugin das Intro der Übersichtsseite aus.** Fehlt dir
auf `/kurse/<slug>/` plötzlich dein Seitenintro, ist das kein Fehler, sondern dieses
Verhalten.

Der Grund: Die Detailseiten entstehen unter **derselben** WordPress-Seite. Alles, was du
dort in den Inhalt setzt, erscheint also auch auf jeder Detailseite — ein `<h1>` im Intro
damit ein zweites Mal, neben dem Kurstitel. Am 24.11.2026 war das auf 56 Kurs- und 25
Förder-Detailseiten so. Zwei H1 auf einer Seite sind ein SEO-Fehler, und Intro-Text, der
nur zur Übersicht passt, schiebt den eigentlichen Kurs nach unten.

- **Auf der Übersichtsseite ändert sich nichts.** Dort ist das Intro richtig.
- Erkannt wird das Intro an der CSS-Klasse am `<section>`: **`lv-intro`** (auf `/kurse/`)
  oder **`lv-ahero`** (auf `/foerdermoeglichkeiten/`). Baust du ein eigenes Intro, das auf
  Detailseiten verschwinden soll, gib seinem `<section>` eine dieser beiden Klassen.
- **Soll dein Intro auf den Detailseiten bleiben?** Dann nimm die Klasse vom `<section>`
  weg — und mach aus dem `<h1>` darin ein `<h2>` oder einen Absatz. Sonst stehen wieder
  zwei H1 auf der Seite.
- Findet sich das Muster nicht, bleibt die Seite unverändert — es geht nichts kaputt.

---

---

## 5. Shortcode-Referenz

### `[livento_kurse]` — Kurskatalog
| Attribut | Beschreibung |
|---|---|
| `limit` | Anzahl Karten (0 = alle). >0 = kuratierter Block ohne Filterleiste. |
| `sort` | `next_start` (Standard), `newest`, `popular`, `rating`, `most_booked`, `price_asc`, `price_desc`. |
| `filters` | Filterleiste erzwingen: `yes`/`no` (Standard: an, außer bei gesetztem `limit`). |
| `topics` | Auf Themen vorfiltern: Komma-Liste von Themen-Slugs (z. B. `leitung-management,demenz`). |
| `audience` | Auf Zielgruppen vorfiltern: Komma-Liste von Zielgruppen-Slugs (z. B. `fuehrungskraefte,praxisanleitende`). |

Beispiele:
```
[livento_kurse]                                   ← voller Katalog mit Filter
[livento_kurse limit="6"]                         ← 6 Kurse als Block
[livento_kurse limit="6" topics="leitung-management"]
[livento_kurse topics="demenz,palliative-care"]   ← nur diese Themen (ODER)
[livento_kurse audience="fuehrungskraefte"]       ← nur Kurse für Führungskräfte
[livento_kurse topics="demenz" audience="pflegehilfskraefte"]
```

> `topics` und `audience` lassen sich kombinieren. Die jeweiligen Slugs stehen live unter **Livento Katalog → Filter & Slugs**. Zielgruppen-Slugs sind u. a. `pflegefachkraefte`, `pflegehilfskraefte`, `fuehrungskraefte`, `praxisanleitende`, `betreuungskraefte_43b_53b`, `quereinsteigende`, `angehoerige`.

### `[livento_themen]` — Themen-Kacheln
`limit`, `sort` (`count`/`alpha`), `counts` (`yes`/`no`), `all` (Alle-Themen-Kachel), `min` (Themen mit < N Kursen ausblenden).

### `[livento_kurse_suche]` — Suchfeld
`placeholder`, `button`, `title`. Springt zur Katalogseite `/kurse/?q=<begriff>`.

### `[livento_foerderungen]` — Förderprogramme
`audience` (`privat`/`unternehmen`), `region` (Region-Slug), `filter` (`yes`/`no`).

### `[livento_kurse_berater]` — Kursberater
`title`, `intro`, `starttermin` (`yes`/`no`), `form` (`yes`/`no`), `result_limit`.

### `[livento_foerder_berater]` — Förderberater
`title`, `intro`, `form` (`yes`/`no`).

### `[livento_dozenten]` — Dozentenübersicht
Keine Attribute. Rendert alle in Campus Connect freigegebenen Profile als Raster: rundes Portrait, Name, Funktionsbezeichnung, Qualifikations-Stichworte und eine Kurzvorstellung, deren Rest sich aufklappt.

**Der Slug ist frei wählbar** — anders als beim Katalog gibt es keine Basis-Konstante, keine Rewrite-Regel und keine Detailseiten je Dozent. Setze den Shortcode auf die Seite, die du möchtest.

**Status und Freigaben siehst du im Plugin unter *Livento Katalog → Dozenten*** — dort steht, wie viele Profile freigegeben sind, wer davon ein Foto hat und welche Bedingungen ein Profil erfüllen muss.

**Wer erscheint, entscheidet Campus Connect.** Ein Profil ist nur sichtbar, wenn die Dozentin oder der Dozent im Portal eingewilligt **und** die Institutsleitung freigegeben hat. Das Plugin filtert nichts nach — es zeigt genau das, was die View `public_instructors` herausgibt. Ist noch niemand freigegeben, gibt der Shortcode **nichts** aus (kein Platzhalter, keine Fehlermeldung).

Profile **ohne Foto** erscheinen trotzdem — in einer eigenen Textdarstellung mit farbiger Kante statt als Karte mit leerem Bildbereich.

**Verlinkung von den Kursseiten:** Auf jeder Kursdetailseite steht automatisch der Abschnitt „Wer dich unterrichtet". Darunter erscheint der Link „Alle Dozentinnen und Dozenten" — aber nur, wenn unter *Livento Katalog → Einstellungen → Dozentenseite* die URL hinterlegt ist. Ist das Feld leer, wird ohne Link gerendert; ein toter Link entsteht nie.

### Kursdetailseite: Ablauf, Abschluss, Ansprechpartner (ab 1.62.0)

Jede Kursdetailseite zeigt automatisch drei weitere Abschnitte. Gepflegt wird nichts davon im Plugin. Ausnahme ist der Ansprechpartner.

- **So läuft es ab:** 3–4 Schritte je Angebotsart. Selbstlernkurs: buchen, Zugang per E-Mail, lernen im eigenen Tempo, Zertifikat. Termin-Kurs: Platz sichern, Bestätigung per E-Mail, Teilnahme je Format, Abschluss. Anfragekurs: anfragen, wir melden uns, Abschluss. Der letzte Schritt erscheint nur, wenn in Campus Connect ein Abschluss gepflegt ist. Bei Kursen mit Bildungsgutschein entfällt der Abschnitt, dort erklärt „Förderung mit Bildungsgutschein“ den Weg.
- **Dein Abschluss:** Nur bei Kursen mit Zertifikat. Er zeigt den Zertifikatstitel, die Prüfung und die RbP-Punkte aus Campus Connect, dazu den Hinweis auf die Echtheitsprüfung per Prüfnummer mit Link zu „Zertifikat prüfen“.
- **Fachbeiträge zum Thema (ab 1.64.0):** bis zu drei Blogbeiträge, die dem Kurs zugeordnet sind, die neuesten zuerst. Zugeordnet wird beim Beitrag, siehe unten.
- **Fragen zum Kurs?:** Karte mit Foto, Name, Antwortzeit, Telefon und E-Mail. Einstellen unter *Livento Katalog → Einstellungen → Ansprechpartner (Kursdetailseiten)*. Ohne Name heißt die Karte „Deine Kursberatung“ und spricht in der Wir-Form, mit Name in der Ich-Form. Die Antwortzeit steht auch im Ablauf der Anfragekurse. Das Foto ist eine Bild-URL, zum Beispiel das Profilfoto aus Campus Connect.

### Blogbeiträge mit Kursen verknüpfen (ab 1.64.0)

Im Beitrags-Editor steht rechts die Box **„Passende Kurse (Livento)“**. Dort hakst du die passenden Kurse an. Für Themen ohne einzelnen öffentlichen Kurs wählst du einen Bereich des CampusTickets, etwa „CampusTicket: Behandlungspflege & Prophylaxen“. Das Filterfeld darüber durchsucht die Liste.

- **Unter dem Beitrag** erscheint der Kasten „Passende Weiterbildungen“. Er zeigt die Kurse mit Angebotsart, nächstem Start und Preis. Ein CampusTicket-Bereich zeigt die Zahl seiner Online-Kurse, und sein Link öffnet auf der Ticketseite genau diesen Bereich.
- **Auf der Kursdetailseite** erscheint der Beitrag unter „Fachbeiträge zum Thema“, mit höchstens drei Beiträgen, die neuesten zuerst.
- Die Zuordnung hängt am **Kurstitel**, nicht am einzelnen Termin. Ein neuer Durchgang mit gleichem Titel übernimmt sie also automatisch. Ist ein Kurs gerade nicht im Katalog, fällt er aus dem Kasten heraus. Die Zuordnung bleibt aber gespeichert und ist in der Box als „derzeit nicht im Katalog“ markiert.
- Mit 1.64.0 kam eine bestätigte Erstzuordnung für 48 Beiträge. Sie wird einmal übernommen, und zwar nur bei Beiträgen, die noch keine eigene Zuordnung haben.

### Formvergleich „Welche Form passt zu dir?“ (ab 1.66.0)

Gibt es ein Thema in mehreren Formen, etwa als Tageskurs, Abendkurs und Selbstlernkurs, zeigt die Kursdetailseite nach „Dein Abschluss“ einen Vergleich. Jede Form steht als Karte mit Angebotsart, Format und Zeitmodell, dazu Umfang, Start, Preis und Abschluss. Die eigene Seite ist mit „Du bist hier“ markiert, die anderen Karten verlinken auf ihre Detailseite.

- **Welche Kurse zusammengehören**, steht unter *Livento Katalog → Einstellungen → Formvarianten (Kursdetailseiten)*. Je Zeile eine Gruppe, die Kurstitel mit `|` getrennt, mindestens zwei Titel je Zeile. Beispiel: `Medizinproduktebeauftragte:r | Medizinproduktebeauftragte:r (Abendkurs)`
- Bis zum ersten Speichern gilt eine Vorgabe mit fünf Gruppen: Betreuungskräfte-Pflichtfortbildung, Praxisanleiter-Pflichtfortbildung, Medizinproduktebeauftragte:r, Pain Nursing/Schmerzmanagement und Gewaltprävention. Wer das Feld leer speichert, schaltet den Vergleich überall ab.
- Verglichen wird über den **Kurstitel**, Groß- und Kleinschreibung und Leerzeichen zählen nicht. Ein neuer Durchgang mit gleichem Titel ist also automatisch dabei, und zwar der früheste.
- Haben zwei Titel einer Gruppe dieselbe Form (gleiche Angebotsart, gleiches Format, gleiches Zeitmodell, beide Selbstlernkurs oder beide auf Anfrage), erscheint nur eine Karte. Die eigene Seite hat dabei Vorrang, sonst der nächste Start. Bleibt von einer Gruppe nur eine Form übrig, entfällt der Abschnitt.
- Die Kursfamilien in Campus Connect werden dafür bewusst nicht genutzt. Sie fassen Durchgänge desselben Lehrgangs zusammen, nicht verschiedene Formen eines Themas.

### Für dein Team: Inhouse-Anfrage (ab 1.67.0)

Nach „Förderung mit Bildungsgutschein“ steht auf der Kursdetailseite der Abschnitt **„Für dein Team“**. Gepflegt wird dafür nichts.

- **Termin-Kurse und Weiterbildungen** (auch mit Bildungsgutschein): Text, drei Vorteile und der Button „Inhouse-Angebot anfragen“. Er klappt ein kurzes Formular auf: Einrichtung, Teilnehmende, Name, E-Mail, Telefon, Durchführung (vor Ort oder live online), Wunschzeitraum und Nachricht. Bei AZAV-Kursen gibt es zusätzlich den Hinweis auf eine mögliche Förderung nach § 82 SGB III und die Checkbox „Bitte prüft, ob eine Förderung infrage kommt“. Ein Link auf `…/kurse/<slug>/#inhouse` öffnet das Formular direkt.
- **Die Anfrage landet in Campus Connect** unter *Akquise → Inhouse-Anfragen*, mit dem Kurs als „Bezug zu Kurs“, und geht wie gewohnt an GoHighLevel. Kurs-Nr., Durchführung, Wunschzeitraum, Förderwunsch und die Kursseite stehen vorn in der Nachricht. Die anfragende Person bekommt eine Bestätigung per E-Mail.
- **Selbstlernkurse:** statt des Formulars ein Hinweis mit Link auf „E-Learning für Einrichtungen“ (`/e-learning/`).
- **Anfragekurse:** kein eigener Abschnitt. Ihr Formular „Kurs anfragen“ hat schon die Option „Für meine Einrichtung“.
- Spam-Schutz wie bei der Kursanfrage: ein unsichtbares Feld für Bots, höchstens 5 Anfragen je IP und Stunde, eine je E-Mail und Kurs am Tag.

---

## 6. Kurskatalog & Filter

- **Gliederung nach Angebotsart (ab v1.58.0):** Über der Liste steht ein Umschalter — Alle · Weiterbildungen mit Abschluss · Fort- und Pflichtfortbildungen · Workshops und Kompaktkurse · Selbstlernkurse. „Alle“ zeigt eigene Abschnitte mit Überschrift. Die Angebotsart pflegt die Verwaltung in Campus Connect (Öffentliche Angebote → Filter & SEO); ohne Pflege schlägt das Plugin sie aus dem Umfang vor (bis 8 UE Workshop, 9–79 UE Fortbildung, ab 80 UE Weiterbildung mit Abschluss). Deep-Link: `…/kurse/?art=weiterbildung_abschluss` (auch `fortbildung`, `workshop`, `selbstlernkurs`).
- **Eine Karte je Kurs (ab v1.58.0):** Mehrere Termine desselben Kurses stehen auf einer Karte unter „Weitere Termine“; jeder Termin behält seine Detailseite. Die Karte zeigt Angebotsart, Umfang mit Laufzeit, Abschluss und Zeitmodell.
- **Jeder Termin als eigene Karte (ab v1.78.0):** Nur für Kurslisten auf Landingpages. Unter *Livento Katalog → Kurslisten* den Haken „Jeder Termin als eigene Karte“ setzen oder im Shortcode `termine="einzeln"` ergänzen, z. B. `[livento_kursliste q="Verantwortliche Pflegefachkraft" termine="einzeln"]`. „Max. Karten“ zählt dann Termine. Ohne den Haken und im Katalog bleibt es bei einer Karte je Kurs.
- **Banner auf den Karten (ab v1.80.0):** Das Kursbild zeigt links die Banner, die du in Campus Connect am Kurs auswählst (z. B. „Beliebt“, „AZAV-zertifiziert“), rechts die Verfügbarkeit, wenn sie am Kurs eingeschaltet ist, und „NEU“ in den ersten 90 Tagen nach Veröffentlichung.
- **Filterleiste** (links): Format, Zielgruppe, Thema, Umfang (Gesamtumfang in UE), Zeitmodell (tagsüber/abends/Wochenende), Start-Monat, Förderung, Anerkennung, Ort, dazu die Schalter Pflichtfortbildung (`?pflicht=1`), Bildungsgutschein, USt-frei, Kostenfrei — voll datengetrieben aus den Kursen. Typ, CarePath-Level, Methodik und Verfügbarkeit stehen seit v1.58.0 nicht mehr in der Leiste, wirken als URL-Parameter aber weiter.
- **Deep-Links:** Filter lassen sich per URL vorbelegen, z. B. `…/kurse/?format=online_live`, `…/kurse/?funding=azav_bildungsgutschein`, `…/kurse/?topics=demenz`. Mehrere Werte mit Komma, mehrere Parameter mit `&`.
- Alle verfügbaren Parameter + Live-Werte stehen unter **Livento Katalog → Filter & Slugs**.

**Bildungsgutschein (ab v1.56.0):** Jeder Kurs, der in Campus Connect als AZAV-relevant markiert ist, gilt als förderfähig mit Bildungsgutschein — **auch ohne Maßnahmenummer**. Die Nummer wird je Durchgang erst mit dem ersten Bildungsgutschein vergeben; bis dahin steht „folgt mit dem ersten Bildungsgutschein“.

- Kurskarte und Detailseite zeigen das Badge „Bildungsgutschein möglich“, der Filter-Schalter heißt „Bildungsgutschein“ (`?azav=1`).
- Die Detailseite hat einen eigenen Abschnitt „Förderung mit Bildungsgutschein“ (Anker `#bildungsgutschein`) mit Text, Maßnahme-Nr. und Links. Den Text pflegst du unter **Förderprogramme → Bildungsgutschein → Text für Kursseiten** (leer = Standardtext).
- Die Förderprogramm-Seite „Bildungsgutschein“ listet automatisch alle diese Kurse.
- Kurslisten: Kriterium „Nur förderfähig mit Bildungsgutschein“ bzw. Attribut `bildungsgutschein="1"`. Ab v1.58.0 außerdem „Angebotsart“ (`art="fortbildung"`) und „Nur Pflichtfortbildungen“ (`pflicht="1"`) — das ersetzt das Titel-Stichwort „Pflichtfortbildung“.
- Ein Förder-Tag „AZAV-Bildungsgutschein“ **ohne** AZAV-Markierung in Campus Connect löst keine dieser Aussagen aus.

**Neue Kurse** erscheinen automatisch: Sobald ein Kurs in Campus Connect öffentlich ist, taucht er nach Ablauf des Caches (oder nach „Cache leeren" / Webhook) im Katalog auf.

---

## 7. Themen-Kacheln

`[livento_themen]` erzeugt anklickbare Kacheln je Kursthema (mit Kurszahl). Klick führt auf `/kurse/?topics=<slug>`. Die Themen kommen automatisch aus den Kursen — keine Pflege nötig.

---

## 8. Kursberater einrichten

Geführter Berater im SGD-Stil: **Ihre Interessen → Ihr Starttermin → Ihre Angaben → Ihr Ergebnis** (passende Kurse inline).

1. **Interessen-Aussagen pflegen:** **Livento Katalog → Berater**. Jede Zeile = eine „Ich möchte …"-Aussage + angekreuzte **Themen**, auf die sie zeigt. Hinzufügen/Entfernen, **Speichern**. „Auf Standard zurücksetzen" stellt die 10 Vorlagen wieder her.
2. **Kontaktformular (Schritt „Ihre Angaben"):** **Einstellungen → Kursberater: Kontaktformular-Embed** — GoHighLevel-Embed einfügen. Leer = Schritt entfällt.
3. **Seite anlegen** mit `[livento_kurse_berater]`.

Im Berater erscheinen automatisch nur Aussagen, deren Themen auch wirklich Kurse haben.

---

## 9. Förderprogramme pflegen

Die Förderprogramme liegen **im Plugin** (nicht mehr als WP-Beiträge). Pflege unter **Livento Katalog → Förderprogramme**.

Pro Programm:
- **Titel**, **Slug** (optional, sonst automatisch), **Icon**.
- **Für** (Zielgruppe): Privatpersonen / Unternehmen.
- **Region**: Bundesweit oder einzelne Bundesländer (Strg/Cmd-Klick = mehrere).
- **Kurzbeschreibung** (Kachel) + **ausführliche Beschreibung** (Detailseite, Markdown: `**fett**`, `- Liste`, `[Text](URL)`).
- **Kurse-Förder-Tag** (optional): verknüpft das Programm mit dem Kursfilter → auf der Detailseite erscheint „Passende Kurse ansehen →" (`/kurse/?funding=<key>`).
- **Offizieller Link** (optional).
- **Förderberater: passt zu …** (siehe Abschnitt 10).

**Hinzufügen/Entfernen** über die Buttons, dann **Speichern**. „Auf Standard zurücksetzen" stellt die 6 Vorlagen wieder her.

**Anzeige:** Seite `/foerdermoeglichkeiten/` mit `[livento_foerderungen]`. Detailseiten entstehen automatisch unter `/foerdermoeglichkeiten/<slug>/` (mit SEO + Sitemap). Nach dem Anlegen neuer Programme einmal **Permalinks speichern**.

---

## 10. Förderberater einrichten

Geführter Berater im SGD-Stil: **Ihr Status → Ihre Qualifikation → Ihre Angaben → Ihr Ergebnis** (passende Förderungen inline).

Drei Stellschrauben:

1. **Schema (Fragen):** **Livento Katalog → Förderprogramme → Förderberater-Schema** (unten im Tab).
   - Pro **Status** ein Block: Label (z. B. „berufstätig") + Frage (z. B. „Ich bin berufstätig und …?").
   - **Qualifikationen** je Status: eine pro Zeile im Format `schlüssel | Anzeigetext`. Der Schlüssel ist optional (wird sonst aus dem Text erzeugt). **Schlüssel stabil halten** — die Programm-Zuordnung (Punkt 2) verweist darauf.
   - Vorbefüllt SGD-nah; frei änderbar. „Auf Standard zurücksetzen" möglich.
2. **Zuordnung (welches Programm bei welcher Antwort):** In jeder Förderprogramm-Karte (Abschnitt 9) den Block **„Förderberater: passt zu …"** aufklappen und die Qualifikationen ankreuzen, bei denen das Programm im Ergebnis erscheinen soll.
3. **Kontaktformular:** **Einstellungen → Förderberater: Kontaktformular-Embed**. **Leer = es wird automatisch das Kursberater-Formular verwendet.** Nur ausfüllen, wenn die Förder-Leads getrennt erfasst werden sollen.

**Seite anlegen** mit `[livento_foerder_berater]`.

---

## 11. GoHighLevel anbinden (Lead-Erfassung)

Es gibt zwei Wege für den „Ihre Angaben"-Schritt. **Empfohlen ist der Webhook** — dann muss der Interessent nur **einen** Button klicken.

### A) GHL Inbound-Webhook (empfohlen, ein Button)
Das Plugin zeigt ein eigenes schlankes Formular (Vorname, Nachname, E-Mail). Beim Klick auf **„Weiter"** sendet das Plugin die Daten serverseitig an euren GoHighLevel-**Workflow** und zeigt dann das Ergebnis — alles mit einem Button.

1. In GoHighLevel: **Automation → Workflows → neuen Workflow → Trigger „Inbound Webhook"** → die angezeigte **Webhook-URL kopieren**.
2. In WordPress: **Einstellungen → Kursberater: Kontaktformular → „GHL Inbound-Webhook-URL"** einfügen → Speichern. (Für den Förderberater analog; leer = Kursberater-Webhook wird genutzt.)
3. Im Workflow die Felder verarbeiten (E-Mail mit Kursprogramm senden, Tag setzen usw.). Ankommende Felder: `first_name`, `last_name`, `email`, `phone` (nur wenn ausgefüllt), `consent` (immer `true` — Pflichtfeld im Formular), `source` (`kursberater`/`foerderberater`), `selection` (die gewählten Interessen/Qualifikationen), `page`.

> **GHL-Hinweis:** Mappe **E-Mail** als Kontakt-Identifier (ist immer befüllt). GHLs Meldung „Email or Phone field is required" ist damit erfüllt. Das Telefonfeld ist optional und wird nur mitgesendet, wenn der Nutzer es ausfüllt. Die **Einwilligung ist Pflicht** — ohne Häkchen kommt der Nutzer nicht zum Ergebnis, `consent` ist also immer `true`.

**Verbindung prüfen:** *Einstellungen → „Webhook testen" → Test an Kurs-/Förderberater-Webhook senden*. Das schickt **serverseitig** einen Test-Lead an die gespeicherte URL und zeigt GHLs Antwort. So siehst du sofort, ob dein WordPress-Server GHL erreichen kann.
> - **✅ ERFOLG (HTTP 200)** und trotzdem kein Eintrag im GHL-Ausführungsprotokoll → der **Workflow ist nicht „Published/On"**.
> - **❌ FEHLGESCHLAGEN** → dein Hoster blockiert ausgehende Verbindungen → beim Hosting-Support `services.leadconnectorhq.com` freischalten lassen.

### B) Embed-Code (Alternative)
Rohen iframe-Embed in das jeweilige „Kontaktformular"-Feld einfügen. Wird nur genutzt, wenn **keine** Webhook-URL gesetzt ist. Nachteil: das eingebettete Formular hat einen **eigenen** Absende-Button (zwei Buttons), und ein Absenden lässt sich technisch nicht sicher erkennen.

> **Empfehlung:** Webhook verwenden (A). Das ist die Ein-Button-Lösung.

---

## 11b. Tarife & Pakete verkaufen (Selbstlernkurse)

Livento verkauft **Jahres-Lernpakete für Einrichtungen**, keine Einzelkurse. Eine Einrichtung kauft eine Anzahl **Lizenzen** (= Beschäftigte) und verteilt sie danach selbst an ihre Mitarbeitenden.

### Der Aufbau

Gepflegt wird alles in **Campus Connect**, nicht in WordPress:

```
Tariffamilie      → die Preis-Karte auf der Website (PflichtTicket, KomplettTicket, RollenTicket)
  └─ Produktplan  → Preisstaffel, Vertragslaufzeit, Umsatzsteuer, Onboarding-Mail
       └─ Setting-Variante → ambulant, stationär, Therapie … — hier hängen die Kurse
                              und das WooCommerce-Produkt
```

Ein Warenkorb darf mehrere Varianten enthalten (z. B. 40× PflichtTicket stationär + 8× PflichtTicket Hauswirtschaft). Daraus werden zwei getrennte Lizenzpakete.

### Einen Tarif einrichten

**Die Reihenfolge ist wichtig:** Das WooCommerce-Produkt muss zuerst existieren, weil Campus Connect seine ID braucht.

1. **WooCommerce-Produkt anlegen** — Typ „Einfaches Produkt". Der eingetragene Preis ist egal (er wird durch die Staffel überschrieben). Steuerstatus „steuerpflichtig", Steuerklasse „Standard" (19 %). Speichern.
2. **Produkt-ID notieren** — steht in der URL der Produktbearbeitung (`post=1234`) und im Tarif-Hinweis oben auf der Produktseite.
3. **In Campus Connect eintragen** — *Kursbundles → Variante öffnen → „Verkauf & Website"*: Produktplan, URL-Kürzel und Produkt-ID hinterlegen, dann **„Auf der Website zeigen"** aktivieren. Ohne diese drei Angaben lässt sich die Variante nicht veröffentlichen.
4. **Fertig.** Das Produkt erkennt seinen Tarif jetzt selbst: Preis, Mengenfeld („Anzahl Lizenzen") und Kursliste erscheinen automatisch. Im Produkt-Backend steht dann *„Livento-Tarif erkannt: …"*.

> **Warum nicht andersherum?** Das Feld „Tarif manuell zuordnen" im Produkt listet nur bereits **öffentliche** Varianten — eine Variante wird aber erst öffentlich, wenn die Produkt-ID drinsteht. Deshalb: erst Produkt, dann Campus Connect. Das Auswahlfeld ist nur ein Notnagel für Sonderfälle.

### Preise

Der Preis richtet sich nach der **Beschäftigtenzahl**, nicht nach einer Stückzahl:

- **Pauschal je Einrichtung** — Festbetrag, unabhängig von der Kopfzahl (z. B. 29 €/Monat bis 15 Beschäftigte).
- **Pro Nutzer** — Betrag mal Beschäftigtenzahl, optional mit Mindestbetrag (z. B. 1,79 €/Nutzer, mindestens 39 €).
- **Individuelles Angebot** — kein Warenkorb; das Plugin zeigt automatisch „Angebot anfordern" (z. B. ab 151 Beschäftigten).

Gepflegt wird die Staffel in Campus Connect unter *Kursbundles → Produktpläne & Vorlagen*.

> **Bitte keine Preise in die Seite tippen.** Tarifkarte, Angebotsrechner und Warenkorb rechnen mit **derselben** Funktion. Ändert Livento die Staffel, ziehen alle drei automatisch nach — eine hart geschriebene Zahl nicht. Dann stünde ein anderer Preis auf der Seite als im Warenkorb.

### Was beim Kauf passiert

1. Die Warenkorbmenge **ist** die Anzahl der Beschäftigten.
2. Die Firma ist im Checkout Pflichtfeld, sobald ein Tarif im Warenkorb liegt — der Kauf legt in Campus Connect einen Arbeitgeber an.
3. Campus Connect erzeugt automatisch Arbeitgeber, Lizenzpaket und den Zugang für die Käuferin.
4. **Die Käuferin belegt keinen Lizenzplatz.** Wer 40 Lizenzen kauft, ist Bestellerin, nicht zwingend Lernende.
5. Ihre Mitarbeitenden trägt sie danach selbst im Team-Bereich ein — einzeln oder per CSV — und gibt Plätze bei Austritt wieder frei.

**Im Checkout werden bewusst keine Mitarbeiterdaten abgefragt.** Bei 40 Personen wäre das unzumutbar, und personenbezogene Daten hätten im Shop-System nichts zu suchen.

### Wenn etwas fehlt

| Symptom | Ursache |
|---|---|
| Tarifseite bleibt leer | In Campus Connect ist noch keine Tariffamilie öffentlich geschaltet |
| Variante fehlt auf der Tarifseite | Ihr fehlt Produktplan, URL-Kürzel oder WooCommerce-Produkt-ID |
| Produkt zeigt „Kein Livento-Tarif" | Produkt-ID steht noch nicht am Bundle, oder die Variante ist nicht öffentlich |
| Preis im Warenkorb weicht ab | Cache ist alt — Cache leeren (sonst 3 Stunden TTL) |

---

## 12. SEO: Sitemap & Canonical

- **Sitemap:** `/livento-kurse.xml` enthält Katalog, alle Kurs-Detailseiten **und** alle Förder-Detailseiten. Sie hängt automatisch im Rank-Math-Sitemap-Index (`/sitemap_index.xml`).
- **Kanonische Heimat:** WordPress (`livento-bildung.de`). Die Campus-Connect-Subdomain liefert für Suchmaschinen `noindex` + Verweis hierher — kein Duplicate Content.
- Neue Inhalte tauchen nach dem nächsten Crawl/Cache in der Sitemap auf.

---

## 13. Cache & Purge-Webhook

- Kurse/Themen werden **zwischengespeichert** (Standard-TTL siehe Übersicht), damit die Seite schnell bleibt.
- **Sofort aktualisieren:** **Übersicht → Cache jetzt leeren**.
- **Nach einem Plugin-Update** leert das Plugin den Cache einmal selbst (ab 1.62.0). Neue Versionen erwarten oft neue Felder aus Campus Connect.
- **Automatisch bei Kursänderungen:** **Einstellungen → Purge-Secret** setzen (langer Zufallsstring) und in Campus Connect als Webhook hinterlegen (`POST /wp-json/livento/v1/purge`, Header `X-Livento-Purge-Secret`). Dann leert Campus Connect den Cache bei jeder Kursänderung selbst. Leer = nur TTL.

---

## 14. Problembehebung

| Symptom | Ursache / Lösung |
|---|---|
| „anon-Key konfiguriert ❌" | Key fehlt → Einstellungen → anon-Key eintragen. |
| Keine Kurse / 0 geladen | Key falsch, oder keine öffentlichen Kurse, oder API nicht erreichbar. Übersicht prüfen, Cache leeren. |
| Detailseiten zeigen 404 | **Permalinks → Speichern** klicken. |
| Förderberater-Ergebnis leer | In den Programmen unter „passt zu …" Qualifikationen ankreuzen; im Schema dieselben Schlüssel verwenden. |
| Förderberater hat keinen Formular-Schritt | Kein Embed hinterlegt → entweder Förder- oder Kursberater-Formular in den Einstellungen eintragen. |
| Sitemap „konnte nicht gelesen werden" | Permalinks speichern; in der Search Console erneut einreichen (`/livento-kurse.xml`). |
| Neuer Kurs fehlt im Katalog | Cache leeren (oder Webhook einrichten). |
| Search Console: „kanonische URL = /kurse/" auf Kursseiten | Ab v1.21.0 behoben: Das Plugin füttert Rank Math mit den kurseigenen SEO-Werten (Canonical/OG/Schema), sodass nur **eine** Kurs-URL kanonisch ist. Nach Update Cache + Cloudflare leeren, dann in der Search Console neu prüfen lassen. |

---

## 15. Admin-Tabs im Überblick (Livento Katalog → …)

| Tab | Wofür |
|---|---|
| **Übersicht** | Status (Key, Kurszahl, Sitemap, Cache), „Cache leeren". |
| **Anleitung** | Diese Schritt-für-Schritt-Hilfen direkt im Backend. |
| **Shortcodes** | Alle Shortcodes mit Beispielen + Attributen zum Kopieren. |
| **Filter & Slugs** | Deep-Link-Parameter, Live-Filterwerte, Kurs-Slugs. |
| **Berater** | Kursberater: Interessen-Aussagen + Themen-Zuordnung. |
| **Förderprogramme** | Förderprogramme-Editor **und** Förderberater-Schema. |
| **Einstellungen** | anon-Key, Purge-Secret, beide GHL-Formulare, Beratung/Rückruf-URL (Sekundär-CTA der Kursdetailseite — leer = Button aus). |

---

© Livento – Privates Bildungsinstitut für Pflege und Gesundheit UG (haftungsbeschränkt)
