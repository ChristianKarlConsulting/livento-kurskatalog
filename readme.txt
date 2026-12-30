=== Livento Kurskatalog ===
Contributors: livento
Requires at least: 6.0
Tested up to: 6.7
Requires PHP: 7.4
Stable tag: 1.80.0
License: Proprietär

Rendert den oeffentlichen Kurskatalog aus Campus Connect nativ in WordPress.

== Changelog ==

= 1.80.0 =
* Kurskarten zeigen auf dem Bild dieselben Banner wie Campus Connect: gepflegte Banner (z. B. "Beliebt", "AZAV-zertifiziert"), Verfuegbarkeit (nur wenn am Kurs eingeschaltet) und "NEU" in den ersten 90 Tagen.
* Fasst eine Karte mehrere Termine zusammen, steht "Ausgebucht" nur, wenn alle Termine voll sind.

= 1.79.0 =
* Kursdetailseite: neuer Knopf "Mit Bildungsgutschein vormerken" (Faktenbox und Abschlussblock) mit unverbindlichem Formular im Foerder-Abschnitt. Keine Bestellung, keine Zahlung. Erscheint nur bei Termin-Kursen mit AZAV-Zulassung, deren Start in der Zukunft liegt, auch ohne Massnahmenummer.
* Die Vormerkung landet in Campus Connect (ab v5.15.0, Akquise -> Anfragekurse -> Anfragen) und geht per E-Mail an die Adresse aus Einstellungen -> Ansprechpartner; WordPress speichert sie nicht. Ohne Campus Connect v5.15.0 kommt nur die E-Mail, mit Hinweis. Pflichtangaben: Name und E-Mail.

= 1.78.0 =
* Kurslisten: neue Darstellung "Jeder Termin als eigene Karte" - Haken je Liste oder Attribut `termine="einzeln"` am Shortcode `[livento_kursliste]`. "Max. Karten" zaehlt dann Termine.
* Standard bleibt eine Karte je Kurs mit "Weitere Termine"; der Katalog unter /kurse/ ist unveraendert.

= 1.76.0 =
* Schema.org: einheitlicher Name "LIVENTO Bildung" im Organisationsknoten aller Seiten, Firmenname als `legalName`, Facebook/Instagram/LinkedIn als `sameAs`.
* Schema.org: Course-Daten auf den Themenseiten KI-Fuehrerschein, Palliative Care, Pflegekurse leiten, Betreuungskraft und Pain Nurse, automatisch aus dem Katalog (Filter `livento_cc_topic_page_courses`).
* Shop-Produktseiten von Kursen nennen die Kursseite als Canonical (Zuordnung ueber die Produkt-ID im Buchungslink; Merch und Tickets unveraendert).
* 301-Weiterleitungen fuer alte `/fordermoglichkeit/`-Adressen und vier tote Foerder-Links.
* Foerder-Hinweis auf Kursen ohne AZAV-Zulassung nennt nur noch die hinterlegten Wege, nicht mehr pauschal den Bildungsgutschein.

= 1.75.0 =
* CampusTicket-Seite: neuer Abschnitt "So sieht das im System aus" mit vier stummen Bildschirm-Clips aus Campus Connect (Team einplanen, Team im Blick, Lernen, Test und Zertifikat) zwischen den Lernpfaden und "So laeuft's ab".
* Ein Player mit Reitern: startet erst im Sichtbereich (`preload="none"`), pausiert ausserhalb, spielt die Clips nacheinander; bei `prefers-reduced-motion` kein Autoplay, dafuer Bedienelemente.
* Videos und Standbilder liegen in der Mediathek (`uploads/2026/12/campusticket-demo-*`); Liste ueber den Filter `livento_cc_demo_clips` aenderbar, leere Liste blendet den Abschnitt aus.

= 1.74.0 =
* Automatischer Nachfolge-Redirect fuer abgelaufene/abgesagte Kurstermine unter `/kurse/<slug>/`: Findet das Plugin einen Slug nicht mehr in `public_offerings` / `public_inquiry_courses`, sucht es automatisch den naechsten aktiven Folgetermin aus dem gecachten Katalog (301 fuer datierte/durchgangsbezogene Slugs, 302 fuer zeitlose Kurz-Slugs).
* Automatischer 301-Fallback fuer geloeschte WooCommerce-Kursprodukte unter `/produkt/<slug>/` (greift nur bei echtem 404 und leitet auf den aktiven Nachfolgekurs unter `/kurse/<slug>/` um).
* Gestylte 404-Ansicht (`livento_cc_render_notfound()`) mit Suchfeld, „Alle Kurse entdecken"-CTA, 3 aehnlichen/aktuellen Kurskarten sowie Body-Klasse `lvk-course-notfound` (fuer Theme-/Elementor-CSS-Hooks).

= 1.73.1 =
* Bugfix: HTTP 500 auf Kurs-Detailseiten mit aktuellem Rank Math unter PHP 8.3 behoben (`Uncaught TypeError: Cannot access offset of type string on string` in `seo-by-rank-math/includes/modules/schema/class-frontend.php:73`).
* Ursache: Das angehaengte `BreadcrumbList`-Element uebergab `item` als String statt als Rank-Math-Objekt (`array('@id' => ..., 'name' => ...)`).

= 1.73.0 =
* Bezahlte Online-Kurs-Bestellungen (ausschliesslich virtuelle Produkte) schliessen sich nach erfolgreicher Zahlung automatisch ab (`completed` statt `processing`).
* Hintergrund: WooCommerce setzt bezahlte Bestellungen standardmaessig nur auf `completed`, wenn alle Produkte sowohl virtuell als auch herunterladbar sind. Dadurch blieben bezahlte Kurse auf `processing` stehen und GHL-Workflows (WooCommerce-Opportunity) loesten erst nach manuellem Abschluss aus.
* Physische Merch-Shop-Artikel (`virtual = false`), Mischbestellungen (Kurs + Merch) und unbezahlte Offline-Zahlarten (Rechnung, Ratenzahlung) bleiben unberuehrt.

= 1.72.0 =
* Das Intro der Uebersichtsseite verschwindet auf den Detailseiten jetzt wirklich. 1.71.0 und 1.71.1 haben es ueber einen Elementor-Filter versucht; auf livento-bildung.de wirkt der nicht verlaesslich. Nach dem Update auf 1.71.1 blendete er nichts mehr aus - auch nicht den Fall, der unter 1.71.0 nachweislich funktionierte - und auch nicht nach dem Leeren von Elementors eigenem Cache: 81 von 83 Seiten trugen wieder zwei H1.
* Geprueft und ausgeschlossen: falsche Version, nicht geladene Datei, Slug-Erkennung, Seiten-Cache, Elementor-Cache. Die Ursache liess sich von aussen nicht feststellen.
* Jetzt schneidet ein Ausgabepuffer, der nur auf Detailseiten startet, den Abschnitt aus der fertigen Seite. Das laeuft nach Elementor und ist von dessen Rendering und Cache unabhaengig.
* Erkannt wird der Abschnitt an der CSS-Klasse am <section>: lv-intro oder lv-ahero. Dein eigenes Intro blendest du aus, indem du seinem <section> eine dieser Klassen gibst; es bleibt stehen, wenn du die Klasse weglaesst - dann mach aus dem H1 darin aber ein H2 oder einen Absatz.
* Verschachtelte <section> werden mitgezaehlt. Findet sich das Muster nicht oder fehlt das passende Ende, geht die Seite unveraendert durch - lieber zwei H1 als eine zerschnittene Seite.

= 1.71.1 =
* Bugfix zu 1.71.0: Auf den 25 Foerder-Detailseiten standen weiter zwei H1. Der Filter suchte nur die Klasse lv-intro - so heisst das Intro von /kurse/. Das Intro von /foerdermoeglichkeiten/ heisst aber lv-ahero, dort griff er deshalb nie.
* Nachgemessen nach dem Einspielen von 1.71.0: Kursseiten sauber (56 Detailseiten mit genau einem H1, Sie-Form-Satz von allen Seiten weg), Foerderseiten unveraendert. Die Titelkuerzung derselben Seiten hatte gewirkt - die Seiten sahen also angefasst aus.
* Bekannt sind jetzt beide Klassen, lv-intro und lv-ahero. Ein dritter Einstieg laesst sich ueber den Filter livento_cc_intro_klassen ergaenzen, ohne den Code zu aendern - oder sein Container traegt eine der beiden bekannten Klassen.

