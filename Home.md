# Leitfaden: Mit der Datenbanksoftware ConedaKOR Daten erfassen, verwalten und durchsuchen

## Zielgruppe des Leitfadens

Dieser Leitfaden richtet sich an Nutzer_innen, die ihre Daten mit der Software ConedaKOR erfassen, verwalten und speichern möchten. CondeaKOR erlaubt ein granulares Rechtemanagment, das zwischen der Administration, dem Eingeben und Editieren von weiteren Datensätzen sowie schließlich der Suche in der Datenbank unterscheidet. Diese Rollen werden als _Administrator\_in_, _Editor\_in_ und _Nutzer\_in_ bezeichnet.

Eine erste Übersicht zu Struktur und Funktionen von ConedaKOR bieten außerdem diese Videos:

* [Link]() A
* [LINK]() B
* [LINK]() C

Um ConedaKOR zunächst einmal auszuprobieren, bietet sich ein Betrieb in einem Dockercontainer und nur für einen Single-Account an. Dies wird im Video &A erläutert. Für den regulären Betrieb mit mehreren Nutzer-Accounts ist jedoch die Installation notwendig. Sie wird in der [Dokumentation für $Admins]() erläutert und erfordert gewisse Grundkenntnisse in &&&&&&.

## Was ist die Idee von ConedaKOR?

ConedaKOR ist eine Software für die Archivierung, Verwaltung und Recherche von Bild- und Metadaten auf einer gemeinsamen, webbasierten Oberfläche. Konzeptuell ist ConedaKOR als Graphdatenbanksystem realisiert. Das bedeutet, in der Datenbank werden die eingegebenen Informationen als Entitäten und Beziehungen zwischen Entitäten verwaltet. Dabei sind die Entitäten Knoten und die Beziehungen Kanten in einem gemeinsamen Graph. 

Dank dieser Struktur kann sehr einfach z.B. zwischen einem Objekt als eine Entität eines Typs und z.B. den verschiedenen Abbildungen dieses Objekts als Entitäten eines weiteren Typs unterschieden werden. Ebenso können ein Konzept (z.B. ein Theaterstück, ein Typus, ein Motiv) und seine Realisierungen (Aufführungen eines Theaterstücks, Belegexemplare eines Typus, Anwendung des Motivs in einer Geschichte, einem Bild) getrennt angelegt und verwaltet werden. Die Entitäten werden dann mit einer Beziehung so verbunden, dass ihr Zusammenhang klar wird (etwa: B zeigt A, B gehört dem Typ A an; B ist Teil von A). Durch die Hinzunahme weiterer Entitäten und Entitätstypen entsteht so ein Geflecht aus Beziehungen, das nicht nur Informationen zur einzelnen Entität liefert, sondern auch ein interaktives Navigieren durch die Datenbank ermöglicht. Die Datenbank ConedaKOR basiert also auf einem System virtueller Entitäten, die durch Relationen miteinander verbunden sind.

Im Graphmodell von ConedaKOR sind diese Entitäten und Relationen typisiert, d. h. übergeordneten Typen zugeordnet. Dadurch können die möglichen Verknüpfungen im Graphen so gesteuert werden, dass keine unlogischen, fehlerhaften Angaben die spätere Nutzung erschweren. Dank weiterer freier Attribute können die Entitäten, mit zusätzlichen Informationen angereichert werden. Auch die Referenzierung auf kontrollierte Vokabulare, Normdaten oder Wikidata ist möglich (Video $C).

### Zur Geschichte der Software und ihren besonderen Stärken

ConedaKOR ist anfänglich aus einem konkreten Anwendungsfall, der Organisation der Bilddatenbank des kunstgeschichtlichen Instituts der Goethe Universität Frankfurt, heraus entwickelt worden. Anschließend wurde die Software auch von anderen Institute der Kunstgeschichte und benachbarten Fachdisziplinen eingesetzt. ConedaKOR ist dabei aber keine Datenbanklösung für die Kunstgeschichte, sondern eine Software mit der ganz unabhängig vom Inhalt und der Fachrichtung Daten erfasst und verwaltet werden können. Besonders gut unterstützt ConedaKOR erstens die Verwaltung von Daten, zu denen es Abbildungen (oft mehr als eine) gibt, und zweitens die Verwendung von Normdaten, die Einbeziehung von Schemata und die Interaktion mit Wikidata.

Für Projekte, in denen es besonders auch um die Arbeit mit Abbildungen geht, bietet ein Blick in den speziell für das kunstgeschichtliche Institut Frankfurt entwickelten [Leitfaden]() weitere Anregung zur Konfifuration von ConedaKOR und der Datenmodellierung.

## Erste Orientierung GUI und Grundfunktionen

### _Graphical User Interface_ (GUI)
Das GUI von KOR setzt sich zusammen aus dem Navigationsmenü am linken Bildschirmrand und dem Hauptfenster der jeweils ausgewählten Funktion im
zentralen Bildschirmbereich. Oben rechts über dem Hauptfenster befindet sich die Anmeldung. Die Zusammensetzung der Funktionen im linken Bildschirmbereich richtet sich danach, über welche Rechte man verfügt (Adminstrator_in, Editor_in oder User_in). Allen gemeinsam sind links Funktionen zur Steuerung der Suchen, eine Zwischenablage und Hinweise zur Software und den Nutzungsbedingungen, ebenso wie Möglichkeit oben rechts nach dem Einloggen das eigene Profil anzupassen.

Alle weitere Schaltflächen werden im Leitfaden im Zusammenhang mit den Funktionen erläutert.

### Allgemeine Symbole zur Bedienung

  * Erfolgreiche Operationen werden durch ein graues Feld über dem Hauptfenster mit der Beschreibung des erfolgreichen Vorgangs bestätigt.
  * Einige Fehler (u.a. Angaben im falschen Format, etc.) werden durch ein rotes Feld mit einer Fehlerbeschreibung gekennzeichnet.
  * Durch das Symbol ![Plus-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-plus.png) werden weitere Such- oder Eingabeoptionen bzw. Verknüpfungen hinzugefügt.
  * Durch das Symbol ![Minus-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-minus.png) werden Optionen wieder entfernt bzw. Objekte gelöscht.
  * Das Symbol ![x-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-x.png) löscht die entsprechende Entität oder Verknüpfung.
  * Das Symbol ![Pen-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-pen.png) öffnet die Eingabemaske der Entität bzw. der Verknüpfung zum Bearbeiten.
  * Über das Symbol ![Zwischenablage-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-map-on.png) lässt sich die Entität in der Zwischenablage speichern.
  * Das Symbol ![Entity-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-entity.png) dient zur Markierung einer Entität als ‚Aktuelle Entität‘.

