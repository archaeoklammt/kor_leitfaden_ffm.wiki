ATTENTION: FÜR DIE VEREINFACHTE ZUSAMMENARBEIT WIRD DAS DOKUMENT AKTUELL NICHT IN GITHUB VERSIONIERT

# Leitfaden: Mit der Datenbanksoftware ConedaKOR Daten erfassen, verwalten und durchsuchen

## Zielgruppe des Leitfadens

Dieser Leitfaden richtet sich an Wissenschaftler\_innen und Institutionen, die ihre Daten mit der Software ConedaKOR erfassen, verwalten und speichern möchten. ConedaKOR erlaubt ein granulares Rechtemanagment, das zwischen der Administration, dem Eingeben und Editieren von weiteren Datensätzen sowie schließlich der Suche in der Datenbank unterscheidet. Diese Rollen werden als _Administrator\_in_, _Editor\_in_ und _Nutzer\_in_ bezeichnet. Der Leitfaden ist in vier Abschnitte gegliedert, die sich auf die Bedarfe und Aufgaben dieser drei Rollen richten.

| Rolle | Abschnitt Leitfaden | Abstract |
| --- |--- |--- |
| alle | Was ist die Idee von ConedaKOR? | allgemein zu ConedaKOR|
| alle | Erste Orientierung GUI und Grundfunktionen | Einstieg |
| Administrator\_in | Die Datenbank anlegen und grundlegend konfigurieren | Alles zur Konfiguration der Datenbank und der Modellierung der Daten |
| Administrator\_innen | |alles zu der Verwaltung von Sammlungen und Verzeichnissen zur Strukturierung von Bereichen in der Datenbank | 
| Editor\innen | Daten eingeben | Vorgehensweisen zur Eingabe und Pflege der Daten |
| Editor\_innen & Nutzer\_innen | Schnittstellen | Information zu der OAI-PMH- und JSON-Schnittstelle | 
| Nutzer\_innen | In der Datenbank recherchieren | Informationen zur Suche und Verwaltung der Ergebnisse | 

Eine erste Übersicht zu Struktur und Funktionen von ConedaKOR bieten außerdem diese Videos:

* [Link]() A
* [LINK]() B
* [LINK]() C

Um ConedaKOR zunächst einmal auszuprobieren, bietet sich ein Betrieb in einem Dockercontainer und nur für einen Single-Account an. Dies wird im Video &A erläutert. Für den regulären Betrieb mit mehreren Nutzer-Accounts ist jedoch die Installation notwendig. Sie wird in der [Dokumentation für $Admins]() erläutert und erfordert gewisse Grundkenntnisse in der Server-Administration und dem Betrieb von Web-Servern.

## Was ist die Idee von ConedaKOR und was sind die besonderen Merkmale?

ConedaKOR ist eine Software für die Archivierung, Verwaltung und Recherche von Bild- und Metadaten auf einer gemeinsamen, webbasierten Oberfläche. Konzeptuell ist ConedaKOR als Graphdatenbanksystem realisiert. Das bedeutet, in der Datenbank werden die eingegebenen Informationen als Entitäten und Verknüpfungen der Entitäten untereinander verwaltet. Dabei sind die Entitäten Knoten und die Verknüpfungen Kanten in einem gemeinsamen Graph. Diese Struktur ist nicht nur sehr flexibel, sondern unterstützt das assoziative Suchen entlang der inhaltlichen Beziehung der Dateneinträge. Dies ist u.a. besonders interessant, wenn die Nutzer\_innen sich mittels der Datenbank neue Kenntnisse erschließen sollen.

Die Gliederung in Knoten und Kanten erlaubt z. B. auch eine einfache Unterscheidung zwischen einem Objekt als eine Entität eines Typs und den verschiedenen Abbildungen dieses Objekts als Entitäten eines weiteren Typs. Ebenso können ein Konzept (z.B. ein Theaterstück, ein Typus, ein Motiv) und seine Realisierungen (Aufführungen eines Theaterstücks, Belegexemplare eines Typus, Anwendung des Motivs in einer Geschichte, einem Bild) einzeln angelegt und verwaltet werden, während ihre inhaltliche Beziehung durch ihre Verknüpfungen präsentiert wird. Durch die Hinzunahme weiterer Entitäten und Entitätstypen entsteht so ein Geflecht, das nicht nur Informationen zur einzelnen Entität liefert, sondern auch ein interaktives Navigieren durch die Datenbank ermöglicht. Die Datenbank ConedaKOR basiert also auf einem System virtueller Entitäten, die durch Relationen miteinander verbunden sind.

Im Graphmodell von ConedaKOR sind diese Entitäten und Verknüpfungen typisiert, d. h. übergeordneten Typen zugeordnet. Dadurch können die möglichen Verknüpfungen im Graphen so gesteuert werden, dass keine unlogischen, fehlerhaften Angaben die spätere Nutzung erschweren. Dank weiterer freier Attribute können die Entitäten, mit zusätzlichen Informationen angereichert werden. Auch die Referenzierung auf kontrollierte Vokabulare, Normdaten oder Wikidata ist möglich (Video $C).