= 1.71.0 =
* Ein H1 je Seite. /kurse/ und /foerdermoeglichkeiten/ tragen je ein Elementor-HTML-Widget mit dem Seitenintro, darin ein H1. Weil die Detailseiten ueber dieselbe WordPress-Seite ausgeliefert werden, stand dieses H1 auf jeder Detailseite ein zweites Mal, neben dem Kurstitel. Gemessen am 24.11.2026: 56 Kurs- und 25 Foerder-Detailseiten mit zwei H1, bei 83 Seiten in der Sitemap.
* WICHTIG: Das Plugin blendet dieses Intro auf Detailseiten jetzt aus. Fehlt dir dort dein Seitenintro, ist das kein Fehler, sondern dieses Verhalten. Auf der Uebersichtsseite aendert sich nichts - dort ist das Intro-H1 das richtige. Soll das Intro auf Detailseiten bleiben, nimm das H1 darin heraus (ein H2 oder ein Absatz ist dort richtig). Erkannt wird das Widget an seinem Inhalt (Klasse lv-intro), nicht an seiner Elementor-ID. Ohne Elementor aendert sich nichts.
* Mit dem Intro faellt auf den Detailseiten auch der Satz "Hier finden Sie unsere Weiterbildungen ..." weg, der nur zur Uebersicht passt und den eigentlichen Kurs nach unten drueckte (57 Seiten betroffen).
* Der Titel der Foerderseiten wird nicht mehr mitten im Wort abgeschnitten. Live stand dort "Weiterbildungsfoerderung Brandenburg (Weiterbildungsrichtlinie - Foerderung | Livento": mitten im Wort, mit offener Klammer, 84 Zeichen. Jetzt wird an der Wortgrenze gekuerzt, und eine Klammer, die erst nach dem Schnitt zugehen wuerde, faellt mit ihrem Inhalt weg. 11 von 25 Titeln werden kuerzer, danach sind 3 noch ueber 60 Zeichen statt 14.
* Gekuerzt wird nur, wenn der kurze Titel eindeutig bleibt. "Sachsen-Anhalt WEITERBILDUNG - individueller Zugang" und "... - betrieblicher Zugang" fielen sonst beide auf "Sachsen-Anhalt WEITERBILDUNG" zusammen; zwei Seiten mit demselben Titel sind schlimmer als ein langer. Beide bleiben deshalb ganz.
* Die Kurstitel sind bewusst nicht angefasst: 29 von 56 Kursdetailseiten haben einen Titel ueber 60 Zeichen, aber dort steht die unterscheidende Angabe oft hinten ("... - Abendkurs", "... - Tageskurs"). Ein automatischer Schnitt wuerde genau sie wegnehmen. Das ist Redaktionsarbeit oder ein eigenes Titelfeld in Campus Connect.

= 1.70.0 =
* Neuer Block "Das wirst du koennen" auf der Kursdetailseite, zwischen Zielgruppe und "Dein Nutzen" - die erste Antwort auf "was kann ich danach", bevor argumentiert wird.
* Anlass war der Aufbauvergleich mit kenbi-akademie.com am 23.11.2026: dort tragen 60 von 62 Kursseiten an dieser Stelle genau vier knappe Punkte, zusammen rund 42 Woerter. Unsere Seiten hatten dort nur "Dein Nutzen" mit im Schnitt 6 argumentierenden Punkten - das ist Verkauf, keine Lernzielliste; das Koennen stand erst nach mehr als 400 Woertern.
* Haken statt Aufzaehlungspunkt, ab 640px zweispaltig, hoechstens 6 Punkte (wie die CHECK-Bedingung in Campus Connect).
* Braucht Campus Connect v4.65.0 - bis 25.11.2026 war das Feature dort als v4.63.0 nummeriert (Feld learning_outcomes, gepflegt je Kurs unter Lehrgaenge bzw. Anfragekurse). Kennt die Datenbank die Spalte noch nicht, entfaellt der Block stillschweigend - Plugin- und App-Release bleiben unabhaengig.
* Leeres Feld = kein Block. Bewusst ohne Rueckfall auf benefit, course_contents oder die Modul-Lernziele: ein automatisch gefuellter Block waere laenger und unpraeziser als keiner. Solange die Felder leer sind, sieht man nichts.

= 1.69.0 =
* Bewertungen zaehlen jetzt je Kurs, nicht je Durchgang. Sterne und aggregateRating gibt es seit 1.59.0, sie erschienen aber nirgends: sichtbar werden sie ab 5 freigegebenen Bewertungen, und weil in Campus Connect jeder Durchgang ein eigener Kurs ist, zaehlte jeder fuer sich. Am 23.11.2026 lagen 19 Bewertungen auf 17 Kursen, hoechstens 2 je Kurs - und 15 davon auf Durchgaengen, die nicht mehr oeffentlich sind, also dauerhaft unsichtbar.
* Jetzt werden die Bewertungen aller Durchgaenge eines Kurses zusammengefasst, gruppiert wie die Karten im Katalog. Das wirkt an einer Stelle fuer Karte, Detailseite, aggregateRating und die Sortierung "Beste Bewertung".
* Schwelle und der Hinweis nach Paragraf 5b Abs. 3 UWG bleiben unveraendert: was im Schema steht, steht auch sichtbar auf der Seite.
* Braucht Campus Connect v4.64.0 - bis 25.11.2026 als v4.62.0 nummeriert (Funktion fn_public_offering_group_ratings). Faellt der Abruf aus, gelten weiter die Einzelwerte.
* Ohne sichtbare Folge, solange kein Kurs 5 Bewertungen hat - es ist der Unterschied zwischen "irgendwann erscheinen Sterne" und "es erscheinen nie welche".

= 1.68.0 =
* Suchmaschinen: Alle Termine eines Kurses zeigen jetzt mit rel=canonical auf dieselbe Seite. In Campus Connect ist jeder Durchgang ein eigenes Programm, darum hatte jeder Termin eine eigene Detailseite - am 23.11.2026 waren das 95 Adressen fuer 56 Kurse, 39 davon Zweitfassungen mit gleichem Titel und Text und nur anderem Startdatum, jede mit Canonical auf sich selbst. Google musste sich eine aussuchen, Links und Autoritaet verteilten sich auf bis zu fuenf Adressen je Kurs.
* Kanonisch ist der Gruppenfuehrer, also genau die Seite, die auch die Karte im Katalog verlinkt. Das gilt zugleich fuer og:url, die Course-URL im JSON-LD und die letzte Brotkrume.
* Sitemap livento-kurse.xml listet nur noch Gruppenfuehrer: 56 statt 95 URLs. Vorher stand jede Zweitfassung darin, was Google aufforderte, die Dubletten zu indexieren.
* Die Termin-Seiten bleiben erreichbar und buchbar (Anzeigen, Direktlinks, Beratung zum Bildungsgutschein) - sie werden nur nicht mehr eigenstaendig indexiert. Bewusst kein noindex: noindex und ein Canonical auf eine andere Seite sind widerspruechliche Signale.
* Bekannte Einschraenkung: Gruppenfuehrer ist der naechste Termin. Laeuft ein Durchgang aus, wandert das Canonical auf den folgenden Termin.

= 1.67.0 =
* Kursdetailseite: neuer Abschnitt "Fuer dein Team" mit Inhouse-Anfrage direkt am Kurs (Termin-Kurse und Weiterbildungen, auch mit Bildungsgutschein). Die Anfrage landet in Campus Connect unter Akquise > Inhouse-Anfragen mit dem Kurs als Bezug und geht an GoHighLevel. Bei AZAV-Kursen Hinweis auf Foerderung nach Paragraf 82 SGB III. Link mit #inhouse oeffnet das Formular.
* Selbstlernkurse: Hinweis auf E-Learning fuer Einrichtungen. Anfragekurse unveraendert (ihre Kursanfrage hat "Fuer meine Einrichtung").