## Die Datenbank anlegen und grundlegend konfigurieren

Das generelle Verhalten von ConedaKOR kann nur von Administrator\_innen festlegt werden. Die dazu vorgegebenen verschiedenen Funktionen finden sich unter der Überschrift _Admin_ im linken Bildschirmbereich.

### Allgemeine Einstellungen

Die allgemeinen Einstellungen sind in vier Kategorien eingeteilt, mit denen die Datenbank a.) für das jeweilige Projekt personalisiert, b.) die Servereinstellungen abgestimmt, c.) die Funktionen für die Benutzer\_innen angepasst, d.) die Hilfetexte spezifisch ergänzt werden.

#### Personalisierung des Projekts 

Unter **Seitenbetreiber** finden sich Optionen zum Branding der Installation:

* **_Name_**: Der Name der Institution oder Person, die für diese Installation und deren Inhalte verantwortlich ist.
* **_Mailadresse_**: Diese Adresse wird vom System als Absenderadresse verwendet und dient außerdem als Zieladresse für den Navigationspunkt „Einen Fehler melden“.
* **_Text für die Nutzungsbedingungen_** legt den Inhalt der Seite fest, die über den Navigationspunkt „Nutzungsbedingungen“ erreichbar ist.
* **_Text für das Impressum_** legt den Inhalt der Seite fest, die über den Navigationspunkt „Impressum / Datenschutzerklärung“ erreichbar ist.

#### Verbindung mit dem Server

Unter **Server** muss die exakte URL angegeben werden, unter der diese Installation betrieben wird:

* für **_Protokoll_** ist zwischen ‚http‘ und ‚https‘ zu wählen.
* **_Server_** entspricht dem DNS Namen der Installation.
* der **_Port_** ergibt sich im default aus dem Protokoll (‚http -> 80‘, ‚https -> 443‘), dies kann aber individuell abgewandelt werden.

#### Verhalten von ConedaKOR

Unter *Anwendung* kann das Verhalten von ConedaKOR angepasst werden:

* die _Voreingestellte Sprache_ wird für Besucher*innen ohne Anmeldung und neue Benutzer*innen angewendet.
* nach erfolgreicher Anmeldung wird der Benutzer*innen auf die _Standardseite nach dem Login_ weitergeleitet. Der/die Benutzer*in hat in seinen/ ihren Profileinstellungen die Möglichkeit dies zu ändern.
* _Maximale Größe für Download von Gruppen im Vordergrund in MB_: Gruppen aller Art lassen sich als Zip-Datei herunterladen. Erreicht die voraussichtliche Größe der Datei diesen Wert, so wird sie im Hintergrund erzeugt und der Benutzer erhält eine Email, wenn die Datei bereit steht.
* die _Maximale Dateigröße für Uploads_ legt fest, welche Größe hochgeladene Medien maximal haben dürfen.
* über _Anzahl der vorgehaltenen aktuellen Entitäten_ kann die Länge der Historie der aktuellen Entitäten im Sitzungsbereich angepasst werden.
* _Primäre Verknüpfungen_ und _Sekundäre Verknüpfungen_ bilden gemeinsam die Beschriftung von Medien in Galerie-Ansichten (etwa unter „Neue Einträge“). Die über diese Relationen Verknüpften Entitäten werden unter dem Medium angezeigt.
* über _Titel der Willkommensseite_ und _Text der Willkommensseite_ lässt sich der Begrüßungstext der Willkommensseite ändern.

#### Hilfefunktionen anpassen

Unter *Hilfe* können für einzelne Seiten von ConedaKOR individuelle Hilfetexte eingebunden werden. Diese Hilfe ist für Benutzer*innen über das ‚Fragezeichen‘ in der oberen rechten Ecke erreichbar.

* wenn _Genereller Hilftetext (/static/help)_ befüllt wird, wird ein zusätzlicher Navigationspunkt „Hilfe“ eingeblendet, der zu einer Seite mit diesem Inhalt führt.
* die anderen Punkte sind sind nach der jeweiligen Seite benannt.

## Die Struktur der Daten anlegen

### Strukturelemente

Als Graphdatenbank verwaltet ConedaKOR die Informationen als Knoten (Entitäten) und Kanten (Beziehungen). Die Entitäten können verschiedenen Entitätstypen zugeordnet werden, für die jeweils ein spezifisches Set von Eigenschaften festgelegt wird. Die Verwendung der einzelnen Beziehungen kann ebenfalls auf bestimmte Entitätstypen eingeschränkt werden. Auf diese Weise wird die Eingabe der Daten mit Regeln versehen und entsprechend ihre spätere Abfrage erleichtert.

### Entität und Entitätstyp

#### Definition und Erklärung

In ConedaKOR entsprechen die Entitäten den virtuellen Erscheinungsformen der auch real voneinander zu unterscheidenden Gegenstände oder Kategorien wissenschaftlicher Arbeit (z. B. Werk, Abbildung, Urheber_in, Sekundärliteratur).

Entitäten sind die Träger von Informationen, die auf zweierlei Art und Weise angezeigt werden: 
* I. als Eigenschaften der einzelnen Entität (hier kann man auch von Metadaten sprechen)
* II. durch die Verknüpfungen zu anderen Entitäten

Mit dem Entitätstyp werden in CondeaKOR die Entitäten typisiert. Das Verhältnis zwischen Entitätstyp und Entität entspricht somit dem einer Formatvorlage und dem konkreten Text. 

#### Entitätstyp anlegen und verändern

#### Grundlegende Vorgehensweise