Eine besondere Stärke von ConedaKOR liegt auf der Verwaltung von Bild- und Textdateien, die als eigener Entitätstyp (Medium) angelegt und verwaltet werden. Einem Objekt, einer Entität können verschiedene Medien zugeordnet werden, die alle jeweils eigene Metadaten zu ihrer Urheberschaft, Datierung und Vieles mehr aufweisen. Eine weitere spezifische Qualität von ConedaKOR ist die Unterstützung zur Verwendung von Normdaten, der Einbeziehung von Schemata wie [CIDOC CRM](https://www.cidoc-crm.org/) und die Interaktion mit Wikidata.

ConedaKOR ist anfänglich aus einem konkreten Anwendungsfall, der Organisation der Bilddatenbank des Kunstgeschichtlichen Instituts der Goethe Universität Frankfurt am Main, heraus entwickelt worden. Anschließend wurde die Software auch von anderen Institute der Kunstgeschichte und benachbarten Fachdisziplinen eingesetzt. ConedaKOR ist dabei aber keine Datenbanklösung ausschließlich für die Kunstgeschichte, sondern eine Software mit der ganz unabhängig vom Inhalt und der Fachrichtung Daten erfasst und verwaltet werden können. Besonders gut unterstützt ConedaKOR neben der Verwaltung von Medien die Verwaltung der Benutzergruppen, mit denen ein vollständiger Seminarbetrieb mit verschiedenen Dozierenden abgebildet werden kann.

## Erste Orientierung GUI und Grundfunktionen

### _Graphical User Interface_ (GUI)
Das GUI von KOR setzt sich zusammen aus dem Navigationsmenü am linken Bildschirmrand und dem Hauptfenster der jeweils ausgewählten Funktion im zentralen Bildschirmbereich. Oben rechts über dem Hauptfenster befindet sich die Anmeldung. Die Zusammensetzung der Funktionen im linken Bildschirmbereich richtet sich danach, über welche Rechte man verfügt (Administrator\_in, Editor\_in oder User\_in). Allen gemeinsam sind links Funktionen zur Steuerung der Suche, eine Zwischenablage und Hinweise zur Software und den Nutzungsbedingungen, ebenso die Möglichkeit oben rechts nach dem Einloggen das eigene Profil anzupassen.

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

Unter __Seitenbetreiber_ finden sich Optionen zum Branding der Installation:

* _Name_: Der Name der Institution oder Person, die für diese Installation und deren Inhalte verantwortlich ist.
* _Mailadresse_: Diese Adresse wird vom System als Absenderadresse verwendet und dient außerdem als Zieladresse für den Navigationspunkt „Einen Fehler melden“.
* _Text für die Nutzungsbedingungen_ legt den Inhalt der Seite fest, die über den Navigationspunkt „Nutzungsbedingungen“ erreichbar ist.
* _Text für das Impressum_ legt den Inhalt der Seite fest, die über den Navigationspunkt „Impressum / Datenschutzerklärung“ erreichbar ist.

<!-- die Feldbezeichnungen sind nicht die aktuellen, zum Beispiel: „Name“ heisst im Frontend "Betreiber-Organisation" -->

#### Verbindung mit dem Server

Unter  _Server_ muss die exakte URL angegeben werden, unter der diese Installation betrieben wird:

* für _Protokoll_ ist zwischen ‚http‘ und ‚https‘ zu wählen.
* _Server_ entspricht dem DNS Namen der Installation.
* der _Port_ ergibt sich im default aus dem Protokoll (‚http -> 80‘, ‚https -> 443‘), dies kann aber individuell abgewandelt werden.

#### Verhalten von ConedaKOR

Unter *Anwendung* kann das Verhalten von ConedaKOR angepasst werden:

* die _Voreingestellte Sprache_ wird für Besucher\_innen ohne Anmeldung und neue Benutzer\_innen angewendet.
* nach erfolgreicher Anmeldung wird der Benutzer\_innen auf die _Standardseite nach dem Login_ weitergeleitet. Der/die Benutzer*in hat in seinen/ ihren Profileinstellungen die Möglichkeit dies zu ändern.
* _Maximale Größe für Download von Gruppen im Vordergrund in MB_: Gruppen aller Art lassen sich als Zip-Datei herunterladen. Erreicht die voraussichtliche Größe der Datei diesen Wert, so wird sie im Hintergrund erzeugt und der Benutzer erhält eine Email, wenn die Datei bereit steht.
* die _Maximale Dateigröße für Uploads_ legt fest, welche Größe hochgeladene Medien maximal haben dürfen.
* über _Anzahl der vorgehaltenen aktuellen Entitäten_ kann die Länge der Historie der aktuellen Entitäten im Sitzungsbereich angepasst werden.
* _Primäre Verknüpfungen_ und _Sekundäre Verknüpfungen_ bilden gemeinsam die Beschriftung von Medien in Galerie-Ansichten (etwa unter „Neue Einträge“). Die über diese Relationen Verknüpften Entitäten werden unter dem Medium angezeigt.
* über _Titel der Willkommensseite_ und _Text der Willkommensseite_ lässt sich der Begrüßungstext der Willkommensseite ändern.

<!-- „Anzahl der vorgehaltenen aktuellen Entitäten“ gibt's nicht mehr  -->

#### Hilfefunktionen anpassen

Unter *Hilfe* können für einzelne Seiten von ConedaKOR individuelle Hilfetexte eingebunden werden. Diese Hilfe ist für Benutzer\_innen über das ‚Fragezeichen‘ in der oberen rechten Ecke erreichbar.

* wenn _Genereller Hilftetext (/static/help)_ befüllt wird, wird ein zusätzlicher Navigationspunkt „Hilfe“ eingeblendet, der zu einer Seite mit diesem Inhalt führt.
* die anderen Punkte sind sind nach der jeweiligen Seite benannt.

---
## Die Benutzung der Datenbank über Berechtigungen und Gruppen steuern

### Überblick

Eine wichtige Aufgabe des Managements von Datenbanken ist die Verwaltung der Benutzer\_innen und ihrer Rechte. ConedaKOR unterstützt dabei sowohl die globale Vergabe von Berechtigungen über die gesamte Datenbank hinweg als auch die Segementierung der Datenbank in verschiedene Bereiche und eine jeweils auf diese Gruppe bezogene Berechtigung. So kann eine Nutzer\_in der Gruppe A, in Gruppe B als Editor\_in tätig werden. 

Vielfach ist es ein großer Vorteil, wenn innerhalb der Datenbanken dauerhaft bzw. über einen längeren Zeitraum Auswahlen der Daten erstellt werden können. Sie erlauben, die Fokussierung auf nur einen bestimmten Themenbereich oder auch eine bestimmte Gruppe von Nutzer\_innen. Ein geläufiges Beispiel ist das Anlegen von Materialien für ein Seminarthema als Sammlung und die Zuweisung verschiedener solcher Sammlungen zu einer Dozentin und ihrem Team. Auch kann es bei der Eingabe und Pflege von Daten erforderlich werden, diese neuen Daten in Gruppen vorzuhalten, die dann in einem Workflow eingespeist werden.

<!-- ab hier Klärungsbedarf -->
Sammlungen und Verzeichnisse können nur von Administrator\_innen angelegt, verändert und gelöscht werden. Gruppen in den einzelnen Sammlungen können auch von Editor\innen angelegt und verändert werden.

### Benutzerverwaltung

Die Benutzerverwaltung erlaubt das Verwalten der Benutzer\_innen, die sich an dieser Installation anmelden können. Benutzerkonten können nach einer bestimmten Zeit auslaufen.

Folgende Icons führen zu Funktionen der Benutzerverwaltung

* ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif): Anlegen eines neuen Benutzer\_innenaccounts
* ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif): Bearbeitung eines bestehenden Accounts
* ![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif): Unwiederrufliches Löschen eines Benutzer\_innenaccounts
* ![Three bars](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/three_bars.gif): Zurücksetzen der Anmeldeversuche des Benutzers 
* ![Three bars](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/reset_password.gif): Generierung eines neuen Passwortes, dass der Benutzer\_in per Email zugestellt wird