= 1.66.0 =
* Kursdetailseite: neuer Abschnitt "Welche Form passt zu dir?" fuer Themen, die es in mehreren Formen gibt (z. B. Tageskurs, Abendkurs, Selbstlernkurs). Je Form eine Karte mit Angebotsart, Format, Zeitmodell, Umfang, Start, Preis und Abschluss; die eigene Seite ist markiert, die anderen verlinken. Gruppen unter Einstellungen > Formvarianten (eine Gruppe je Zeile, Titel mit "|"), Vorgabe mit 5 Gruppen.
* Abschluss: Heisst das Dokument in Campus Connect "Teilnahmebescheinigung ...", steht dort jetzt "Teilnahmebescheinigung" statt "Zertifikat".

= 1.65.0 =
* "Aufbau & Module" zeigt je Modul das Lernziel (Groblernziel aus Campus Connect v4.58.0), hervorgehoben ueber Beschreibung und Lektionen. Module nur mit Lernziel erscheinen jetzt auch. Ohne Campus Connect v4.58.0 bleibt alles wie bisher.

= 1.64.0 =
* Fachbeitraege und Kurse verknuepft: Box "Passende Kurse (Livento)" im Beitrags-Editor (Kurse und CampusTicket-Bereiche, mit Filter). Unter dem Beitrag erscheint "Passende Weiterbildungen" (Kurse mit Angebotsart, Start und Preis; Ticket-Bereiche oeffnen auf der Ticketseite direkt den Bereich), auf der Kursdetailseite "Fachbeitraege zum Thema" (bis zu 3).
* Bestaetigte Erstzuordnung fuer 48 Beitraege, wird einmal uebernommen (nur ohne eigene Zuordnung). Zuordnung am Kurstitel, damit sie neue Durchgaenge ueberlebt.

= 1.63.0 =
* Selbstlernkurse auf Anfrage ohne "Termin": Kartenabzeichen und Sticky-Leiste "Auf Anfrage", Button und Formular "Kurs anfragen", Feld "Gewuenschter Start", Danke-Meldung ohne "passenden Termin". Kurse mit Termin unveraendert.

= 1.62.0 =
* Kursdetailseite: "So laeuft es ab" in 3-4 Schritten je Angebotsart (Selbstlernkurs, Termin je Format, Anfragekurs; nicht bei Bildungsgutschein), "Dein Abschluss" (Zertifikat, Pruefung, RbP-Punkte, Echtheitspruefung per Pruefnummer) und Karte "Fragen zum Kurs?" mit Ansprechpartner, Antwortzeit, Telefon und E-Mail.
* Neue Einstellung: Livento Katalog -> Einstellungen -> Ansprechpartner (Kursdetailseiten). Ohne Name heisst die Karte "Deine Kursberatung".
* Nach einem Plugin-Update leert das Plugin seinen Cache einmal selbst. Ticketseite ohne Themenbereiche: "Alle Kurse" statt "Weitere Kurse".

= 1.61.0 =
* Ticketseite: Kurse als Kacheln je Themenbereich (wie "Meine Kurse" in Campus Connect) mit Kursanzahl, im Kartenstil der E-Learning-Seite. Ein Klick oeffnet alle Kurse des Bereichs, Suchfeld ueber alle Bereiche, Rechtsgrundlagen als Kuerzel mit Tooltip. Ohne JavaScript stehen alle Kurse untereinander.
* Voraussetzung: Campus Connect v4.57.0 (Themenbereich in public_bundle_courses). Ohne sie zeigt die Seite nur die Liste. Nach dem Update einmal "Cache jetzt leeren".

= 1.60.0 =
* Ticketseite: Sterne mit dem Schnitt aller veroeffentlichten Bewertungen der im Ticket enthaltenen Kurse (gewichtet nach Anzahl), beschriftet "... Bewertungen der Kurse in diesem Ticket". Gleiche Schwelle (ab 5) und gleicher Hinweis "Wie entstehen die Bewertungen?" wie beim einzelnen Kurs.
* Bewusst nur sichtbar, nicht im Produkt-Schema: Die Bewertungen gelten den Kursen, nicht dem Ticket selbst.

= 1.59.0 =
* Sterne sichtbar und erst ab 5 Bewertungen: Detailseite und Karte zeigen Sterne, Schnitt und Anzahl. Unter 5 Bewertungen keine Sterne und kein Bewertungs-Schema mehr (vorher stand die Bewertung nur unsichtbar im Schema, z. B. 5,0 aus 1 Bewertung - Google verlangt sichtbare Bewertungen).
* Detailseite: aufklappbarer Hinweis "Wie entstehen die Bewertungen?" (nur Teilnehmende mit Platz im Kurs, je Kurs einmal; Pruefung vor Veroeffentlichung) - Hinweispflicht nach Paragraf 5b Abs. 3 UWG.
* Sortierung "Beste Bewertung" behandelt Kurse unter 5 Bewertungen als unbewertet.

= 1.58.1 =
* Umschalter ohne Scrollleiste: kurze Beschriftungen (Weiterbildungen mit Abschluss, Fortbildungen, Workshops, Selbstlernkurse) passen auf dem Desktop in eine Zeile; auf schmalen Bildschirmen Umbruch statt seitlichem Scrollen. Die Abschnittsueberschriften behalten die langen Namen, die Knoepfe zeigen sie als Tooltip.

= 1.58.0 =
* Katalog nach Angebotsart gegliedert (Campus Connect v4.47.0): Umschalter ueber der Liste - Alle, Weiterbildungen mit Abschluss, Fort- und Pflichtfortbildungen, Workshops und Kompaktkurse, Selbstlernkurse (?art=...). "Alle" zeigt eigene Abschnitte mit Ueberschrift.
* Eine Karte je Kurs: Termine mit gleichem Titel stehen auf einer Karte unter "Weitere Termine"; jeder Termin behaelt seine Detailseite.
* Karte: Angebotsart, Umfang mit Laufzeit, Abschluss, Zeitmodell, Abzeichen Pflichtfortbildung.
* Filter: Umfang nach Gesamtstunden (statt Sitzungsdauer), Zeitmodell (tagsueber/abends/Wochenende), Schalter Pflichtfortbildung (?pflicht=1). Typ, CarePath-Level, Methodik und Verfuegbarkeit nicht mehr in der Seitenleiste (URL-Parameter wirken weiter).
* Kurslisten: Kriterien "Angebotsart" (art=...) und "Nur Pflichtfortbildungen" (pflicht="1").
* Kennt die Datenbank die neuen Spalten noch nicht, faellt der Abruf auf die bisherige Spaltenliste zurueck und die Angebotsart wird aus dem Umfang vorgeschlagen.

= 1.57.0 =
* Neue Supabase-Schlüssel: Das Feld „Supabase anon-Key“ nimmt jetzt auch den Publishable Key (sb_publishable_…) an. Der bisherige anon-Key (eyJ…) gilt weiter, bis Supabase ihn abschaltet. Secret Keys (sb_secret_…) werden abgewiesen.