Nur Administrator\_innen können Entitätstypen anlegen, verändern und löschen. Am linken Bildschirmrand unter der Überschrift _Create_ finden sich Funktionen zum Anlegen und Verwalten der Entitätstypen. ConedaKOR bietet per _default_ bereits den Entitätstyp _medium_ an, mit denen die Verwaltung von Abbildungen (etwa zu einem Werk, einem Objekt, einem Konzept) unterstützt wird. Dieser Typ kann nicht gelöscht, aber umbenannt werden. Im zentralen Bildschirmbereich öffnet sich ein Fenster, das alle für die Datenbank erzeugten Entitätstypen auflistet (zu Beginn findet sich hier nur _medium_). 

Die wesentliche Funktionen werden über Icons aufgerufen:

* ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif) öffnet ein Formular zum Anlegen eines neuen Entitätstyps 

* ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif) führt zur Bearbeitung eines vorhandenen Typs 

* ![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif) löscht unwiederuflich einen vorhandenen Entitätstyp und aller diesem Typ zugewiesener Entitäten 

Die Icons ![Three bars](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/three_bars.gif) und ![Globe](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/globe.gif) ermöglichen die Erweiterung um weitere Felder und Funktionen, wie es weiter unten unter [Felder definieren] beschrieben ist.

#### Obligatorische Felder und ihre Benennung

Jeder Entitätstyp muss eine individuelle Bezeichnung (_Name_) erhalten, die stets auch im Plural (_Name im Plural_) eingegeben wird. Diese Bezeichnung wird für alle Nutzer\_innen sichtbar und ermöglicht ihnen die Orientierung in der Datenbank.
Dagegen ist die optionale _Beschreibung_ nur für die Administrator\_in sichtbar und soll ihre Arbeit unterstützen.

#### Optionale Felder

ConedaKOR bietet im Default weitere Felder an, die eine Anpassung der Entitätstypen an die jeweiligen Inhalte der Datenbank ermöglichen. 

* _Tagging_ : Über _Tagging_ lässt sich festlegen, ob der Entitätstyp über ein spezielles Recht von Benutzer\_innen getaggt werden können. Hierzu sind dann keine Rechte zum Bearbeiten notwendig. Weiterhin können die _Voreingestellte Bezeichnung für Datierungen_
und die Feldbeschriftungen für den Namen und den eindeutigen Namen der Entitäten
gesetzt werden.

* _Schema_ und _Schema URL_ : Hiermait kann eine Kategorisierung vorgenommen werden, wenn etwa gleichnamige Typen aus verschiedenen Schemata (zum Beispiel CIDOC CRM) zum Einsatz kommen sollen. Wenn ein oder mehrere ‚Stammtypen‘ angegeben werden, kann eine Hierarchie von Entitätstypen erzeugt werden. Diese Struktur wird dann über die Schnittstellen mit ausgegeben. Dabei können Entitätstypen als ‚abstrakt‘ festgelegt werden und erfüllen damit eine Funktion zur hierarchischen Gliederung der Entitätstypen. Entprechend können zu "abstrakten" Entitätstypen auch keine Entitäten angelegt werden.

#### Neue, eigene Felder definieren

Für einen Entitätstyp lassen sich beliebig viele Felder anlegen, die eine weitere Anpassung an die spezifischen Bedarfe der jeweiligen Datenbank ermöglichen. Alle diese Felder werden für die Editor\_innen beim Anlegen und Ändern von zugehörigen Entitäten sichtbar und können je nach Wunsch auch für die Nutzer\_innen ausgespielt werden. 

Die Steuerung erfolgt über folgende Icon:

* ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif) ermöglicht das Anlegen eines Feldes
* ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif) führt zum Anpassen bestehender Felder
* ![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif) löscht das Feld unwiederuflich

Zum Anlegen oder der Bearbeitung eines Feldes öffnet sich ein spezifisches Formular, das eine detaillierte Konfiguration des Feldes erlaubt.

##### Feldtyp

Für jedes Feld muss der _Typ_ bestimmt werden, der einschränkt, welche Werte später bei der Eingabe zugelassen werden. 

Folgende Typen bietet ConedaKOR an:
* _string_: ein Text oder eine Zahl, die aber vom System nicht als Zahlenwert behandelt wird. der Text kann maximal §§ Zeichen lang sein und enthält keine Umbrüche, Kursiv-Setzungen oder ähnliches
*  _ISBN_: dieser Feldtyp ist für die Eingabe von ISBN Nummern ("$$$-$$$-$$$$") gedacht
* _multi-line text_: Eintrag eines mehrzeiligen Textes ist möglich
* _select_: $$$
* _regex_: erlaubt in einem zusätzlichen Feld einen [regulären Ausdruck](https://rubular.com/) einzugeben, mit dem die Eingabe validiert wird


##### Bezeichnung des Feldes

ConedaKOR bietet detaillierte Möglichkeiten, um für die Maschine und die die unterschiedlichen Nutzergruppen jeweils einen angepassten Namen für das selbe Feld zu vergeben. Damit können bei der Eingabe der Daten projekt-interne Begriffe zur Bezeichnung des Feldes verwendet werden, während für die Nutzer\_innen ein anderer Begriff angezeigt wird.

* _Name_: jedes neu angelegte Feld muss zunächst eine maschinenlesbare Bezeichnung erhalten. Dieser ist aus Kleinbuchstaben zu bilden und mehrere Wörter müssen per Unterstrich verbunden werden. 
* _Label_ / _Attributname bei Entität_: hier wird die Bezeichnung festgelegt, die später auf der Entitässeite angezeigt wird 
* _Label on edit form_ / _Anzeige im Bearbeitenformular_: ermöglicht eine weitere Bezeichnung anzugeben, die die Editor\_innen beim Eingeben und Bearbeiten des Feldes angezeigt bekommen 
* _Label on search form_ / _Anzeige im Suchformular_: steuert die Bezeichnung, die im Suchformular ausgegeben wird 
Weiterhin kann mittels _Bei Entität anzeigen_ bestimmt werden, ob das Feld und der eingegebene Wert auf der Entitätsseite angezeigt wird. Ohnehin werden auf den Enitiätsseiten pro Entität für die Nutzer\_innen nur jene Felder angezeigt, für die ein Wert eingegeben wurde.

##### Help text

Der Hilfetext kann genutzt werden, um Editor\_innen wie Nutzer\_innen weitere Informationen zu Inhalt und Bedeutung der Feldwerte im Bezug auf alle Entitäten des Enitätstyp zu geben.

##### Verhalten des Feldes

Mit drei Checkboxen wird die Anzeige der Felder und ihr Verhalten gesteuert:

* _is mandatory_: beim Anlegene iner Entität dieses Typs muss ein Wert angegeben werden, ansonsten kann der Eingabevorgang nocht abgeschlosssen werden
* _visible on entity page_ : nur bei einem Check der Box wird das Feld und der eingebene Wert angezeigt 
* _Identifier_:  Entitäten sind mit dem jeweiligen Feldwert über ‚/resolve//‘ auflösbar sind. Beispielsweise könnte eine Entität „Leonardo“ vom Typ „Person" mit einem Feld „gnd_id“, das als _Identifier_ typisiert ist, und Wert „118640445“ enthielte, über ‚/resolve/gnd_id/118640445‘ aufgefunden werden.

#### Generatoren definieren um Verlinkungen zu ermöglichen

Generatoren sind eine Möglichkeit, die Werte der Entitäten in Links und andere HTML-Snippets umzuwandeln. Damit ist es etwa möglich, den Wert "76353174" in einem Feld „viaf_id“ als Link zum Eintrag bei [Viaf.org](https://viaf.org/) anzuzeigen also als [https://viaf.org/viaf/76353174](https://viaf.org/viaf/76353174).

Die Symbole zum Anlegen ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif), Bearbeiten ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif) und Löschen ![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif) entsprechen in ihrer Funktion denen oben beschriebenen (s. [Neue, eigene Felder definieren])