Für ein Benutzerkonto wird ein _Benutzername_ sowie eine Email-Adresse zwingend festgelegt. Der _Vollständige Name_ kann optional für eine bessere Anzeige auf Entitätsseiten und zur besseren Übersicht angebeben werden. Wenn _Eigene Sammlung_ angewählt ist, hat der/die Benutzer*in exklusiven Zugriff auf eine persönliche Sammlung (Die Berechtigungen dazu können über den Navigationspunkt „Sammlungen“ gesetzt werden). Über _Aktivierung_ kann optional eine Laufzeit des Kontos festgelegt werden. Nach dem Ablaufen müssen Benutzer*innen manuell erneuert
werden. Über die _Gruppenzugehörigkeit_ wird der/die Benutzer*in einer oder mehreren Benutzergruppen zugeordnet. Zuletzt lassen sich für den/ die jeweiligen Nutzer*in administrative Rollen angeben, wodurch Zugriff auf den Navigationspunkt „Administration“ gewährt wird. 

### Benutzergruppen

Hier lassen sich die oben schon erwähnten Benutzergruppen definieren. Ein/e
Benutzer\_in kann mehreren Gruppen angehören.

Wieder sind die Symbole zum Anlegen, Bearbeiten und Löschen entsprechend
![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif),
![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif)
und
![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif).

Eine Benutzergruppe legt einen _Name_ und eine optionale _Beschreibung_ fest.




### Sammlungen

<!-- die fühere Bezeichnung Sammlung heißt jetzt Domäne und bezieht sich auf die Kategorisierung der Entitäten zur Zugriffssteuerung -->

Im linken Bildschirmbereich finden sich unter der Überschrift „Sammlungen“ im default vier Funktionen zu ihrer Bearbeitung. 

* $ / _Globale Sammlungen_: $
* $ / _Eigene Sammlungen _: $ 
* $ / _Freigegebene Sammlungen_ : $
* $ / _Öffentlich freigegebene Sammlungen_ : $

Für jede der vier Kategorien können Funktionen über folgende Icons aufgerufen werden:

* ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif): Hinzufühgen einer Sammlung
* ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif): Bearbeiten einer bestehenden Sammlung
* ![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif): Unwiederufliches Löschen einer Sammlung

<!-- Das hieß mal Gruppe, jetzt heißt es Sammlung und ist ein Feature zur semantischen Kategorisierung der Entities -->

Für eine Sammlung muss ein eindeutiger _Name_ angegeben werden. Für jede Tätigkeit können dann eine oder mehrere Benutzer\_innengruppen angegeben werden, deren Nutzer zu dieser Tätigkeit berechtigt sein sollen. So lassen sich die Berechtigungen für das
_Anzeigen_, _Bearbeiten_, _Erstellen_ und _Löschen_ einschränken. Für das Anlegen und Bearbeiten von Verknüpfungen muss der/die Benutzer\_in berechtigt sein, zumindest beide Entitäten anzuzeigen und eine von beiden zu bearbeiten. Über _Originale herunterladen_ kann das Herunterladen der hochgeladenen Medien in Original-Form erlaubt werden. Mit _Tagging_ können Benutzer\_innen Entitäten verschlagworten, für die sie keine Bearbeitungsrechte haben.

<!-- dieser Absatz gilt für die (mittlerweile sogenannten) Domänen  -->


<!-- Um Entitäten einer Sammlung in eine andere zu verschieben kann das Icon ![Arrows right](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/arrows_right.gif) genutzt werden. -->

<!-- echt? wo hast Du das gesehen? --> 

---

## Die Struktur der Daten anlegen

### Strukturelemente

Als Graphdatenbank verwaltet ConedaKOR die Informationen als Knoten (Entitäten) und Kanten (Verknüpfungen). Die Entitäten können verschiedenen Entitätstypen zugeordnet werden, für die jeweils ein spezifisches Set von Eigenschaften festgelegt wird. Die Verwendung der einzelnen Beziehungen kann ebenfalls auf bestimmte Entitätstypen eingeschränkt werden. Auf diese Weise wird die Eingabe der Daten mit Regeln versehen und entsprechend ihre spätere Abfrage erleichtert.