= 1.56.0 =
* Bildungsgutschein fuer AZAV-zugelassene Kurse sichtbar - auch ohne Massnahmenummer (die Nummer folgt je Durchgang mit dem ersten Gutschein). Einzige Quelle ist is_azav_relevant. Badge "Bildungsgutschein moeglich" statt "AZAV" auf Karte und Detailseite, Filter-Schalter "Bildungsgutschein" (?azav=1 bleibt). Detailseite: Abschnitt "Foerderung mit Bildungsgutschein" (#bildungsgutschein), Faktenbox mit klarer Aussage und Massnahme-Nr. bzw. "folgt mit dem ersten Bildungsgutschein". Hub-Seite des Foerderprogramms Bildungsgutschein listet alle AZAV-Kurse. Neues Feld "Text fuer Kursseiten" am Foerderprogramm. Kurslisten: Kriterium bzw. Attribut bildungsgutschein="1". AZAV-Kurse tragen im Filter immer den Foerder-Tag azav_bildungsgutschein.

= 1.55.0 =
* Massnahmenummer zusaetzlich in der Faktenbox "Auf einen Blick" (Zeile unter "Kosten", mit Hinweis auf den Bildungsgutschein bei Agentur fuer Arbeit / Jobcenter). Nur bei AZAV-Durchgaengen mit gepflegter Nummer.

= 1.54.0 =
* Massnahmenummer (Campus Connect v4.22.0): Auf der Kursdetailseite steht unter der Kurs-Nr. "Massnahme-Nr. ... - fuer deinen Bildungsgutschein bei der Agentur fuer Arbeit oder dem Jobcenter". Quelle ist public_offerings.azav_massnahmenummer, gefuellt nur bei AZAV-Durchgaengen mit gepflegter Nummer. Die Katalogkarten bleiben unveraendert.

= 1.53.0 =
* Modulare Einstiege (Campus Connect v4.17.0): Unter dem Terminplan erscheint der Hinweis aus public_offerings.schedule_note, z. B. "Zwischen den Modulen koennen unterrichtsfreie Wochen liegen." Nur wenn gesetzt; Einstiege in modulare Lehrgaenge kommen als eigene Kurse und brauchen sonst keine Plugin-Aenderung.

= 1.52.1 =
* Anfrageformular in CI-Gruen: Der Button "Jetzt anfragen" erschien in der Theme-Farbe Blau, weil die CI-Regeln nur fuer Links galten. Haekchen und Auswahlpunkte sind ebenfalls gruen.

= 1.52.0 =
* Anfragekurse (Campus Connect v4.12.0): Kurse ohne Termin erscheinen im Katalog mit Badge "Termin auf Anfrage" und "Jetzt anfragen", immer am Ende der Sortierung "Naechster Start". Die Kursseite hat ein Anfrageformular (Fuer mich / Fuer meine Einrichtung), das ueber den REST-Proxy /wp-json/livento/v1/kursanfrage an Campus Connect geht (Rate-Limit je IP und je E-Mail und Kurs). Tritt ein Anfragekurs hinter einem verknuepften Termin zurueck, bleibt seine Seite erreichbar und zeigt "Naechster Termin". JSON-LD meldet fuer Anfragekurse PreOrder statt InStock.

= 1.51.0 =
* Der Cache-Purge aus Campus Connect leert jetzt auch den Seitencache von WP-Optimize. Bisher lieferte WP-Optimize Kursseiten nach einer Aenderung (z. B. neu freigegebener Dozent) weiter in der alten Fassung aus, bis der Seitencache ablief.

= 1.50.0 =
* 301-Weiterleitungen: Die alten Ticket-Seiten (/e-learning/pflicht-ticket/, /komplett-ticket/, /rollen-ticket/, die Kurzformen ohne /e-learning/ und die alten Namen PflichtStart/PflegeKomplett/RollenPlus) leiten dauerhaft auf /e-learning/campus-ticket/. Query-Parameter bleiben erhalten.

= 1.49.1 =
* Fix: Der Abschnitt "Lernpfade" erschien auf der CampusTicket-Seite nicht, weil die Tariffamilie auf Prod den Schluessel "campusticket" hat (Dev: "ticket"). Beide Schluessel werden jetzt erkannt.

= 1.49.0 =
* CampusTicket-Seite: neuer Abschnitt "Lernpfade" (Anker #lernpfade) zwischen Preis und "So laeuft's ab". Er erklaert, wie Arbeitgeber Pflichtkurse per Lernpfad mit Frist zuweisen.
* Erscheint nur bei der Tariffamilie mit dem Schluessel "ticket". Die alten Ticket-Seiten bleiben unveraendert.

= 1.48.0 =
* CampusTicket: Nachkauf von Lizenzen. Arbeitgeber kaufen in Campus Connect zusaetzliche Lizenzen, anteilig bis zum Ende ihres Vertrags. Campus Connect berechnet den Preis und uebergibt ihn als signierten Beleg (?cc_topup=...).
* Das Plugin prueft die Signatur (HMAC-SHA256), setzt daraus den Warenkorbpreis, fixiert die Menge auf 1 und legt den Beleg als Positions-Meta _cc_topup an der Bestellung ab. Der Webhook prueft den Beleg ein zweites Mal gegen den bezahlten Betrag.
* Das Nachkauf-Produkt kommt NUR mit gueltigem Beleg in den Warenkorb - es steht auf 0 EUR, ohne diese Sperre gaebe es eine Gratisbestellung.
* Einstellungen: Kurskatalog -> Einstellungen -> "CampusTicket: Lizenz-Nachkauf" (Produkt-ID und Beleg-Secret, identisch mit TICKET_TOPUP_SECRET in Supabase). Beide Felder leer = Nachkauf aus; das Plugin verhaelt sich dann wie 1.47.0.

= 1.47.0 =
* Die Faktenbox "Auf einen Blick" zeigt jetzt die Art der Pruefung - als Zeile "Pruefung" direkt ueber dem Abschluss. Gepflegt wird sie in Campus Connect je Kurs als freier Text, z. B. "Institutsinterne schriftliche Abschlusspruefung" oder "Abschlusstest (Multiple Choice)".
* Ist zu einem Kurs nichts gepflegt, erscheint die Zeile gar nicht. Es wird nie automatisch "keine Pruefung" behauptet - eine fehlende Angabe ist keine Aussage ueber den Kurs.
* Der feste Vorspann "Qualifiziertes Zertifikat ..." vor der Abschlussbezeichnung ist ENTFALLEN. Er war eine Qualitaetsaussage des Plugins selbst und bei einem pruefungsfreien Workshop zu viel versprochen. Angezeigt wird jetzt der in Campus Connect gepflegte Wortlaut.
* Einzelne Kurstermine koennen erstmals eine Abschlussbezeichnung fuehren; bis Campus Connect v3.228.0 lieferte die Datenquelle dort grundsaetzlich nichts.

= 1.46.0 =
* KI-Kennzeichnung der Kursbilder. Ist ein Kursbild in Campus Connect als KI-generiert gekennzeichnet, sitzt auf Karte und Detailbild eine Plakette "KI-generiert" in der unteren rechten Ecke (Petrol #004D33 mit hellem Ring).
* Der Anlass: Kursbilder liegen NICHT in der WordPress-Mediathek, sondern im Supabase-Bucket public-course-images. Das Plugin "Livento KI-Kennzeichnung" kann sie deshalb nicht erfassen - zu ihnen gibt es keinen WordPress-Anhang, an dem ein Haekchen haengen koennte. Ein Haekchen in der Mediathek bleibt auf Kursbilder folgenlos.
* Gepflegt wird die Kennzeichnung darum in Campus Connect (ab v3.220.0): Oeffentliche Kurse -> Kurs bearbeiten -> Basis, Haekchen unter dem Bild. Das Plugin liest sie ueber das neue Feld public_image_ai_generated aus public_offerings.
* VORAUSSETZUNG: Campus Connect ab v3.220.0. Fehlt das Feld, bleibt die Plakette einfach aus - das Plugin bricht nicht.
* Eigene CSS-Klassen im lvk-Namensraum statt der Klassen des Mediathek-Plugins. Sonst haenge der Katalog an einem Stylesheet, das nur geladen wird, solange in der Mediathek mindestens ein Bild angehakt ist.
* Der Text der Plakette laesst sich ueber den Filter livento_cc_ki_text aendern.

= 1.45.1 =
* Eigener Reiter "Dozenten" im Plugin-Backend. Bis hier war der Dozenten-Teil nur ein Einstellungsfeld - wer wissen wollte, WARUM jemand nicht auf der Seite steht, fand im Plugin keinen Anhaltspunkt.
* Der Reiter zeigt: Anzahl freigegebener Profile, Tabelle mit Name, Funktionsbezeichnung, Foto-Status und Stichworten, den Shortcode zum Kopieren, die Einrichtungsschritte - und die vollstaendige Liste der Bedingungen, unter denen ein Profil ueberhaupt erscheint, samt Hinweis, dass die Ursache immer in Campus Connect liegt und nie im Plugin.
* Warnung bei null freigegebenen Profilen, Hinweis bei weniger als drei (eine Personenseite mit einem einzigen Eintrag wird von Suchmaschinen als duenn bewertet).
* [livento_dozenten] steht jetzt in der Shortcode-Uebersicht, und die Anleitung hat einen eigenen Abschnitt 8 dazu.
* Reine Backend-Ergaenzung - an der Ausgabe auf der Website aendert sich nichts.

= 1.45.0 =
* Dozentinnen und Dozenten werden sichtbar. Neuer Shortcode [livento_dozenten] rendert alle in Campus Connect freigegebenen Profile als Raster: rundes Portrait, Name, Funktionsbezeichnung, Qualifikations-Stichworte und eine Kurzvorstellung, deren Rest sich aufklappt. Dazu ein Abschnitt "Wer dich unterrichtet" auf jeder Kursdetailseite.
* Der Shortcode ist bewusst URL-frei - er funktioniert auf jeder Seite, auf die er gesetzt wird. Es gibt keine Slug-Konstante, keine Rewrite-Regel und keine Detailseiten je Dozent: einzelne duenne Personenseiten waeren eine SEO-Last, kein Gewinn.
* Die Verlinkung vom Kurs zur Dozentenseite haengt an der neuen Option "Dozentenseite" (Tab Einstellungen). Ist sie leer, wird ohne Link gerendert - ein toter Link entsteht nie, auch nicht zwischen Plugin-Update und Seitenanlage.
* Profile OHNE Foto erscheinen trotzdem, in einer eigenen Textdarstellung mit farbiger Kante statt als Karte mit leerem Bildbereich.
* Wer erscheint, entscheidet allein Campus Connect: Der Dozent muss dort eingewilligt UND die Institutsleitung freigegeben haben. Das Plugin filtert nichts nach; die View public_instructors liefert nur freigegebene Profile und nur sieben Spalten (nie E-Mail, Telefon, Adresse, Bankdaten). Ist niemand freigegeben, gibt der Shortcode nichts aus.
* Schema.org: erstmals stabile Entitaeten. Bis hier trug KEINE Entitaet im Plugin eine @id - jede Nennung war fuer eine Suchmaschine ein eigenes Objekt. Bei Personen ist das folgenreich: Ein Dozent erscheint auf der Dozentenseite UND auf jeder seiner Kursseiten, ohne @id also als ebenso viele verschiedene Menschen. Person und Organisation tragen jetzt feste Kennungen; das id-Attribut der Karte traegt dasselbe Fragment, die @id zeigt also auf ein real vorhandenes Element.
* Auf Kursseiten steht bewusst nur eine schlanke Personen-Referenz ohne Langtext und Fachgebiete - denselben Bio-Text auf mehreren Kursseiten zu wiederholen bringt keinen Aussagewert; die @id verbindet die Nennung mit dem vollstaendigen Knoten.
* Kurs-provider und Dozenten-worksFor zeigen jetzt auf denselben Organisationsknoten statt auf zwei anonyme Objekte.
* Titel, Meta-Description und Canonical der Dozentenseite kommen wie bei jeder normalen WordPress-Seite aus Rank Math - das Plugin greift dort nicht ein, weil es anders als beim Katalog keine virtuellen URLs erzeugt.

= 1.44.0 =
* Mehrtaegige Weiterbildungen zeigen auf der Kursseite jetzt die Unterrichtszeiten und Wochentage. Bisher war nur ein Start-/Enddatum sichtbar - weder Uhrzeiten noch die Wochentage, an denen Unterricht ist. Interessenten konnten dadurch nicht einschaetzen, ob ein Kurs neben Beruf/Alltag machbar ist.
* Neu in der Faktenbox "Auf einen Blick": eine abgeleitete Zusammenfassung (z. B. "Mo & Mi · 17:00-20:15 Uhr, dazu einzelne Sa 08:30-15:30 Uhr"). Im Kurstext ein eigener Abschnitt "Unterrichtszeiten & Termine" mit einer aufklappbaren Liste ALLER konkreten Termine (Datum + Uhrzeit).
* Die Zeiten werden automatisch aus den in Campus Connect hinterlegten Lektionsterminen abgeleitet (neue View-Spalte public_offerings.schedule) - nichts zusaetzlich zu pflegen. Gezaehlt werden nur Live-/Praesenztermine (Ganztag/Halbtag/Abendkurs/Wochenende); flexible Selbstlernphasen und externes Praktikum bleiben bewusst aussen vor.
* Zusaetzlich als schema.org courseSchedule (byDay + Start-/Endzeit) im courseInstance-JSON-LD - hilft Google Rich Results und KI-Suchmaschinen, den Unterrichtsrhythmus zu verstehen.

= 1.43.0 =
* Testzugang ueber die Ticketseite anfragen: interessierte Einrichtungen fordern einen Testzugang direkt auf der Ticketseite an; die Anfrage landet in Campus Connect und wird dort mit einem Klick freigegeben.

= 1.42.0 =
* Die Tarif-Karten auf /e-learning/ nannten den Gesamtpreis fuer 20 Beschaeftigte, hefteten aber "pro Person" darunter — die Teamsumme las sich damit wie ein Kopfpreis, also das 20-Fache des tatsaechlichen. Aus 99 € pro Person und Jahr (KomplettTicket) wurde auf der Karte "1.980 € pro Jahr · pro Person", aus 49 € (RollenTicket) "980 € pro Jahr · pro Person". Jetzt zeigt jede Karte den echten Kopfpreis je Monat: KomplettTicket 8,25 €, RollenTicket 4,08 €, PflichtTicket "ab 1,49 €" (Pauschale/Staffel, haengt an der Teamgroesse).
* Der Rechner ist an die Kopfpreise gekoppelt: der Erstaufbau zeigt den "ab"-Preis, nach Eingabe der Teamgroesse den EXAKTEN Kopfpreis (PflichtTicket sinkt 1,93 → 1,79 → 1,49; Komplett/Rollen bleiben konstant). Die grosse absolute Jahressumme faellt weg — sie schreckte nur ab, statt zu ueberzeugen.
* Reihenfolge der Karten: KomplettTicket links, PflichtTicket in die Mitte (Anker-Position), RollenTicket rechts. Nur die Schaufenster-Reihenfolge; die kanonische Sortierung in der Datenbank bleibt unangetastet.
* Kopfpreis = Teamsumme / Kopfzahl, weiterhin serverseitig gerechnet — im Browser wird kein Preis gerechnet, damit keine zweite Preis-Mathematik entsteht.

= 1.41.0 =
* Die Kursliste nannte die Stundeneinheit falsch: Der Code verglich hours_unit gegen 'stunden', in der Datenbank stehen aber 'Zeitstunden' (176 Kurse) und 'unterrichtsstunden' (5). Der Vergleich traf keinen von beiden, also stand bei ALLEN Kursen 'UE'. Ein Kurs mit 2 Zeitstunden (120 Min.) erschien damit als '2 UE' (90 Min.) - wir haben unsere Kurse oeffentlich kuerzer dargestellt, als sie sind. Bei Pflichtunterweisungen ist diese Zahl die Nachweisgrundlage.
* Neu je Kurs: die Regelwerke, auf denen er beruht, mit Fassung - z. B. 'Grundlage: TRBA 250 (Ausgabe November 2025) - BioStoffV (Fassung 2013)'. Das ist bewusst eine Tatsache, keine Pruefbehauptung: Campus Connect v3.171.0 hat 'Rechtsstand geprueft' aus 355 Kursinhalten entfernt, weil es ein Stempel war. Wer die Fassung nennt, sagt etwas Nachpruefbares - und ein Wettbewerber auf der 2018er TRBA 250 kann diesen Satz nicht schreiben.
* Quelle ist public_bundle_courses (Campus Connect v3.175.0); gepflegt wird unter Einstellungen > Kurse > Regelwerke und im Kursdialog.

= 1.40.0 =
* Der Preis auf den Ticket-Seiten sagt jetzt, WORAUF er sich bezieht. Bis hier stand dort "348,00 € / Jahr" — direkt neben einem Rechner, der auf 10 Beschaeftigte voreingestellt ist, aber ohne einen Halbsatz, der die beiden Zahlen zueinander ins Verhaeltnis setzt. Ein Erstbesucher las daraus "348 € pro Kopf" und rechnete sich das PflichtTicket bis zu 15-fach zu teuer. Tatsaechlich sind 348 € der Pauschalpreis fuer bis zu 15 Personen, also 1,93 € je Person und Monat — die Seite versteckte damit ausgerechnet ihr staerkstes Argument.
* Die Faktenbox nennt die Bezugsgroesse direkt am Einstiegspreis: "ab 348,00 € / Jahr — fuer die ganze Einrichtung, bis 15 Beschaeftigte".
* Die Variantenzeile bindet den Betrag an die Kopfzahl aus dem Rechner: "Gesamtpreis fuer alle 10 Beschaeftigten · entspricht 29,00 € / Monat", darunter "das sind 2,90 € pro Person und Monat".
* Neue Tabelle "So rechnet sich das" unter dem Rechner mit der vollstaendigen Staffel (bis 15 pauschal, 16-50, 51-150, ab 151 individuell). Die Staffel stand vorher NIRGENDS auf der Seite — die einzige Erklaerung war eine zugeklappte FAQ, die selbst keine Zahlen nannte.
* Der Rechner-Hinweis sagt jetzt ausdruecklich, dass der angezeigte Preis immer der Gesamtpreis fuers ganze Team ist und nicht mit der Kopfzahl multipliziert wird.
* Alles aus den Staffeln abgeleitet, nichts hartkodiert — und das ist keine Kosmetik: Nur das PflichtTicket hat ueberhaupt eine Pauschale. KomplettTicket (99 €/Person/Jahr) und RollenTicket (49 €/Person/Jahr) rechnen ab der ERSTEN Person pro Kopf und bekommen darum "pro Person"; ein hartkodiertes "fuer die ganze Einrichtung" waere dort falsch gewesen. Die Staffeltabelle rendert nur, wo es wirklich eine Staffel gibt.
* Bei genau einer Person entfaellt die Kopfpreis-Zeile: Sie wuerde nur den Monatsbetrag darueber wiederholen und beim PflichtTicket ausgerechnet die hoechste Kopfzahl der Staffel plakatieren, obwohl es bei einer Person keinen Pauschalvorteil zu zeigen gibt.
* Die neuen Textbausteine kommen wie Netto- und Steuerhinweis fertig formatiert vom Server. Im Browser wird weiterhin kein Preis gerechnet — sonst gaebe es eine zweite Preis-Mathematik, die auseinanderlaufen kann.

= 1.39.0 =
* Das Hero-Band auf den Ticket-Detailseiten laeuft jetzt randlos ueber die ganze Seitenbreite, statt im 1200-Pixel-Container zu stecken. Der Inhalt im Band bleibt dabei exakt buendig zum Rest der Seite (geprueft von 390 bis 1920 Pixel Breite).
* Zur Einordnung, warum das hier ueberhaupt Arbeit ist: Die Vorbildseite /foerdermoeglichkeiten/ steht auf Astras Full-Width-Template, ihr Container deckelt gar nicht erst — dort ist der Hero gratis randlos. Die Ticket-Seiten stehen auf dem normalen Container (1200 Pixel) und muessen ausbrechen.
* DIE FALLE dabei: 100vw zaehlt die Scrollbar mit, 100% nicht. Auf Windows mit klassischer Scrollbar ragt das Band dadurch rund 15 Pixel ueber den Viewport und erzeugt Querscroll auf jeder Ticket-Seite. Dagegen steht html{overflow-x:clip} — bewusst clip und NICHT hidden: hidden macht das Element zum Scroll-Container und bricht damit die klebende Faktenbox und die Ankersprunge zum Preisrechner. clip kappt nur den Ueberstand und laesst beides heil. Untergrenze dafuer ist Safari 16; darunter bleibt der Querscroll, das ist bewusst in Kauf genommen.
* Verworfene Alternative: die drei Seiten auf das Full-Width-Template stellen (derselbe Mechanismus wie die Vorbildseite, ganz ohne vw und ohne globale Regel). Haette einen manuellen Handgriff je Seite gebraucht.

= 1.38.0 =
* Der Kopf der Ticket-Detailseiten traegt jetzt dieselbe Bildsprache wie die Orientierungsseiten /kurse/ und /foerdermoeglichkeiten/: ein Band mit demselben warmen Verlauf, Eyebrow "E-Learning-Ticket", Ueberschrift in Qurova und CI-Gruen, Lead in derselben Groesse. Inhaltlich fehlte hier nichts — Ueberschrift, Claim, Beschreibung, Leistungen und Faktenbox stehen seit 1.36.0 — es fehlte die Fassung: alles lag als nackter Text auf Weiss. Die weisse Faktenbox setzt sich jetzt vom Verlauf ab, statt weiss auf weiss zu stehen.
* BEWUSST ANDERS als die Orientierungsseiten: kein zentrierter, luftiger 80-Pixel-Hero und keine CTA-Buttons im Kopf. /kurse/ und /foerdermoeglichkeiten/ sind Seiten zum Stoebern, dort braucht der Besucher zuerst Einordnung. Die Ticket-Seiten sind Entscheidungsseiten — wer hier landet, kam ueber /e-learning/ und will wissen, was drin ist und was es kostet. Ein hoher Hero schoebe Preis und CTA unter die Falz; die Faktenbox haelt beides schon oben, ein zweiter CTA im Kopf waere nur eine Dublette daneben.
* Kein Full-Bleed ueber den 100vw-Trick: der bricht in Containern mit overflow und erzeugt bei sichtbarer Scrollbar Querscroll. Das Band fuellt den Theme-Container und ist mit abgerundeten Ecken abgesetzt.
* Die Reihenfolge auf schmalen Schirmen bleibt wie mit 1.36.0 eingerichtet — die Faktenbox steht vor dem Fliesstext, Titel und Claim davor.

= 1.37.0 =
* Die Danke-Seite nach dem Kauf sagte die Unwahrheit: "Sie erhalten gleich zwei E-Mails". Die zweite gab es nie — das Passwort wurde mangels Platzhalter in der Vorlage verworfen. Seit Campus Connect v3.169.0 kommt EINE Mail, die Zugangsdaten und Team-Link zusammen enthaelt; der Text sagt das jetzt auch.
* Dazu der Hinweis, dass jede angelegte Person ihre Zugangsdaten automatisch bekommt und sofort startet: Die Kurse sind E-Learnings, es gibt keine Termine und keine Wartezeit.
* HINWEIS: 1.37.0 wurde seinerzeit nicht als Release ausgeliefert — die Korrektur war also bis 1.38.0 nicht live. Beide Versionen gehen mit 1.38.0 zusammen raus.

= 1.36.0 =
* Die Ticket-Detailseiten bekommen die Struktur der Kursdetailseiten: zweispaltiger Hero mit Faktenbox "Auf einen Blick" (Zuschnitte, Kurse, Umfang, Laufzeit, "ab"-Preis), primaerer CTA "Preis fuer dein Team berechnen", "So laeuft's ab" in vier Schritten und ein Schluss-CTA nach der FAQ. Die Kennzahlen sind Spannen (z. B. "11-24 Kurse"), weil das PflichtTicket je Zuschnitt unterschiedlich gross ist — eine einzelne Zahl waere fuer die meisten Zuschnitte falsch. Auf schmalen Schirmen rutscht die Faktenbox vor den Fliesstext, Titel und Claim bleiben aber davor.
* Die Variantenbeschreibung wird auf der Ticket-Seite NICHT mehr gerendert. Es ist der WooCommerce-Produkttext ("Was du kaufst ... So geht es nach dem Kauf weiter ..."); auf einer Produktseite steht er allein und ergibt Sinn, auf der Ticket-Seite stapelten sich vier davon, zu 98 % wortgleich — rund 5.500 Zeichen Wiederholung. Denselben Inhalt erzaehlt "So laeuft's ab" jetzt einmal. Auf den Produktseiten bleibt der Text unveraendert.
* Neu: ein sichtbarer Hinweis je Variante aus dem neuen Feld course_bundles.public_note (Campus Connect v3.167.0) — z. B. welche Themen noch produziert werden. Erscheint ueber der Kursliste. BENOETIGT Campus Connect v3.167.0; aeltere Staende liefern das Feld nicht, dann bleibt der Hinweis einfach aus.
* "So laeuft's ab" schliesst eine Luecke: Diese Information stand bisher nur in den Produktplan-Texten (die das Plugin nicht rendert) und in der Willkommensmail — also erst NACH dem Kauf, waehrend genau das die Frage davor ist.

= 1.35.0 =
* Sichtbares FAQ-Accordion auf den Ticket-Detailseiten. Das FAQPage-Schema kam schon mit v1.34.0, die Fragen standen aber nirgends auf der Seite — Google verlangt ausdruecklich, dass ausgezeichnete FAQ-Inhalte sichtbar sind. Folgenlos war das nur, weil die Fragen bis Campus Connect v3.165.0 gar nicht gepflegt werden konnten; jetzt, wo sie hinterlegt sind, muss beides zusammen raus. Sichtbare Ausgabe und Schema kommen aus derselben Funktion und koennen nicht auseinanderlaufen. <details>/<summary> statt JavaScript: laeuft ohne Skript und ist auch zugeklappt fuer Crawler lesbar.
* WooCommerce-Hinweis "Kein Livento-Tarif" nennt jetzt ALLE Bedingungen. Er riet bisher nur dazu, die Variante "oeffentlich zu schalten" — die Website verlangt aber zusaetzlich, dass die Bundle-Ausgabe AKTIV ist, und das ist ein anderer Schalter in einem anderen Dialog (Kursbundles -> Variante -> Bearbeiten -> "Bundle-Ausgabe aktiv"). Wer nur die Freischaltung setzte, wurde vom Hinweis zu genau dem Schritt geschickt, den er schon gemacht hatte. Betraf real zwei fertig eingerichtete RollenTicket-Varianten.
* KORREKTUR zum Changelog von 1.34.0: Dort steht, Rank Math habe die Ticket-Seiten als Article deklariert und das Plugin raeume diesen Widerspruch weg. Das trifft nicht zu — der Befund stammte aus einer veralteten Seiten-Cache-Kopie (WP-Optimize). Ein frisches Rendering zeigt, dass Rank Math auf diesen Seiten nur eine BreadcrumbList ausgibt. Das Entfernen von Article/BlogPosting bleibt als Absicherung im Code, ist derzeit aber wirkungslos. Der echte Schema-Fehler (fixer Preis im Product statt AggregateOffer) war real und ist mit 1.34.0 behoben.

= 1.34.0 =
* SEO fuer die Ticket-Detailseiten (/e-learning/<slug>/): Diese Seiten hatten bisher WEDER Title (der Browser zeigte das rohe URL-Kuerzel "pflicht-ticket") NOCH Meta-Description, Canonical, og-Tags oder eine H1-Ueberschrift. Ursache: Die SEO-Logik des Plugins haengt am ?kurs=-Gate und hat diese Seiten nie erreicht — sie sind, anders als die Kursdetailseiten, echte WordPress-Seiten. Neu erkennt ein eigener Hook sie am Seiten-Slug (Seiten-Slug == Familien-Slug ist ohnehin Pflicht) und setzt Title, Meta-Description, Canonical und og-Tags aus public_tariffs.
* Die gepflegten "Leistungen" (highlights) erscheinen jetzt auch auf der Detailseite — bisher wurden sie nur auf der Uebersicht /e-learning/ gerendert, obwohl sie je Ticket vollstaendig hinterlegt sind. H2 ist zu H1 geworden.
* Neue Spalte meta_title in Campus Connect (Migration v3.164.0) fuer einen suchtauglichen Titel; leer bedeutet Rueckfall auf "{Name} | Livento". BENOETIGT Campus Connect v3.164.0 — aeltere Staende liefern die Spalte nicht, dann greift der Rueckfall.
* Schema korrigiert: Die Seite sendete zwei widerspruechliche JSON-LD-Bloecke — Rank Math deklarierte sie als Article, das Plugin separat als Product mit FIXEM Preis, obwohl der Preis staffelabhaengig ist. Jetzt ein Product mit AggregateOffer (lowPrice aus price_from, also aus derselben Berechnung wie der sichtbare Preis), dazu FAQPage und BreadcrumbList im Rank-Math-@graph; der Article-Knoten entfaellt auf diesen Seiten. Die letzte Brotkrume zeigt den Ticketnamen statt des rohen Slugs.
* Der Einstiegspreis ("ab X EUR / Jahr") steht jetzt sichtbar im Seitenkopf — sonst waere lowPrice im Schema ein Preis-Mismatch zur Seite.
* Zu jedem Preis wird zusaetzlich der Nettobetrag ausgewiesen (Einrichtungen kalkulieren netto, die Kasse bucht brutto). Berechnet serverseitig im REST-Format, damit es keine zweite Preis-Mathematik im Browser gibt.
* Durchgaengig Du-Form: Der Angebotsrechner siezte ("Wie viele Beschaeftigte haben Sie?"), waehrend direkt daneben geduzt wurde.

= 1.33.0 =
* Tarif-CTA-Buttons in CI-Gruen (#004D33) statt Petrol; der stoerende Hover-Farbwechsel wurde entfernt (Hover behaelt dieselbe Farbe). Standard-Basis der Tarif-Detailseiten von "selbstlernkurse" auf "e-learning" geaendert — die "Kurse & Details ansehen"-Links zeigen jetzt auf /e-learning/<slug>/ (per Shortcode-Attribut base="…" weiterhin ueberschreibbar).

= 1.32.0 =
* Warenkorb-Zaehler im Website-Header: Der Header lauscht auf ein lv:cart-Event (detail.count). Weil die Tickets ueber einen Link (?add-to-cart) und einen Seiten-Reload in den Warenkorb kommen — nicht per AJAX — feuerte das Event nie und der Zaehler blieb leer. Das Plugin sendet lv:cart jetzt beim Aufbau jeder Seite mit dem echten Warenkorbstand (und zusaetzlich bei WooCommerce-AJAX-Add/Remove). count = Anzahl Positionen im Warenkorb. Rein additiv, kein Eingriff in den Kauffluss.

= 1.31.0 =
* Tarifpreise werden als Bruttopreise inkl. MwSt ausgewiesen (einheitlich mit WooCommerce, wo der eingegebene Preis der Kundenpreis ist). Die Betraege bleiben unveraendert — nur der Steuerhinweis wechselt von "netto zzgl. USt" auf "inkl. MwSt" (Angebotsrechner, Karten, Detailseiten, Fusszeilen). USt-freie Tarife zeigen weiterhin "USt-frei". Der Warenkorbpreis (yearly_net) bleibt unveraendert.

= 1.30.0 =
* Tarife heissen jetzt Tickets: Wegen einer Namenskollision mit einem Wettbewerber wurden die Tariffamilien umbenannt — PflichtStart -> PflichtTicket, PflegeKomplett -> KomplettTicket, RollenPlus -> RollenTicket (FunktionsbereichPlus entfaellt, laeuft als RollenTicket weiter). Betrifft nur Texte/Beispiele im Plugin; Namen, Schluessel und Slugs kommen live aus Campus Connect. NACH DEM UPDATE: WordPress-Tarif-Unterseiten auf die neuen Slugs (pflicht-ticket, komplett-ticket, rollen-ticket) umstellen und im Shortcode family="pflichtticket|komplettticket|rollenticket" setzen; alte Seiten-Slugs per 301 weiterleiten.

= 1.29.1 =
* Tarif-Zuordnung kommt jetzt aus Campus Connect: Das Plugin erkennt ein Tarif-Produkt an der Produkt-ID, die dort am Bundle hinterlegt ist (course_bundles.wc_product_id). Vorher musste die Variante zusaetzlich im Produkt ausgewaehlt werden — was beim Einrichten gar nicht ging, weil das Auswahlfeld nur bereits oeffentliche Varianten kennt, eine Variante aber erst mit eingetragener Produkt-ID oeffentlich werden kann. Das Auswahlfeld bleibt als manueller Notnagel erhalten; das Produkt-Backend zeigt jetzt an, ob und als welcher Tarif ein Produkt erkannt wurde.
= 1.29.0 =
* SLK-Tarife verkaufbar: Neue Shortcodes [livento_tarife] (drei Tariffamilien-Karten + Angebotsrechner) und [livento_tarif family="..."] (Setting-Varianten mit vollstaendiger Kursliste: Kursnummer, Umfang, Module, Lektionen, Zertifikat). Daten aus der Supabase-View public_tariffs und der RPC public_bundle_courses, gecached wie der Kurskatalog.
* Staffelpreise: Der Preis richtet sich nach der Beschaeftigtenzahl (pauschal je Einrichtung, pro Nutzer mit Mindestbetrag, oder individuelles Angebot). livento_cc_calc_price ist die EINZIGE Preisberechnung - sie speist Tarifkarte, Angebotsrechner (per REST, keine Preis-Mathematik im Browser) UND den WooCommerce-Warenkorbpreis.
* WooCommerce: Produktfeld "Livento-Tarif" (_livento_bundle_id), Warenkorbmenge = Anzahl Beschaeftigte, dynamischer Preis aus der Staffel, "ab X EUR / Jahr" statt Platzhalterpreis, Firma als Pflichtfeld im Checkout, Kursliste unter der Produktbeschreibung, Hinweis auf das Team-Onboarding auf der Danke-Seite.
= 1.28.0 =
* Sicherer dynamischer WooCommerce-Thank-you-Redirect: Nur vollstaendig aus demselben angemeldeten Campus-Lernwelt-Checkout stammende Warenkoerbe werden zur erlaubten Campus-Domain zurueckgeleitet. Regulaere, gemischte, fehlgeschlagene, stornierte und erstattete Bestellungen bleiben auf der WooCommerce-Bestaetigung.

= 1.27.0 =
* Kurse-Förder-Tags selbst verwaltbar: Neuer Abschnitt "Kurse-Förder-Tags" im Tab "Förderprogramme" — eigene Tags fuers "Kurse-Förder-Tag"-Dropdown anlegen/umbenennen/entfernen (Bezeichnung + optionaler Slug). Gespeichert in der Option livento_cc_funding_tags, gemerged mit den 9 Standard-Werten. Out-of-the-box vorbelegt mit "Anpassungsqualifizierung". Hinweis: Ein eigener Tag filtert nur dann Kurse, wenn Campus Connect denselben funding-Wert kennt — sonst dient er als reines Label/Verlinkungsziel.

= 1.26.1 =
* FIX Kursliste: gruener Vollbreite-Balken ueber dem Widget. Ursache: manche Themes geben generischen <section>/<header>-Tags einen markenfarbenen Vollbreite-Hintergrund. Wrapper auf neutrale <div> umgestellt + defensiver CSS-Reset (background/border/padding 0) auf .lvk-kursliste.

= 1.26.0 =
* Kurslisten fuer Landingpages: neuer Shortcode [livento_kursliste] + Admin-Tab "Kurslisten". Je Google-/Meta-Ads-Kampagne eine benannte, kriterienbasierte Kursliste zusammenstellen (Zielgruppe/Thema/Format/Anerkennung + Titel-Stichwort, plus Ueberschrift/Sortierung/Spalten/CTA) und als eigenstaendiges Widget einbinden. Die Liste fuellt sich automatisch aus dem Katalog. "Betreuungskraefte" ueber die Zielgruppe, "Pflichtfortbildungen" ueber das Titel-Stichwort (kein eigenes Facet). Optionaler "Alle ansehen"-Button als Deep-Link in den gefilterten Katalog. Auch ad-hoc per Attributen nutzbar.

= 1.25.0 =
* Lead-Tracking: Kurs- und Förderberater pushen bei erfolgreichem Lead ein GTM/GA4-Event in window.dataLayer — {event:'generate_lead', lead_type:'anfrage', lead_source:'kursberater' bzw. 'foerderberater'}. Greift beim nativen Lead-Formular (Webhook konfiguriert); für GTM/GA4 muss der Container auf der Seite eingebunden sein.

= 1.24.0 =
* CRO-Faktenbox "Auf einen Blick" auf der Kurs-Einzelseite: sticky rechte Spalte (Desktop) bzw. Block direkt unter dem Intro (Mobile). Buendelt Format, Dauer/Umfang, Abschluss, naechsten Start und Kosten mit Foerder-Pruef-Link, "Jetzt anmelden" und "Kostenlose Beratung" above the fold. Ersetzt die alte Faktenliste und den oberen CTA-Cluster (keine Dublette).
* Neues Datenfeld "Abschlussbezeichnung" (certificate_title) aus Campus Connect -> Zeile "Qualifiziertes Zertifikat '...'" (+ RbP-Punkte, falls gepflegt). Umfang nutzt wieder total_hours/hours_unit (in der View re-exponiert).
* FIX "Aufbau & Module": Sektion wird nur noch ausgegeben, wenn echte Modulinhalte (Beschreibung oder Lektionen) vorhanden sind -- kein leerer Block mehr; erstes Modul standardmaessig geoeffnet.

= 1.23.0 =
* "Umfang" auf der Kurs-Einzelseite kommt jetzt aus total_hours + hours_unit (UE bei "unterrichtsstunden", sonst "Std."); duration_minutes nur noch als Fallback (ohne "ca."-Praefix).

= 1.22.0 =
* Detail-Fixes Kursseite: (1) <title> = nur "{Kursname} | Livento" (Format/Datum + 65-Zeichen-Kuerzung raus, die kappte das Startdatum mittendrin -> "· 3."). (2) og:image-Metadaten ans Kursbild angeglichen -- Rank Math gab Breite/Hoehe/Alt/Twitter-Bild weiter vom Default-Logo aus, weil nur die Bild-URL ueberschrieben war; jetzt og:image:alt/twitter:image/secure_url = Kursbild, og:image:width/height/type weggelassen (verhindert falsches Social-Cropping). (3) Body-Klasse "lvk-course-detail" auf der Kurs-Detailroute.

= 1.21.0 =
* SEO-Dedup: Kurs-Detailseiten fuettern jetzt Rank Math (canonical/description/title/robots/opengraph/json_ld) statt parallel eigene Tags -> genau EIN kurseigenes Canonical/og:url; behebt die /kurse/-Dublette ("kanonische URL = /kurse/") in der Search Console. Zusaetzlich BreadcrumbList (Start > Kurse > Kursname), Course.offers.category=USt-frei und CourseInstance.courseWorkload. Ist Rank Math nicht aktiv, gibt das Plugin die Tags wie bisher selbst aus.

= 1.20.0 =
* CRO: Kursdetailseite. Above-the-fold-CTA-Cluster ("Jetzt Platz sichern"), mobiler Sticky-CTA, Foerder-Hinweis am Preis (bei AZAV/Foerderung), kompakte Trust-Zeile, Plaetze-/Knappheitsanzeige, wiederholter CTA-Block am Seitenende. Neue Einstellung "Beratung/Rueckruf-URL" (leer = Sekundaer-Button aus).

= 1.19.0 =
* Kein eigener Plugin-Footer mehr auf den Detailseiten (Kurs + Foerdermoeglichkeit) -- die Copyright-/Impressum-/Datenschutz-Zeile war eine Dublette zum seitenweiten WordPress-Footer.

= 1.18.0 =
* SEO: Redaktionelle Meta-Description (Fallback: Beschreibung) + FAQ-Block mit schema.org/FAQPage-JSON-LD auf den Kurs-Detailseiten. Beide Felder kommen aus Campus Connect (public_offerings).
= 1.17.0 =
* FIX: Lead-Versand schlug mit 403 fehl (Session-nonce im REST-Kontext) -> kam nie bei GHL an. nonce entfernt, stattdessen Honeypot. Neuer Admin-Button "Webhook testen". Durchgaengig Du-Ansprache. Kein blaues Fokus/Active mehr auf Auswahl-Buttons.
= 1.16.0 =
* Lead-Formular: Telefonfeld + Pflicht-Einwilligung.
= 1.15.0 =
* Ein-Button-Lead-Formular -> GHL Inbound-Webhook.