Ein Generator benötigt eine maschinenlesbare Bezeichnung im Feld _Name_, die aus aus Kleinbuchstaben und Unterstrichen bestehen muss. Weiterhin musse eine _Generatorvorschrift_ eingefügt werden. Hier wird eine HTML-Vorlage angegeben, die mit Platzhaltern versehen werden kann. 

Um bei obigem Beispiel zu bleiben:

```html
<% if (entity.dataset.wikidata_id) { %>
   <a href="https://viaf.org/viaf/<%= entity.dataset.viaf_id %>" target="_blank">» Viaf</a>
<% } %>
```

Mit ``{{entity.dataset.<Feldname>}}`` kann also ein spezieller Feldwert eingesetzt werden. Das HTML-Attribut ``ng-if`` prüft zunächst, ob der Feldwert gesetzt ist und blendet das `a`-Element sonst aus.


#### Wikidata LookUp

$$$$

### Relationen und Verknüpfungen

#### Definition und Erklärung

Wie unter [Strukturelemente] beschrieben sind Relationen das zweite Element, mit denen Informationen in ConedaKOR strukturiert werden. Wiederum unterscheidet ConedaKOR dabei zwischen dem Typ der Realtion und der konkreten Ansetzung zwischen zwei Entitäten, der Verknüpfung. Auch die Relationen sind in ConedaKOR typisiert. Mit dem Anlagen einer Relation kann deren Benennung festgelegt und zudem justiert werden, welche Entitätstypen miteinander verbunden werden können. Dies führt zu einer gleichmäßigen Anwendung der Verknüpfungen wzwischen den Entitäten und der späteren konfliktfreien Suche in der Datenbank.

Die Verknüpfungen sind stets reversiv, das bedeutet die Verknüpfung der Entität A zu B kann ebenso von B zu A führen. Dies erfordert beim Anlegen der Relationen eine sprachliche Anpassungen, damit es verständlich bleibt (z: B. "ist Teil von" entspricht "hat Teil"). Ein und dieselbe Verknüpfung zweier Entitäten trägt also in der Ansicht einer der beiden entsprechend miteinander verknüpften Entitäten nicht eine identische Benennung, sondern diese richtet sich nach der jeweiligen Perspektive der Entität.

#### Relationen anlegen

Relationen können nur von Administrator\_innen angelegt, verändert oder gelöscht werden. Im linken Bildschirmbereich findet sich unter "Create" die Funktion _relations_.

Folgende Icons führen zu weiteren Funktionen:

* ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif): Anlegen einer weiteren Relation
* ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif): Bearbeitung einer Relation
* ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif): Unwiederufliches Löschen der Relation und aller in der Datenbank bereits vorgenommen Verknüpfungen dieser Relation.

#### Eigenschaften der Relation bestimmen

Die Relationen können über eine Anzahl von verpflichtenden und optionalen Feldern in ihren Eigenschaften an die Bedarfe der jeweiligen Datenbank angepasst werden.

##### Verpflichtende Felder

* _name_ /_Namen_: eine für den Menschen lesbare Bezeichnung (anders als sonst oft in ConedaKOR ist es nicht erforderlich Kleinbuchstaben und Unterstriche zu verwenden), mit der inhaltliche Beziehung von Entitätstyp A zu Entitätstyp B  ausgedrückt wird
* _Inversion_ / _Umkehrung_: Eine Bezeichnung, mit der die reversive Beziehung von B zu A beschrieben ist
* _Permitted type (from)_: hier wird über ein Dropdown Menü der Entitätstyp gewählt von dem aus die Relation erfolgt
* _Permitted type (to)_: über ein Dropdown Menü wird der Entitätstyp ausgewählt zu dem die Verbindung aufgebaut wird

##### optionale Felder

ConedaKOR unterstützt die Verwendung von Standards und Wikidata mit folgenden Funktionen:

* _Schema_: hier können gleichnamige Relationen aus verschiedenen Schemata (zum Beispiel CIDOC CRM) zum Einsatz kommen; beispielsweise kann hier "https://cidoc-crm.org/html/cidoc_crm_v7.1.2.html#P14" eingetragen werden, um die Property "P14 carried out by (performed)" von CIDOC CRM auf die Relation in der Datenbank anzuwenden.
* _ID_ und _Reverse_ID_: eröffnen die Einbeziehung von Information aus Wikidata indem die jeweilige Wikidata property und ihre Inversion einetragen werden (z.B.  [P170](https://www.wikidata.org/wiki/Property:P170) für creator und created by) 

Die Relationen können zudem untereinander in Hierarchien gegliedert werden, dazu können verwendet werden:
* _Stammtyp_ / _parent relation_: die hier angelegteHierarchie wird bei der Abfrage der Daten über die Schnittstellen relevant. Dabei ist darauf zu achten, dass die vom Stammtyp bereits eingeschränkte Kombinationen von erlaubten Entitätstypen durch die Relation nicht erweitert werden darf. Somit spielt die Hierarchie der Relationen mit der der Entitätstypen zusammen.
* _abstract_: diese Relation ermöglicht das Einfügen von Stufen in der Hierarchie, die selbst aber nicht als konkrete Verknüpfungen zwischen Entitäten angelegt werden können. Sie dienen nur der Gliederung in komplexen Datenmodellen.

---

## Daten eingeben

### Überblick

Die Dateinagbae erfordert die berechtigung als Editor\_in.

Daten werden in ConedaKOR in Entitäten und ihre Vernüpfungen gegliedert (s. dazu auch [Was ist die Idee von ConedaKOR?]()). Entitätstypen und vorgegebene Relationen unterstützen dabei, die einzelnen Entitäten und Verknüpfungen richtig anzulegen. Weil ConedaKOR anfänglich für den Aufbau einer Bilddatenbank entwickelt wurde, gibt es eine erweiterte Funktionalität zum Upload von Bildern, die dann stets dem Entitätstyp "Medium" zugeordnet werden.

#### Entität anlegen

Das Anlegen einer Entität wird über die Funktion _Entität anlegen_ / _Create Entity_ ausgelöst, die sich am linken Bildschirmrand findet. Im Dropdownmenü wird die gewünschte Entität ausgewählt und anschließend öffnet sich im zentralen Bildschirmbereich ein Formular, das alle Felder zur Eingabe von Werten des jeweiligen Entitätstyps enthält. Erst wenn die Eingabe vollständig ist, wird die Entität gepeichert. 

Sind alle verpflichtenden Felder ausgefüllt, aber anschließend muss die Eingabe unterbrochen werden, kann die Entität gespeichert werden (_save_) und zu einem späteren Zeitpunkt neu bearbeitet werden.

Jede neu angelegte Entität erhält eine UUID. Die UUID ist eine automatisch generierte Zeichenfolge, die die Entität eindeutig und persistent identifiziert. Anhand der UUID lässt sich die Entität also unabhängig von Veränderungen in den Feldern Titel/Name und die Entitätsnummer (im Falle von Medien) immer finden. Sie wird auf der Entitätsseite unter den Stammdaten aufgeführt und kann sowohl über die _Einfache Suche_ als auch die _Expertensuche_ eingegeben werden.

Wie die Felder zu befüllen sind, hängt ganz von der Konfoíguration der einzelnen Datenbank ab. Im günstigsten Fall wird die Eingabe durch Hilfetexte unterstützt, die von den Administrator \_innen angelegt werden können. Zusätzlich empfiehlt es sich eigene Handreichungen für die Editor\_innen zu verfassen.

#### Verknüpfungen erstellen

Sobald eine Entität vollständig angelegt und gespeichert wurde, kann sie verknüpft werden und erhält damit alle zusätzlichen Informationen. Auch die Einbeziehung von Abbildungen geschieht erst über die Verknüpfung einer Entität mit einer anderen vom Typ "Medium". 

Zum Anlegen der Verknüpfung wird die Ansicht der Entit geöffnet und das![Plus-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-plus.png)-Icon unter der Überschrift $ / _Verknüpfungen_ aufgerufen. Anschließend öffnet sich ein Formular, mit folgenden Funktionen:

* $ / _Relation_ : hier wird asugewählt welcher Relation die neue konkrete Verknüpfung der Entitäten angehören soll
* $ / _Entität_ : hier ist die Entität anzugeben, zu der die Verknüpfung führen soll, dabei wird die Suche nach der betreffenden Entität unterstützt, durch a) eine Suche nach Stichworten, b) eine Ansicht der zuletzt angesehenen Entitäten und c) einer Ansicht der zuletzt angelegten Entitäten
* _Weitere Eigenschaften_ _Hinzufügen_ : $ <!--- Bitte ergänzen -->
* _Datierung_ _Hinzufügen_ : ermöglicht genauere Angaben zur Datierung und ist besonders interessant für Datenbanken zu historischen und archäologischen Themen

Das Anlegen der Verknüpfung wird mit dem ![Sichern-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-sichern.png) abgeschlossen. 

#### Entität bearbeiten

Jede bereits vorhandene Entität kann jederzeit bearbeitet werden. Auf der Ansichtsseite der Entität wird über das Icon ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif) das Eingabeformular aufgerufen.

ConedaKOR vereinfacht die Dateneingabe zusätzlich, indem es am linken Bildschirmrand Funktionen anbietet, mit denen zuletzt eingegebene oder auch fehlerhaft eingegebene Entitäten leicht gefunden werden können.
Es sind die:

* _new entities_ / _Neue Entitäten_ : die $ zuletzt angelegten Entitäten <!--- @Moritz und @Thorsten: bitte Zahlenwert ergänzen --->
* _isolated entities_ / _Isolierte Enititäten_ : Entitäten, die keine Verknüpfungen aufweisen
* $ / _Ungültige Entitäten_ : $$ <!--- @Moritz und @Thorsten: worum geht es dabei? --->