Trotz dieser einfachen Grundelemente können auch komplexe Zusammenhänge in der Datenbank modelliert werden, wie es die Übersicht der  [Verknüpfungsschemata](https://github.com/coneda/kor_leitfaden_ffm/wiki#verkn%C3%BCpfungsschemata) zur ConedaKOR-Installation des Kunstgeschichtlichen Instituts der Goethe-Universität Frankfurt am Main demonstriert. 

Nicht alle Entitätstypen müssen auch mit konkreten Entitäten belegt werden, sondern können als abstrakte Begriffe die Anlage von Hierarchien der Entitätstypen ermöglichen. 

### Entität und Entitätstyp

#### Definition und Erklärung

In ConedaKOR entsprechen die Entitäten den virtuellen Erscheinungsformen der auch real voneinander zu unterscheidenden Gegenstände oder Kategorien wissenschaftlicher Arbeit (z. B. Werke, Abbildungen, Urheber\_innen, Sekundärliteratur).

Entitäten sind die Träger von Informationen, die auf zweierlei Art und Weise angezeigt werden: 
* I. als Eigenschaften der einzelnen Entität (hier kann man auch von Metadaten sprechen)
* II. durch die Verknüpfungen zu anderen Entitäten

Mit dem Entitätstyp werden in ConedaKOR die Entitäten typisiert. Das Verhältnis zwischen Entitätstyp und Entität entspricht somit dem einer Formatvorlage und dem konkreten Text.

<!-- Beispielsweise könnte eine Entität „Leonardo da Vinci” sinnvoll sein, die einem Entitätstyp „Person“ zugehörig ist. -->

#### Entitätstyp anlegen und verändern

#### Grundlegende Vorgehensweise

Nur Administrator\_innen können Entitätstypen anlegen, verändern und löschen. Am linken Bildschirmrand unter der Überschrift _Create_ finden sich Funktionen zum Anlegen und Verwalten der Entitätstypen. ConedaKOR bietet per _default_ bereits den Entitätstyp _medium_ an, mit denen die Verwaltung von Abbildungen (etwa zu einem Werk, einem Objekt, einem Konzept) unterstützt wird. Dieser Typ kann nicht gelöscht, aber umbenannt werden. Im zentralen Bildschirmbereich öffnet sich ein Fenster, das alle für die Datenbank erzeugten Entitätstypen auflistet (zu Beginn findet sich hier nur _medium_). 

Die wesentliche Funktionen werden über Icons aufgerufen:

* ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif) öffnet ein Formular zum Anlegen eines neuen Entitätstyps 

* ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif) führt zur Bearbeitung eines vorhandenen Typs 

* ![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif) löscht unwiederuflich einen vorhandenen Entitätstyp und aller diesem Typ zugewiesener Entitäten

<!-- Tatsächlich lassen sich Entitätstypen nur löschen, wenn es dazu keine Entitäten gibt und wenn es keine abgeleiteten Entitätstypen dazu gibt. -->

Die Icons ![Three bars](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/three_bars.gif) und ![Globe](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/globe.gif) ermöglichen die Erweiterung um weitere Felder und Funktionen, wie es weiter unten unter [Felder definieren] beschrieben ist.

#### Obligatorische Felder und ihre Benennung

Jeder Entitätstyp muss eine individuelle Bezeichnung (_Name_) erhalten, die stets auch im Plural (_Name im Plural_) eingegeben wird. Diese Bezeichnung wird für alle Nutzer\_innen sichtbar und ermöglicht ihnen die Orientierung in der Datenbank.
Dagegen ist die optionale _Beschreibung_ nur für die Administrator\_in sichtbar und soll ihre Arbeit unterstützen.

#### Optionale Felder

ConedaKOR bietet im Default weitere Felder an, die eine Anpassung der Entitätstypen an die jeweiligen Inhalte der Datenbank ermöglichen. 

* _Tagging_ : Über _Tagging_ lässt sich festlegen, ob der Entitätstyp über ein spezielles Recht von Benutzer\_innen getaggt werden können. Hierzu sind dann keine Rechte zum Bearbeiten notwendig. Weiterhin können die _Voreingestellte Bezeichnung für Datierungen_
und die Feldbeschriftungen für den Namen und den eindeutigen Namen der Entitäten
gesetzt werden.

* _Schema_ und _Schema URL_ : Hiermit kann eine Kategorisierung vorgenommen werden, wenn etwa gleichnamige Typen aus verschiedenen Schemata (zum Beispiel CIDOC CRM) zum Einsatz kommen sollen. Wenn ein oder mehrere ‚Stammtypen‘ angegeben werden, kann eine Hierarchie von Entitätstypen erzeugt werden. Diese Struktur wird dann über die Schnittstellen mit ausgegeben. Dabei können Entitätstypen als ‚abstrakt‘ festgelegt werden und erfüllen damit eine Funktion zur hierarchischen Gliederung der Entitätstypen. Entsprechend können zu „abstrakten“ Entitätstypen auch keine Entitäten angelegt werden.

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
*  _ISBN_: dieser Feldtyp ist für die Eingabe von ISBN Nummern (ISBN-10 oder ISBN-13) gedacht
* _multi-line text_: Eintrag eines mehrzeiligen Textes ist möglich
* _select_: erlaubt die Angabe einer Werteliste, die bei der Eingabe in einem Dropdown zu Auswahl steht
* _regex_: erlaubt in einem zusätzlichen Feld einen [regulären Ausdruck](https://rubular.com/) einzugeben, mit dem die Eingabe validiert wird


##### Bezeichnung des Feldes

ConedaKOR bietet detaillierte Möglichkeiten, um für die Maschine und die die unterschiedlichen Nutzergruppen jeweils einen angepassten Namen für das selbe Feld zu vergeben. Damit können bei der Eingabe der Daten Projekt-interne Begriffe zur Bezeichnung des Feldes verwendet werden, während für die Nutzer\_innen ein anderer Begriff angezeigt wird.

* _Name_: jedes neu angelegte Feld muss zunächst eine maschinenlesbare Bezeichnung erhalten. Dieser ist aus Kleinbuchstaben zu bilden und mehrere Wörter müssen per Unterstrich verbunden werden. 
* _Label_ / _Attributname bei Entität_: hier wird die Bezeichnung festgelegt, die später auf der Entitässeite angezeigt wird 
* _Label on edit form_ / _Anzeige im Bearbeitenformular_: ermöglicht eine weitere Bezeichnung anzugeben, die die Editor\_innen beim Eingeben und Bearbeiten des Feldes angezeigt bekommen 
* _Label on search form_ / _Anzeige im Suchformular_: steuert die Bezeichnung, die im Suchformular ausgegeben wird 
Weiterhin kann mittels _Bei Entität anzeigen_ bestimmt werden, ob das Feld und der eingegebene Wert auf der Entitätsseite angezeigt wird. Ohnehin werden auf den Enitiätsseiten pro Entität für die Nutzer\_innen nur jene Felder angezeigt, für die ein Wert eingegeben wurde.

##### Help text

Der Hilfetext kann genutzt werden, um Editor\_innen wie Nutzer\_innen weitere Informationen zu Inhalt und Bedeutung der Feldwerte im Bezug auf alle Entitäten des Enitätstyp zu geben.

##### Verhalten des Feldes

Mit drei Checkboxen wird die Anzeige der Felder und ihr Verhalten gesteuert:

* _is mandatory_: beim Anlegen  iner Entität dieses Typs muss ein Wert angegeben werden, ansonsten kann der Eingabevorgang nicht abgeschlossen werden
* _visible on entity page_: nur bei einem Check der Box wird das Feld und der eingebene Wert angezeigt 
* _Identifier_:  Entitäten sind mit dem jeweiligen Feldwert über ‚/resolve//‘ auflösbar. Beispielsweise könnte eine Entität „Leonardo“ vom Typ „Person“ mit einem Feld „gnd_id“, das als _Identifier_ typisiert ist, und Wert „118640445“ enthielte, über ‚/resolve/gnd_id/118640445‘ aufgefunden werden.

#### Generatoren definieren um Verlinkungen zu ermöglichen

Generatoren sind eine Möglichkeit, die Werte der Entitäten in Links und andere HTML-Snippets umzuwandeln. Damit ist es etwa möglich, den Wert „76353174“ in einem Feld „viaf_id“ als Link zum Eintrag bei [Viaf.org](https://viaf.org/) anzuzeigen also als [https://viaf.org/viaf/76353174](https://viaf.org/viaf/76353174).

Die Symbole zum Anlegen ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif), Bearbeiten ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif) und Löschen ![X](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif) entsprechen in ihrer Funktion denen oben beschriebenen (s. [Neue, eigene Felder definieren])

Ein Generator benötigt eine maschinenlesbare Bezeichnung im Feld _Name_, die aus aus Kleinbuchstaben und Unterstrichen bestehen muss. Weiterhin muss eine _Generatorvorschrift_ eingefügt werden. Hier wird eine HTML-Vorlage angegeben, die mit Platzhaltern versehen werden kann. Die Vorlage ist im Format [ejs](https://ejs.co) zu erstellen.

Um bei obigem Beispiel zu bleiben:

```html
<% if (entity.dataset.wikidata_id) { %>
   <a href="https://viaf.org/viaf/<%= entity.dataset.viaf_id %>" target="_blank">» Viaf</a>
<% } %>
```

Mit `<%= entity.dataset.<Feldname> %>` kann also ein spezieller Feldwert eingesetzt werden. Die Bedingung `<% if (entity.dataset.<Feldname>) { %>` prüft zunächst, ob der Feldwert gesetzt ist und blendet das `a`-Element sonst aus.


#### Wikidata LookUp

$$$$

### Relationen und Verknüpfungen

#### Definition und Erklärung

Wie unter [Strukturelemente] beschrieben sind Relationen das zweite Element, mit denen Informationen in ConedaKOR strukturiert werden. Wiederum unterscheidet ConedaKOR dabei zwischen dem Typ der Relation und der konkreten Ansetzung zwischen zwei Entitäten, der Verknüpfung. Auch die Relationen sind in ConedaKOR typisiert. Mit dem Anlegen einer Relation kann deren Benennung festgelegt und zudem justiert werden, welche Entitätstypen miteinander verbunden werden können. Dies führt zu einer gleichmäßigen Anwendung der Verknüpfungen zwischen den Entitäten und der späteren konfliktfreien Suche in der Datenbank.

Die Verknüpfungen sind stets reversiv, das bedeutet die Verknüpfung der Entität A zu B kann ebenso von B zu A führen. Dies erfordert beim Anlegen der Relationen eine sprachliche Anpassungen, damit es verständlich bleibt (z. B. „ist Teil von“ entspricht „hat Teil“). Ein und dieselbe Verknüpfung zweier Entitäten trägt also in der Ansicht einer der beiden entsprechend miteinander verknüpften Entitäten nicht eine identische Benennung, sondern diese richtet sich nach der jeweiligen Perspektive der Entität.

#### Relationen anlegen

Relationen können nur von Administrator\_innen angelegt, verändert oder gelöscht werden. Im linken Bildschirmbereich findet sich unter „Create“ die Funktion _relations_.

Folgende Icons führen zu weiteren Funktionen:

* ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/plus.gif): Anlegen einer weiteren Relation
* ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif): Bearbeitung einer Relation
* ![Plus](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/x.gif): Unwiederufliches Löschen der Relation und aller in der Datenbank bereits vorgenommen Verknüpfungen dieser Relation.

<!-- hier stimmt es leider -->

#### Eigenschaften der Relation bestimmen

Die Relationen können über eine Anzahl von verpflichtenden und optionalen Feldern in ihren Eigenschaften an die Bedarfe der jeweiligen Datenbank angepasst werden.

##### Verpflichtende Felder

* _name_ /_Namen_: eine für den Menschen lesbare Bezeichnung (anders als sonst oft in ConedaKOR ist es nicht erforderlich Kleinbuchstaben und Unterstriche zu verwenden), mit der inhaltliche Beziehung von Entitätstyp A zu Entitätstyp B  ausgedrückt wird
* _Inversion_ / _Umkehrung_: Eine Bezeichnung, mit der die reversive Beziehung von B zu A beschrieben ist
* _Permitted type (from)_: hier wird über ein Dropdown Menü der Entitätstyp gewählt von dem aus die Relation erfolgt
* _Permitted type (to)_: über ein Dropdown Menü wird der Entitätstyp ausgewählt zu dem die Verbindung aufgebaut wird

##### Optionale Felder

ConedaKOR unterstützt die Verwendung von Standards und Wikidata mit folgenden Funktionen:

* _Schema_: hier können gleichnamige Relationen aus verschiedenen Schemata (zum Beispiel CIDOC CRM) zum Einsatz kommen; beispielsweise kann hier "https://cidoc-crm.org/html/cidoc_crm_v7.1.2.html#P14" eingetragen werden, um die Property „P14 carried out by (performed)“ von CIDOC CRM auf die Relation in der Datenbank anzuwenden.
* _ID_ und _Reverse_ID_: eröffnen die Einbeziehung von Information aus Wikidata indem die jeweilige Wikidata property und ihre Inversion eingetragen werden (z.B. [P170](https://www.wikidata.org/wiki/Property:P170) für creator und created by)

Die Relationen können zudem untereinander in Hierarchien gegliedert werden, dazu können verwendet werden:
* _Stammtyp_ / _parent relation_: die hier angelegte Hierarchie wird bei der Abfrage der Daten über die Schnittstellen relevant. Dabei ist darauf zu achten, dass die vom Stammtyp bereits eingeschränkte Kombinationen von erlaubten Entitätstypen durch die Relation nicht erweitert werden darf. Somit spielt die Hierarchie der Relationen mit der der Entitätstypen zusammen.
* _abstract_: diese Relation ermöglicht das Einfügen von Stufen in der Hierarchie, die selbst aber nicht als konkrete Verknüpfungen zwischen Entitäten angelegt werden können. Sie dienen nur der Gliederung in komplexen Datenmodellen.

---

## Daten eingeben

### Überblick

Die Dateneingabe erfordert die Berechtigung als Editor\_in.

Daten werden in ConedaKOR in Entitäten und ihre Vernüpfungen gegliedert (s. dazu auch [Was ist die Idee von ConedaKOR?]()). Entitätstypen und vorgegebene Relationen unterstützen dabei, die einzelnen Entitäten und Verknüpfungen richtig anzulegen. Weil ConedaKOR anfänglich für den Aufbau einer Bilddatenbank entwickelt wurde, gibt es eine erweiterte Funktionalität zum Upload von Bildern, die dann stets dem Entitätstyp „Medium“ zugeordnet werden.

#### Entität anlegen

Das Anlegen einer Entität wird über die Funktion _Entität anlegen_ / _Create Entity_ ausgelöst, die sich am linken Bildschirmrand findet. Im Dropdownmenü wird der gewünschte Entitätstyp ausgewählt und anschließend öffnet sich im zentralen Bildschirmbereich ein Formular, das alle Felder zur Eingabe von Werten des jeweiligen Entitätstyps enthält. Erst wenn die Eingabe vollständig ist, wird die Entität gepeichert. 

Sind alle verpflichtenden Felder ausgefüllt und anschließend muss die Eingabe unterbrochen werden, kann die Entität gespeichert werden (_save_) und zu einem späteren Zeitpunkt neu bearbeitet werden.

Jede neu angelegte Entität erhält eine UUID. Die UUID ist eine automatisch generierte Zeichenfolge, die die Entität weltweit eindeutig und persistent identifiziert. Anhand der UUID lässt sich die Entität also unabhängig von Veränderungen in den Feldern Titel/Name und die Entitätsnummer (im Falle von Medien) immer finden. Sie wird auf der Entitätsseite unter den Stammdaten aufgeführt und kann sowohl über die _Einfache Suche_ als auch die _Expertensuche_ eingegeben werden.

Wie die Felder zu befüllen sind, hängt ganz von der Konfiguration der einzelnen Datenbank ab. Im günstigsten Fall wird die Eingabe durch Hilfetexte unterstützt, die von den Administrator\_innen angelegt werden können. Zusätzlich empfiehlt es sich, eigene Handreichungen für die Editor\_innen zu verfassen.

#### Verknüpfungen erstellen

Sobald eine Entität vollständig angelegt und gespeichert wurde, kann sie verknüpft werden und erhält damit alle zusätzlichen Informationen. Auch die Einbeziehung von Abbildungen geschieht erst über die Verknüpfung einer Entität mit einer anderen vom Typ „Medium“. 

Zum Anlegen der Verknüpfung wird die Ansicht der Entität geöffnet und das![Plus-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-plus.png)-Icon unter der Überschrift $ / _Verknüpfungen_ aufgerufen. Anschließend öffnet sich ein Formular, mit folgenden Funktionen:

* $ / _Relation_ : hier wird ausgewählt welcher Relation die neue konkrete Verknüpfung angehören soll
* $ / _Entität_ : hier ist die Entität anzugeben, zu der die Verknüpfung führen soll, dabei wird die Suche nach der betreffenden Entität unterstützt, durch a) eine Suche nach Stichworten, b) eine Ansicht der zuletzt angesehenen Entitäten und c) einer Ansicht der zuletzt angelegten Entitäten
* _Weitere Eigenschaften_ _Hinzufügen_ : Hier können weitere Details zum Zusammenhang der beiden Entitäten angegeben werden, etwa: Die Seite auf der eine Abbildung in einer Literatur zu finden ist
* _Datierung_ _Hinzufügen_ : ermöglicht genauere Angaben zur Datierung und ist besonders interessant für Datenbanken zu historischen und archäologischen Themen

Das Anlegen der Verknüpfung wird mit dem ![Sichern-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-sichern.png) abgeschlossen. 

#### Entität bearbeiten

Jede bereits vorhandene Entität kann jederzeit bearbeitet werden. Auf der Ansichtsseite der Entität wird über das Icon ![Pen](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/pen.gif) das Eingabeformular aufgerufen.

ConedaKOR vereinfacht die Dateneingabe zusätzlich, indem es am linken Bildschirmrand Funktionen anbietet, mit denen zuletzt eingegebene oder auch fehlerhaft eingegebene Entitäten leicht gefunden werden können.
Es sind die:

* _new entities_ / _Neue Entitäten_ : die $ zuletzt angelegten Entitäten <!--- @Moritz und @Thorsten: bitte Zahlenwert ergänzen ---> <!-- Es sind einfach alle Entitäten nach absteigendem Erstellungszeitpunkt sortiert -->
* _isolated entities_ / _Isolierte Enititäten_ : Entitäten, die keine Verknüpfungen aufweisen
* _Ungültige Entitäten_ : Entitäten, die durch automatisierte Importvorgänge angelegt wurden und die manueller Nacharbeit bedürfen

### Bilddateien hochladen

Bevor Bild- aber auch Textdateien als Entitäten des Entitätstyps „Medium“ zur Verknüpfung mit anderen Medien zur Verfügung stehen, müssen sie  für ConedaKOR verfügbar werden. Dies geschieht durch den händischen Upload der Dateien. Die Medien werden dabei jeweils bestimmten Sammlungen zugeordnet, deren Verwaltung bei den Administrator\_innen liegt. Innerhalb der einzelnen Sammlung sind die Medien in Gruppen gegliedert, mit denen der Upload und die anschließende Verknüpfung innerhalb der Datenbank organisiert wird und so das Arbeiten mit verteilten Aufgaben erleichtert.