<!--**Entitätsnummer**<br/>
KOR gibt zur Identifikation im Browser jeder Entität eine fortlaufende Nummer, diese wird in der Ansicht des ‚Mediums‘ angezeigt und ist im Adressfeld des Browsers sichtbar (kor.uni-frankfurt.de/blaze/#entities/**49413**). Über die Eingabe einer Nummer im Adressfeld gelangt man also auch zu der entsprechenden Entität ohne die Suchmaske bemühen zu müssen.-->




##  Eingabemasken der Entitätstypen


### Allgemeine Felder

  **Titel / Name**<br/>
Das Feld ‚Titel / Name‘ identifiziert die Entität eindeutig im System.
Ein Name kann so nicht zweimal in der Datenbank auftauchen.

* Upload $$


## In der Datenbank recherchieren


# Bildrecherche

Die Bildrecherche ist der $primäre Zweck der Datenbank ConedaKOR. Dabei soll das
Bildmaterial zu Gegenständen der kunsthistorischen Wissenschaft mit möglichst
umfassenden Informationen versehen und in entsprechend nachprüfbarer Weise
zugänglich gemacht werden. Besonders wichtig ist dabei die Ermöglichung
der gezielten Suche nach Abbildungen und deren eindeutige Identifizierung. Im
Folgenden sollen daher die Möglichkeiten zur Bildrecherche mit ConedaKOR
genauer erläutert werden.

Das System stellt mehrere Möglichkeiten zum Suchen und Finden von Abbildungen und Informationen
zur Verfügung. Je nach Zielsetzung der Recherche bieten sich unterschiedliche Strategien an. Grundsätzlich lässt sich zwischen der Suche über eine direkte Suchanfrage im Suchmenü, welche eine Ergebnisliste liefert, und der Navigation durch das System über die Entitäten und Verknüpfungen unterscheiden.


## Die Einfache Suche

Die Einfache Suche ist eine Ein-Feld-Suche. Das System sucht nach Übereinstimmungen
der Suchbegriffe im Namen einer Entität und in den Namen der verknüpften Entitäten.

Im Suchfeld können beliebig viele Begriffe kombiniert werden.
Bereits bei der Eingabe des Suchbegriffs wird im Feld darunter dessen Trefferanzahl angezeigt. Jeder gewählte Begriff kann über das ![X-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-x.png) wieder entfernt werden, um die Suche zu modifizieren.
Mit dem Befehl ‚zurücksetzen‘ startet eine neue Suchanfrage. Über das Menüfeld ‚Entitätstyp‘ lässt sich die Ergebnisliste auf einen bestimmten Typ einschränken. Dies bezieht sich nicht auf die Suchbegriffe, sondern dient nur als Filter für die Suchergebnisse.

$Change Die Eingabe „Caravaggio“ und der Typ ‚Alle‘ liefert demnach unter anderem:
  * Personen, die im Namen „Caravaggio“ tragen
  * Personen, die als Autor einer Literatur mit Namen „Caravaggio“ auftreten
  * Werke, die von einer Person mit Namen „Caravaggio“ geschaffen wurden
  * Werke, die aus einer Literatur mit Namen „Caravaggio“ stammen


**Zur Suchmaschine:**
  * KOR unterstützt eine ‚Und‘-Suche, eine ‚Oder‘-Suche ist nicht möglich.
  * Groß- und Kleinschreibung wird nicht berücksichtigt, ausgenommen sind jedoch Sonderzeichen!
  * Das System sucht auch nach unvollständigen Worten. Bsp.: Die Eingabe „Pica“ führt u.a. zu „Picasso“ und „Picabia“.

Zu empfehlen ist überdies die getrennte Eingabe der Suchbegriffe. Dies bedeutet,
dass jedes Wort einzeln und nicht zusammen mit anderen Wörtern (durch Leerzeichen
getrennt) zur Suche hinzugefügt werden sollte. Dabei ist es ratsam, nur nach
Nomen zu suchen. Suchen Sie also nach Manets Frühstück im Grünen, sollten die
Wörter „Manet“, „Frühstück“ und „Grünen“ jeweils einzeln eingegeben und gesucht
werden. So können einzelne Suchbegriffe nachträglich auch wieder einzeln aus der
Suche entfernt werden.


**Die Ergebnisliste**<br/>
Im rechten Bereich werden die Suchergebnisse aufgelistet. Unter dem Titel wird der Entitätstyp aufgeführt. Sind mehrere Entitäten gefunden worden, können Sie über die Pfeilsymbole rechts oben weiterblättern, es werden jeweils 10 Ergebnisse pro Seite angezeigt. Entitäten aus der Ergebnisliste der Suche können in die Zwischenablage aufgenommen werden, indem Sie in der Liste ein Häkchen im Kasten vor der Entität setzen.

Die ‚Medien‘ selbst sind nicht eigenständig, sondern über mit ihnen verknüpfte Entitäten in den Suchergebnissen gelistet. Sind in einer Ergebnisliste Vorschauansichten von Bildmaterial zu sehen, dienen die entsprechenden Abbildungen aber als direkter Link zum ‚Medium‘, also der Bilddatei selbst; dies ist unabhängig davon, unter welchem Entitätstyp die Abbildung in den Suchergebnissen angezeigt wird.

<br/>![Medium-Suche](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/suche-reni-medium.png)<br/>
*In den Suchergebnissen angezeigten Entitäten zugehörige Abbildungen – ‚Medien‘ – (siehe Markierung) dienen als direkter Link zu der jeweiligen Bilddatei, nicht zu der entsprechend als Suchergebnis gelisteten Entität.*



## Navigieren durch das System

Das System und die Oberfläche von KOR ist darauf ausgelegt, dass sich der Benutzer
innerhalb des Systems, d.h. von Entität zu Entität, frei bewegen kann. Die
Verknüpfungen dienen dabei als Pfade, über die man zu den anderen Entitäten gelangen kann.
Auf jeder Entitätsseite sehen Sie eine Übersicht über alle Verknüpfungen zu anderen
Entitäten im System. Über einen Klick auf die jeweilige Entität gelangen Sie zur
Ansichtseite dieser Entität und sehen wiederum weitere Verknüpfungen.

Die Verknüpfungen bieten neben der reinen Information auch bei der Bildrecherche eine Alternative zu einer Suchanfrage über das Suchmenü. So können bspw. auf der Entitätsseite eines Künstlers alle mit dieser Person verknüpften Werke inklusive der zugehörigen Abbildungen angezeigt werden.


*Auf der Entitätsseite einer Künstler-Person sind unter ‚hat geschaffen‘ alle ihre in der Datenbank verzeichneten Werke zu finden. Durch das Klicken auf das Symbol ![Ausklappen-Knopf](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-ausklappen.png) lassen sich Vorschauansichten der jeweils zu diesen Werken vorhandenen Bilddateien ausklappen.*

## Expertensuche

Bei der Expertensuche können Sie genau definieren, welche Verbindung zwischen
den Suchbegriffen stehen soll. Die Expertensuche bietet zunächst die
Möglichkeit, nach einer bestimmten Entität zu suchen und diese u.a. über eine
Datierung zu definieren. Durch die Ergänzung von ‚weiteren Kriterien‘ können Sie die
Suchanfrage über bestimmte Relationen zu anderen Suchbegriffen spezifizieren.
Bei einer Suche mit ‚weiteren Kriterien‘ kann die obere Suchmaske auch leer
gelassen werden und die Anfrage ausschließlich über die verknüpften Entitäten
formuliert werden. Beachten Sie, dass das System die ‚weiteren Kriterien‘ auch
berücksichtigen wird, wenn dort im Namensfeld nichts eingetragen ist. Entfernen
Sie daher die ‚weiteren Kriterien‘, wenn Sie die Suche neu aufbauen oder
modifizieren möchten.



## Ordnen und Speichern der Ergebnisse

Während der Recherche können Sie beliebig viele Entitäten in die Zwischenablage legen, um später einen schnellen Zugriff auf diese Entitäten zu haben. Sie können eine Entität sowohl über das Häkchen in der Suchergebnisliste (s. Abb. links) als auch über das Symbol auf der Entitätsseite (s. Abb. rechts) in die Zwischenablage legen.

Um später die gefundenen Abbildungen gesammelt herunterladen zu können, ist es wichtig die Abbildungsentitäten, die ‚Medien‘, (nicht die Werkentitäten), in einer entsprechenden ‚Eigenen Gruppe‘ zu speichern. Das Ablegen von Entitäten in einer ‚Eigenen Gruppe‘ läuft über den Zwischenschritt der Speicherung in der Zwischenablage.
Von dort können die Entitäten weiter in eine Gruppe verschoben werden. Wählen Sie dafür in der Zwischenablage sämtliche in die ‚Eigene Gruppe‘ zu verschiebenden Entitäten durch ein Häkchen vor den jeweiligen Entitäten aus und klicken dann im Dropdownmenü unter ‚Aktion‘ auf die Option ‚Eigenen Gruppe hinzufügen‘. Klicken Sie nun auf den ![Senden-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-send.png) Button. <br/>Sie können sich  über das „zip“-Symbol ![Zip-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-zip.png) 
in der entsprechenden ‚Eigenen Gruppe‘ alle Abbildungen dieser Gruppe gesammelt in einer Zip-Datei ziehen.


<br/>![Zwischenablage-Gruppe](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/eigene-gruppe-zfg.png)<br/>
*Um Entitäten einer ‚Eigenen Gruppe‘ hinzuzufügen, ist die entsprechende Aktion in der Zwischenablage zu wählen.*


# Eingabe

## Bilddatei hochladen

Mit einem Klick auf den Menüpunkt **Multiupload** öffnet sich im Hauptfenster die Funktion ‚Medien anlegen‘, welche das Hochladen von Bilddateien ermöglicht. Hierzu muss im Dropdownmenü ‚Sammlung‘ eine aufnehmende Sammlung für die hochzuladenden Abbildungen ausgewählt werden. Bei diesen Sammlungen gelten unterschiedliche Zugriffsrechte durch diverse Nutzergruppen, so dass mit dieser Auswahl auch der Zugriff auf das hochgeladene Medium entschieden wird.

<br/>![Auswahl einer Sammlung](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/sammlungen.png)<br/>
*Dieses Schema zeigt die standardmäßige Vorgehensweise bei der Sammlungszuordnung.*

Das System speichert automatisch die innerhalb eines Tages durch einen „Nutzer B“ hochgeladenen Bilddateien in einer ‚Eigenen Gruppe‘, mit dem Datum des Tages als Namen. Im Feld ‚Eigene Gruppe‘ kann vor dem Hochladen ebenso eine Gruppe mit einem frei zu vergebenden Namen für den entsprechenden Datensatz gewählt oder erstellt werden.

<br/>![Medium-anlegen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/med-an.png)<br/>
*Die Funktion ‚Medien anlegen‘ im Hauptfenster.*

Unter ‚Dateien hinzufügen‘ öffnet sich ein Fenster, in welchem die entsprechenden Bilddateien
im Explorer-Verzeichnis gesucht, bzw. ausgewählt werden können. Durch einen Klick auf ![Datei-Öffnen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/dat-oeff.png) erscheinen die
Dateien in einer Liste im rechten Feld des Hauptfensters oberhalb der Optionen ‚Hochladen‘ und ‚Liste leeren‘. Einzelne Dateien können nun durch das Symbol ![X-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-x.png) wieder aus der Upload-Liste entfernt werden.

Nach einem Klick auf ‚Hochladen‘ gibt eine Fortschrittsanzeige den Verlauf des Uploads an. Fertig hochgeladene Dateien
verschwinden aus der Upload-Liste und können dann unter ‚Neue Einträge‘ gefunden werden.
Ist eine ‚Aktuelle Entität‘ ausgewählt, werden die Abbildungen beim Hochladen direkt mit der
gewählten Entität verknüpft. Da in der Regel mehrere aus einer Literaturvorlage digital reproduzierten
Abbildungen in einem Arbeitsschritt in die Datenbank geladen werden, empfiehlt es sich,
vor dem Hochladen die entsprechende Literatur ggf. neu anzulegen und als ‚Aktuelle Entität‘ zu markieren.


## Entitäten und Verknüpfungen










## Verknüpfungsschemata

#### Standardverknüpfungen
<br/>![Standardwerk](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_standardwerk.png)

#### Architektur
* ##### Kirchenbauten
<br/>![Kirchenbauten](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_kirchenbauten.png)

* ##### Grundrisse / Schemata
<br/>![Grundrisse](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_grundrisse.png)

* ##### Gebäudestruktur
<br/>![Gebäude](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_gebaeude.png)

#### Besondere Werke
* ##### Architekturfotografie
<br/>![Architekturfotografie](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_arch_foto.png)

* ##### Fresken
<br/>![Fresken](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_fresken.png)

* #### Buchmalerei, Handschriften
<br/>![Buchmalerei](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_buchmalerei.png)

#### Werk-Werk-Beziehungen
* ##### Studien, Vorzeichnungen
<br/>![Studien-Vorzeichnungen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_studien.png)

* ##### Nachstiche, Nachzeichnungen
<br/>![Stiche](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_stiche.png)

* ##### Grafik
<br/>![Grafik](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_grafik.png)

* ##### Vorbilder, Bildzitate
<br/>![Vorbild](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/vs_vorbild.png)


## Nutzung der Zwischenablage

Die Zwischenablage dient nicht nur als vorübergehende Sammlung von Entitäten,
sondern kann auch dazu verwendet werden, Operationen mit mehreren Entitäten
durchzuführen. Dies ist besonders bei der Eingabe nützlich.<br/>
Unter der Zwischenablage finden sich zwei Dropdownmenüs:
Das Menü ‚Auswahl‘ erlaubt es, in einem Klick ausschließlich Entitäten eines beliebigen
Typs auszuwählen. Im Menüfeld ‚Aktion‘ können Sie die gewünschte Operation definieren, die sie
mit den ausgewählten Entitäten dürchführen möchten. Über den Befehl ![Senden-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-send.png)
wird diese Operation dann durchgeführt. Ein Beispiel:
  * Sie haben mehrere Werke eines Künstlers angelegt. Legen Sie jedes Werk in
    die Zwischenablage. Nach dem Anlegen (oder Suchen) der Entität des Künstlers
    markieren Sie diese als ‚Aktuelle Entität‘. Nun wählen sie in der
    Zwischenablage entweder manuell über Häkchen oder über das Auswahlmenü die
    entsprechenden Werke aus. Im Dropdownmenü der Aktionen können sie durch die
    Auswahl ‚verknüpfen mit‘ alle ‚Werke‘ gleichzeitig mit der Entität der ‚Person‘
    verknüpfen. Achten Sie allerdings darauf, dass hier nur eine Relation ausgewählt
    werden kann und diese für alle ‚Werke‘ passen muss.

<br/>![Optionen-Zwischenablage](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/opt-zwsal.png)<br/>
*Entitäten, welche in der ‚Zwischenablage‘ gespeichert sind, können in Gruppen mit einer anderen Entität verknüpft werden.*

Des Weiteren besteht über die Zwischenablage die Möglichkeit, Entitäten, welche versehentlich mehrfach zu
dem selben Gegenstand angelegt wurden, zu einer einzigen Entität zusammenzuführen. Diese Operation
nennt sich ‚verschmelzen‘.





## Sammlungen

Über diesen Navigationspunkt lassen sich Sammlungen bearbeiten. Sammlungen sind
als Instrument zur Rechteverwaltung gedacht. Es ist in den meisten Fällen nicht
sinnvoll, darüber semantische Kategorisierungen vorzunehmen.

Wieder sind die Symbole zum Anlegen, Bearbeiten und Löschen entsprechend
![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif),
![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif)
und
![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif).
Über
![Arrows right](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/arrows_right.gif)
lassen sich die Entitäten einer Sammlung in eine andere verschieben.

Für eine Sammlung muss ein eindeutiger _Name_ angegeben werden. Für jede
Tätigkeit können dann eine oder mehrere Benutzergruppen angegeben werden, deren
Nutzer zu dieser Tätigkeit berechtigt sein sollen. So lassen sich die Berechtigungen für das
_Anzeigen_, _Bearbeten_, _Erstellen_ und _Löschen_ einschränken. Für das Anlegen
und Bearbeiten von Verknüpfungen muss der Benutzer berechtigt sein, zumindest
beide Entitäten anzuzeigen und eine von beiden zu bearbeiten. Über _Originale herunterladen_ kann das Herunterladen der hochgeladenen Medien in Original-Form erlaubt werden. Mit _Tagging_ können Benutzer*innen Entitäten verschlagworten, für die sie keine Bearbeitungsrechte haben.

## Benutzergruppen

Hier lassen sich die oben schon erwähnten Benutzergruppen definieren. Ein/e
Beutzer*in kann mehreren Gruppen angehören.

Wieder sind die Symbole zum Anlegen, Bearbeiten und Löschen entsprechend
![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif),
![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif)
und
![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif).

Eine Benutzergruppe legt einen _Name_ und eine optionale _Beschreibung_ fest.

## Benutzerverwaltung

Die Benutzerverwaltung erlaubt das Verwalten der Benutzer*innen, die sich an dieser
Installation anmelden können. Benutzerkonten können nach einer bestimmten Zeit
auslaufen.

Wieder sind die Symbole zum Anlegen, Bearbeiten und Löschen entsprechend
![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif),
![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif)
und
![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif).
Zusätzlich lassen sich über
![Three bars](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/three_bars.gif)
die Anmeldeversuche des Benutzers zurücksetzen. Nach Klick auf
![Three bars](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/reset_password.gif)
wird für den Benutzer das Passwort neu generiert und ihm per Email zugestellt.

Für ein Benutzerkonto wird ein _Benutzername_ sowie eine Email-Adresse zwingend
festgelegt. Der _Vollständige Name_ kann optional für eine bessere Anzeige auf
Entitätsseiten und zur besseren Übersicht angebeben werden. Wenn _Eigene
Sammlung_ angewählt ist, hat der/die Benutzer*in exklusiven Zugriff auf eine
persönliche Sammlung (Die Berechtigungen dazu können über den Navigationspunkt
„Sammlungen“ gesetzt werden). Über _Aktivierung_ kann optional eine Laufzeit des
Kontos festgelegt werden. Nach dem Ablaufen müssen Benutzer*innen manuell erneuert
werden. Über die _Gruppenzugehörigkeit_ wird der/die Benutzer*in einer oder mehreren
Benutzergruppen zugeordnet. Zuletzt lassen sich für den/ die jeweiligen Nutzer*in
administrative Rollen angeben, wodurch Zugriff auf den Navigationspunkt
„Administration“ gewährt wird. 

# Schnittstellen

Zur automatischen Eingabe und Ausgabe der Inhalte der ConedaKOR Installationen, können Schnittstellen verwendet werden.

## OAI-PMH

[OAI-PMH](https://www.openarchives.org/pmh/) ist ein Format, das hauptsächlich für die Archivierung und Migration von Metadaten eingesetzt wird. Dabei steht der verlässliche und wiederholbare Transfer im Vordergrund. Genaueres entnehmen Sie bitte der [Schnittstellen-Dokumentation](https://github.com/coneda/kor#oai-pmh).

## JSON

Seit Version 2.0.0 sind verschiedene Teile der Applikation über das Web-Interface hinaus auch über die JSON Schnittstelle steuerbar und abfragbar. Ab Version 4.0.0 verwendet auch das Web-Interface selbst diese Schnittstelle, wodurch sichergestellt ist, dass sie den Funktionsumfang von ConedaKOR vollständig abdeckt. Genaueres entnehmen Sie bitte der [Schnittstellen-Dokumentation](https://github.com/coneda/kor#rest-json).