Für den Upload der Bilder sind folgende Schritte durchzuführen, die bestimmte Routinen auslösen:

1. _Multiupload_ öffnet im zentralen Bildschirmbereich die Funktion _Medien anlegen_

2. Dropdownmenü _Sammlung_ : hier wird die Sammlung ausgewählt, in die die Abbildungen eingefügt werden sollen 

3. Ablage der hochgeladenen Bilder in einer „Gruppe“. ConedaKOR speichert automatisch die innerhalb eines Tages von einer Nutzer\_in hochgeladenen Bilddateien in einer _Eigenen Gruppe_, die mit dem Datum des Tages bezeichnet ist. Alternativ kann aber auch im Feld _Eigene Gruppe_ vor dem Hochladen eine bereits bestehende Gruppe ausgewählt werden oder eine eigene, mit einem frei zu vergebenden Namen erstellt werden.

4. _Dateien hinzufügen_ : im Datei-Browser können die Dateien per Klick ausgewählt werden und werden in einer Liste für den Upload eingetragen, die sich im zentralen Bildschirmbereich aufbaut. Die Liste kann bearbeitet werden, indem einzelne Einträge über ![X-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-x.png) gelöscht werden, oder auch die ganze Liste per _Liste leeren_ entfernt wird

5. _Upload_ / _Hochladen_ : alle in der Liste eingetragenen Dateien werden in die Gruppe geladen udn werden dadurch zu „Medien“. Sie können anschließend unter dem Menüpunkt „Neue Einträge“ im linken Bildschirmbereich gefunden werden. 

Die Medien stehen nun innerhalb der Sammlung und geordnet nach Gruppen für die weitere Verknüpfung bereit. 


<!--@Moritz @Thorsten: ich weiß nicht so wirklich, was der Use Case ist und wohin das am besten gehört. **Entitätsnummer** 
KOR gibt zur Identifikation im Browser jeder Entität eine fortlaufende Nummer, diese wird in der Ansicht des ‚Mediums‘ angezeigt und ist im Adressfeld des Browsers sichtbar (kor.uni-frankfurt.de/blaze/#entities/**49413**). Über die Eingabe einer Nummer im Adressfeld gelangt man also auch zu der entsprechenden Entität ohne die Suchmaske bemühen zu müssen.-->


### Zwischenablage

Die Zwischenablage ermöglicht bei der Eingabe bestimmte Funktionen auf eine ganze Anzahl von Entitäten anzuwenden.
Über die am linken Bildschirmrand befindliche Funktion _Zwischenablage_ finden sich zwei Dropdownmenüs:
Das Menü _Auswahl_ erlaubt es, in einem Klick ausschließlich Entitäten eines bestimmten Typs auszuwählen. Im Menüfeld ‚Aktion‘ können Sie die gewünschte Operation definieren, die sie
mit den ausgewählten Entitäten dürchführen möchten. Über den Befehl ![Senden-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-send.png)
wird diese Operation dann durchgeführt. Ein Beispiel:
  * Sie haben mehrere Werke eines Künstlers angelegt. Legen Sie jedes Werk in
    die Zwischenablage. Nach dem Anlegen (oder Suchen) der Entität des Künstlers
    markieren Sie diese als ‚Aktuelle Entität‘. Nun wählen Sie in der
    Zwischenablage entweder manuell über Häkchen oder über das Auswahlmenü die
    entsprechenden Werke aus. Im Dropdownmenü der Aktionen können sie durch die
    Auswahl ‚verknüpfen mit‘ alle ‚Werke‘ gleichzeitig mit der Entität der ‚Person‘
    verknüpfen. Achten Sie allerdings darauf, dass hier nur eine Relation ausgewählt
    werden kann und diese für alle ‚Werke‘ passen muss.

<!-- die aktuelle Entität gibt's so nicht mehr -->

*Entitäten, welche in der ‚Zwischenablage‘ gespeichert sind, können in Gruppen mit einer anderen Entität verknüpft werden.*

Des Weiteren besteht über die Zwischenablage die Möglichkeit, Entitäten, welche versehentlich mehrfach zu
demselben Gegenstand angelegt wurden, zu einer einzigen Entität zusammenzuführen. Diese Operation
nennt sich ‚verschmelzen‘.


## Die Datenbank zur Recherche nutzen 

ConedaKOR ist entwickelt worden, um Nutzer\_innen unterschiedlicher Expertise bei der Suche nach Einträgen insbesondere aber Bildmaterial zu unterstützen. Entsprechend wird sowohl die eher klassische Suche über genaue Titel oder auch Stichworte in einem Suchschlitz, wie auch die Suche über eine Kombination von Werten in den verschiedenen Feldern ermöglicht. Zusätzlich eröffnet sich über das Navigieren entlang der Verknüpfungen die assoziative Suche im Sinne der Serendipität. 

### Verschiedene Formen der Suche

#### Die einfache Suche

Die _Einfache Suche_ ist eine Ein-Feld-Suche. Das System sucht nach Übereinstimmungen der Suchbegriffe im Namen einer Entität und in den Namen der verknüpften Entitäten. Im Suchfeld können beliebig viele Begriffe kombiniert werden.

Die Suchfunktion von ConedaKOR weist unabhängig von der jeweiligen Datenbank folgende Eigenschaften auf:

  * Die _Und_-Suche zweier Begriffe ist möglich, eine _Oder_-Suche dagegen nicht
  * Groß- und Kleinschreibung wird nicht berücksichtigt, ausgenommen sind jedoch Sonderzeichen!
  * Das System sucht auch nach unvollständigen Worten. Bsp.: Die Eingabe „Pica“ führt u.a. zu „Picasso“ und „Picabia“.

Folgende Funktionen stehen im Formular der einfachen Suche zur Verfügung:

* _Entitätstyp_ : schränkt die Suche nach den Begriffen auf die Entitäten des gewählten Typs ein
*![X-Button](https://raw.githubusercontent.com/coneda/kor_lei) $ :  erlaubt das Löschen eines einzlenen Suchbegriffs, um die Abfrage anzupassen
* _zurücksetzen_: löst eine neue Suchanfrage aus

#### Die Expertensuche

Mit der _Expertensuche_ kann definiert werden, welche Verbindung zwischen den Suchbegriffen bestehen soll. Die Expertensuche bietet zunächst die Möglichkeit, nach einer bestimmten Entität über einen Feldwert in einer ihrer Eigenschaften zu finden. Durch die Ergänzung von _weiteren Kriterien_ wird die Suchanfrage über bestimmte Beziehungen zu anderen Suchbegriffen spezifiziert.

Bei einer Suche mit _weiteren Kriterien_ kann die obere Suchmaske auch leer gelassen werden und die Anfrage ausschließlich über die verknüpften Entitäten formuliert werden. Dabei ist zu beachten, dass das System die ‚weiteren Kriterien‘ auch stets dann berücksichtigt, wenn dort im Namensfeld nichts eingetragen ist. Soll die Suche neu aufgebaut oder modifiziert werden, sind die _weiteren Kriterien_ zu entfernen. 


#### Navigieren entlang der Verknüpfungen

Die Oberfläche von ConedaKOR ist darauf ausgelegt, dass die Nutzer\_innen assoziativ und geleitet von den Verknüpfungen zwischen den Entitäten suchen können. Dies ist besonders attraktiv für alle, die sich mit den Inhalten der Datenbank neu vertraut machen wollen, und nur bedingt über ausgedehnte Fachkenntnisse zu den Inhalten verfügen, die die Datenbank vorsieht.

Jede Entitätsseite bietet eine Übersicht aller bestehenden Verknüpfungen zu anderen Entitäten an, und öffnet diese jeweils auf einen Klick hin. betont werden mit dieser Suche vor allem Zusammenhänge zwischen Entitäten, die sich nur bedingt über die Titel, Urheberschaft oder ähnliches abbilden. 

### Ordnen und Speichern der Ergebnisse


**Die Ergebnisliste**<br/>
Im rechten Bereich werden die Suchergebnisse aufgelistet. Unter dem Titel wird der Entitätstyp aufgeführt. Sind mehrere Entitäten gefunden worden, können Sie über die Pfeilsymbole rechts oben weiterblättern, es werden jeweils 10 Ergebnisse pro Seite angezeigt. Entitäten aus der Ergebnisliste der Suche können in die Zwischenablage aufgenommen werden, indem Sie in der Liste ein Häkchen im Kasten vor der Entität setzen.

Die ‚Medien‘ selbst sind nicht eigenständig, sondern über mit ihnen verknüpfte Entitäten in den Suchergebnissen gelistet. Sind in einer Ergebnisliste Vorschauansichten von Bildmaterial zu sehen, dienen die entsprechenden Abbildungen aber als direkter Link zum ‚Medium‘, also der Bilddatei selbst; dies ist unabhängig davon, unter welchem Entitätstyp die Abbildung in den Suchergebnissen angezeigt wird.

#### Zwischenablage

Die Zwischenablage ermöglicht das Sammeln beliebig vieler Entitäten im Verlauf der Recherche. Der Eintrag in die Zwischenablage erfolgt wahlweise über die Checkbox in der Ergebnisliste der Suche oder auch über die Checkbox auf der jeweiligen Entitätsansicht. Die Zwischenablage kann anschließend gesammelt heruntergeladen werden. Für Medien muss dabei ein Zwischenschritt vorgenommen werden, denn in der Zwischenablage sind die Entitäten eingetragen, nicht die mit ihnen verknüpften Medien.
*In den Suchergebnissen angezeigten Entitäten zugehörige Abbildungen – ‚Medien‘ – (siehe Markierung) dienen als direkter Link zu der jeweiligen Bilddatei, nicht zu der entsprechend als Suchergebnis gelisteten Entität.*

<!-- @Thorsten und @Moritz: das ist mir hier noch nicht ganz klar -->
Um später die gefundenen Abbildungen gesammelt herunterladen zu können, ist es wichtig die Abbildungsentitäten, die ‚Medien‘, (nicht die Werkentitäten), in einer entsprechenden ‚Eigenen Gruppe‘ zu speichern. Das Ablegen von Entitäten in einer ‚Eigenen Gruppe‘ läuft über den Zwischenschritt der Speicherung in der Zwischenablage.
Von dort können die Entitäten weiter in eine Gruppe verschoben werden. Wählen Sie dafür in der Zwischenablage sämtliche in die ‚Eigene Gruppe‘ zu verschiebenden Entitäten durch ein Häkchen vor den jeweiligen Entitäten aus und klicken dann im Dropdownmenü unter ‚Aktion‘ auf die Option ‚Eigenen Gruppe hinzufügen‘. Klicken Sie nun auf den ![Senden-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-send.png) Button. <br/>Sie können sich  über das „zip“-Symbol ![Zip-Button](https://raw.githubusercontent.com/coneda/kor_leitfaden_ffm/master/wiki/button-zip.png) 
in der entsprechenden ‚Eigenen Gruppe‘ alle Abbildungen dieser Gruppe gesammelt in einer Zip-Datei ziehen.

---

## Schnittstellen

Zur automatischen Eingabe und Ausgabe der Inhalte der ConedaKOR Installationen, können Schnittstellen verwendet werden.

### OAI-PMH

[OAI-PMH](https://www.openarchives.org/pmh/) ist ein Format, das hauptsächlich für die Archivierung und Migration von Metadaten eingesetzt wird. Dabei steht der verlässliche und wiederholbare Transfer im Vordergrund. Genaueres entnehmen Sie bitte der [Schnittstellen-Dokumentation](https://github.com/coneda/kor#oai-pmh).

### JSON

Seit Version 2.0.0 sind verschiedene Teile der Applikation über das Web-Interface hinaus auch über die JSON Schnittstelle steuerbar und abfragbar. Ab Version 4.0.0 verwendet auch das Web-Interface selbst diese Schnittstelle, wodurch sichergestellt ist, dass sie den Funktionsumfang von ConedaKOR vollständig abdeckt. Genaueres entnehmen Sie bitte der [Schnittstellen-Dokumentation](https://github.com/coneda/kor#rest-json).