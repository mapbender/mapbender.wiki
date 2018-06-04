<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#org3038426">1. Konzept zur Speicherung von Layerset Instances</a>
<ul>
<li><a href="#org528461b">1.1. Begriffe:</a></li>
<li><a href="#org1be74cc">1.2. Bisheriger Workflow</a></li>
<li><a href="#org58d553e">1.3. Zukünftige Lösung</a>
<ul>
<li><a href="#org26711d2">1.3.1. Zentral verwaltete LI und nicht zentral verwaltete LI</a></li>
<li><a href="#orgc23d10f">1.3.2. Zentrale Verwaltungsoberfläche von Layerset-Instanzen</a></li>
<li><a href="#org18830d5">1.3.3. Anwendungen und LI</a></li>
</ul>
</li>
<li><a href="#orgecf593c">1.4. Funktionen</a>
<ul>
<li><a href="#org91fc002">1.4.1. Zentrale LI erstellen</a></li>
<li><a href="#orge4ce3d2">1.4.2. Zentrale LI aus einer Anwendung erstellen</a></li>
<li><a href="#org40f7534">1.4.3. LI laden:</a></li>
<li><a href="#orgfdd3340">1.4.4. LI verändern:</a></li>
<li><a href="#org1c57f2b">1.4.5. LI löschen:</a></li>
<li><a href="#orgee271a6">1.4.6. Zentral verknüpfte LI in einer Anwendung loslösen</a></li>
</ul>
</li>
</ul>
</li>
<li><a href="#orgbc9b4bd">2. Zusammenfassung</a>
<ul>
<li><a href="#org8c3fcb7">2.1. Weitere Eigenschaften / Rahmenbedingungen</a>
<ul>
<li><a href="#org1e69444">2.1.1. Löschen und Logik</a></li>
<li><a href="#orgd4a3ff5">2.1.2. WMS aktualisieren</a></li>
<li><a href="#org75068ee">2.1.3. Layersets wiederverwenden</a></li>
</ul>
</li>
<li><a href="#org66884bd">2.2. Offene Fragen</a>
<ul>
<li><a href="#org88bc7a0">2.2.1. Absicherung? Ist hier noch nicht drin. Muss ergänzt werden.</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>

<a id="org3038426"></a>

# Konzept zur Speicherung von Layerset Instances

Das Speichern von Layerset-Instances soll Nutzern von Mapbender3 (MB3) helfen, ihre Anwendungen schneller zu erstellen und vorhandene WMS-Dienste (und zukünftig andere Datenquellen) leichter in eine Anwendung einzuspielen.


<a id="org528461b"></a>

## Begriffe:

-   Datenquellen: MB3 verwaltet zur Zeit nur WMS Dienste als Datenquellen in der Oberfläche (Datenbanken in Konfigurationsdateien und Elementen). Die WMS Dienste werden über ihre Capabilities aufgerufen und diese Eigenschaften unter Data Sources abgelegt.

-   Layerset: Eine Anwendung besteht aus mehreren Layersets, per Default "main" und "overview". Das Layerset "main" ist für die Hauptkarte, das Layerset "overview" für die Übersichtskarte. Diese enthalten keine, eine oder mehrere Layerset-Instanzen.
    -   Es können dabei weitere Layersets in der Anwendung erstellt werden.
    
    -   Layersets können mit dem thematischen Layertree verknüpft werden. Jeder Layerset kann als eigene Rubrik im Layerbaum dargestellt werden.

-   Layerset-Instances (LI): Ein Layerset kann mehrere Layerset-Instances beinhalten. Eine Layerset-Instance verweist auf einen WMS Dienst und konfiguriert den Zugriff auf diesen, z.B. Ausgabeformat, Abruf in Kacheln, Abruf über den Proxy und die Zugriffe auf die einzelnen Layer.
    -   Darunter fällt der größte Konfigurationsaufwand einer LI, wenn man denn will. Man kann hier für jeden Layer und Gruppenlayer einen neuen Anzeigenamen angeben, definieren, ob der Layer im Layerbaum zu sehen sein soll, automatisch aktiv, Identifizierbar (falls vom WMS unterstützt), Sichtbarkeitsmaßstäbe, etc.


<a id="org1be74cc"></a>

## Bisheriger Workflow

-   In der Anwendung auf Layersets gehen.
-   In einem vorhandenen Layerset auf das Plus-Symbol klicken.
-   Es erscheint eine Liste der dem MB3 bekannten WMS Dienste.
-   Es wird ein WMS ausgewählt.
-   Man gelangt in den Dialog der Konfiguration der LI

Will man den WMS in eine zweite Anwendung einbinden und die gleiche Konfiguration vornehmen, muss man das bisher dann ein weiteres Mal durchklicken.

Verbesserungswürdig: Um diesen Aufwand zu minimieren, möchte man schon mal konfigurierte LI wieder verwenden.


<a id="org58d553e"></a>

## Zukünftige Lösung


<a id="org26711d2"></a>

### Zentral verwaltete LI und nicht zentral verwaltete LI

-   Es soll zukünftig LI geben, die zentral verwaltet werden.

-   Wie gehabt soll es LI geben, die nicht zentral verwaltet werden.

Warum? Wären alle LI zentral verwaltet, hat man eine Riesenliste von LI ohne dass diese einen weiteren guten Überblick geben. Gibt es jedoch dazu nicht zentral verwaltete LI, kann ein Benutzer einfach einen anderen WMS zu seiner Anwendung hinzufügen.


<a id="orgc23d10f"></a>

### Zentrale Verwaltungsoberfläche von Layerset-Instanzen

Im Backend soll es eine zentrale Ablage von Layerset-Instanzen geben. Dort sind alle Layerset-Instanzen aufgelistet, die zentral verwaltet werden. Zusätzlich z.B. zu den Datenquellen soll es also links im Menü einen Eintrag Layerset-Instances geben, der die gespeicherten Layerset Instances listet, mit ihrem Namen und ihrer Beschreibung und in welchen Anwendungen sie verwendet werden.

-   Name
-   Beschreibung
-   Anwendungen, die auf diese LI zugreifen.

Jeder Listeneintrag hat ein Symbol für:

-   Editieren
-   Löschen

In dieser zentralen Verwaltung kann man eine neue zentral verwaltete LI anlegen (siehe unten).


<a id="org18830d5"></a>

### Anwendungen und LI

In einer Anwendung kann man also zweierlei Arten von LI hinzufügen:

-   Die zentral Verwalteten: Diese werden in der Übersicht der Layersets einer Anwendung mit einem Symbol oder eine Farbe markiert angezeigt, so dass klar ist: Diese sind zentral verwaltet.
-   Eine eigene. Wie gehabt.


<a id="orgecf593c"></a>

## Funktionen


<a id="org91fc002"></a>

### Zentrale LI erstellen

Es soll eine zentrale LI erstellt werden. Dies macht man in der Liste der zentral verwalteten LI. Der Workflow ist genauso, wie man das bei Anwendungen bisher macht.

-   Man klickt auf WMS hinzufügen.
-   Die Liste der WMS erscheint.
-   Man wählt einen aus.
-   Man konfiguriert die LI in diesem Riesendialog.
-   Man speichert sie ab.

Der Benutzer kann dabei 2 Dinge angeben:

-   Den Namen der LI (irgendwo bei 25 Zeichen, Leerzeichen, Umlaute und Zahlen können zugelassen werden). Mandatory und eindeutig. Es darf nur eine LI mit diesem Namen geben.
-   Eine Beschreibung des Layersets: Etwa 500 bis 1000 Zeichen. Inklusive Sonderzeichen, Absätze, etc.


<a id="orge4ce3d2"></a>

### Zentrale LI aus einer Anwendung erstellen

Bei dem bisherigen Workflow wird innerhalb einer Anwendung eine LI erstellt. Hier hat man in dem Dialog zum Konfigurieren der LI zusätzlich die Option, die LI zentral abzuspeichern. Der Benutzer kann dabei den Namen und die Beschreibung angeben (siehe oben)

Das LI wird gespeichert. In der Konfiguration der Anwendung soll zu sehen sein, dass das LI zentral verwaltet ist (siehe oben).

Existiert die LI schon, wird sie nach Nachfrage überschrieben. Hier mache ich keine weitere Absicherung. Das soll so einfach und so übersichtlich wie möglich sein, wie bei Dateisystemen. Wenn ich überschreiben will, will ich überschreiben.

Alle Anwendungen, die ebenfalls diese zentral verwaltete LI nutzen, sollen diese Änderungen nach einem Reload der Anwendung zur Runtime übernehmen.

Danach sind die Felder read-only. D.h. aus einer Anwendung heraus kann man keine zentral verwaltete LI verändern. Man kann eine erstellen, aber das Verändern geht nur über die Zentrale Verwaltung.

Damit will ich den Umstieg auf die neue Funktion erleichtern: Aus vorhandenen LI in den Anwendungen zentrale erstellen. Würden die auch in den Anwendungen verändert/verwaltet werden können, erwarte ich Durcheinander.


<a id="org40f7534"></a>

### LI laden:

Wenn man eine Anwendung konfiguriert, soll man eine schon vorhandene LI in die Anwendung laden können. Dazu gibt es unter dem Tab Layersets die Möglichkeit, für jeden Layerset eine "zentral verwaltete Layerset-Instance zu laden".

Es soll eine Liste/Tabelle erscheinen, in dem man die zentral verwalteten LIs sieht (mit Name und Beschreibung) und eine auswählen kann. Um die Auswahl zu erleichtern, soll es eine Sucheingabe geben, die die Liste filtert und die auf beide Felder filtert: Name und Beschreibung. 

Ist die LI in der Anwendung eingeladen, sieht man sie in der Liste hervorgehoben (siehe oben), damit klar ist, dass die zentral verwaltet ist.

Wenn man in die Eigenschaften der LI geht, sind alle Felder read-only.


<a id="orgfdd3340"></a>

### LI verändern:

Es soll zusätzlich die Möglichkeit geben, eine vorhandene LI zu ändern. Das macht man nicht in der Anwendung, sondern in der Liste der zentral verwalteten LI im Backend. 

Man kann in der Liste eine Layerset-Instance verändern. Der Dialog zur Konfiguration der LI erscheint. Es gibt die Möglichkeit, die Änderungen zu Speichern oder Abzubrechen.

Beim Speichern sollen alle Anwendungen, die diese LI verknüpft haben, diese Änderungen beim nächsten Start der Anwendung übernehmen.

Damit kann man zentral eine LI verändern und alle Anwendungen, die diese LI nutzen, bekommen das mit.


<a id="org1c57f2b"></a>

### LI löschen:

Was soll passieren, wenn man eine LI löscht?

-   Man will alle LI aus allen Anwendungen löschen?
-   Man will die LI löschen, aber doch bitte nicht aus allen Anwendungen?

Jede dieser Möglichkeiten ist irgendwie sich wiedersprechend. Ich würde eine einfache Lösung befürworten: Entweder alle weg oder alle belassen. Das wird dem Benutzer so angeboten.

-   Alle weg: Die LI werden aus allen Anwendungen, die die LI verknüpft haben, gelöscht

-   Alle belassen: Die LI werden in den Anwendungen belassen. Die zentrale LI wird aber gelöscht. D.h. die LI in den Anwendungen wären damit wieder "autark" und können wieder in den einzelnen Anwendungen verändert werden. Man bekommt noch eine Liste der Anwendungen, in denen die LI bislang zentral referenziert wurde, so dass man mit dieser Liste weiterarbeiten kann..


<a id="orgee271a6"></a>

### Zentral verknüpfte LI in einer Anwendung loslösen

Man kann in der Anwendung eine zentral verknüpften LI loslösen und sie damit nur von der Anwendung verwalten lassen, also "autark" machen. Damit kann man sie in einer Anwendung als eigene LI nutzen, verändern usw., die aber dann nicht mehr zentral abgespeichert ist. Ziel ist es, eine LI in der Anwendung zu haben, die dann wie aus einer Vorlage erstellt worden ist, die man aber danach irgendwie verändern möchte. 

Das kann nicht mehr rückgängig gemacht werden. Es gibt keine Logik, die diese "autarke" LI mit der "zentral verwalteten" irgendwie verbindet. Will man das rückgängig machen, lädt man einfach die zentral verwaltete wieder ein.

Was ein Nutzer dann natürlich machen kann, ist die zentral verwaltete überschreiben (siehe Zentrale LI aus einer Anwendung erstellen). Wenn er das darf und machen will, sollten wir ihn nicht dran hindern. Wir bauen keine weitere Logik ein, um LI inhaltlich zu vergleichen oder prüfen.


<a id="orgbc9b4bd"></a>

# Zusammenfassung

-   Zentral verwaltete LI können in den Anwendungen oder in der Verwaltung selbst erstellt werden.
-   Zentral verwaltete LI können in den Anwendungen nicht mehr verändert werden, nur in der zentralen Verwaltung. Sobald das da geschieht, bekommen alle Anwendungen, die darauf zugreifen die Änderungen beim nächsten Reload mit.
-   Man kann aber vorhandene zentral verwaltete LI überschreiben. Es wird keine Logik angeboten, die das ganze prüft oder verhindert. Es gibt aber einen Dialog, ob man das wirklich möchte.
-   Zentral verwaltete LI können also nur in der Verwaltung geändert werden.
-   Zentral verwaltete LI können nur in dieser Liste und nur da und nirgends anders gelöscht werden. Es kommt vorher eine Abfrage und eine Liste der Anwendungen, die die LI verknüpft haben
-   Zentral verwaltete LI können in Anwendungen losgelöst werden und sind damit nicht mehr zentral verwaltet.


<a id="org8c3fcb7"></a>

## Weitere Eigenschaften / Rahmenbedingungen


<a id="org1e69444"></a>

### Löschen und Logik

Man kann soviele LI zu einem WMS erzeugen wie man möchte. Entscheidend ist der eindeutige Name. Wenn eine zentrale LI mit dem Namen "Meine LI" gelöscht wurde und direkt später eine Neue mit dem gleichen Namen erzeugt wird, ist das eine neue LI. Wir bauen da keine Logik in die LI, die irgendwas automatisch von einem WMS erkennen soll.


<a id="orgd4a3ff5"></a>

### WMS aktualisieren

Man kann WMS Dienste aktualisieren. Die zentral verwaltete LI muss das genauso mitbekommen, wie alle anderen bislang auch. Die LI muss dementsprechend aktualisiert werden.


<a id="org75068ee"></a>

### Layersets wiederverwenden

Zukünftig kann man sich überlegen, auch Layersets wiederzuverwenden. Hier geht es aber erst einmal darum, die Arbeit beim Erstellen einer LI zu sparen.


<a id="org66884bd"></a>

## Offene Fragen


<a id="org88bc7a0"></a>

### Absicherung? Ist hier noch nicht drin. Muss ergänzt werden.

Ich wäre für eine einfache Lösung, ähnlich in Metador:

-   Lesen: Man kann eine LI lesen, und in die Anwendung laden, aber nicht überschreiben.
-   Lesen und Schreiben: Man kann eine zentrale LI überschreiben.
-   Nicht sehen: Man sieht sie gar nicht.

Wir werden das aber wohl auf die Globale Zugriffssteuerungsliste (ACL) mappen müssen:

- Absicherung von zentralen Layerset-Instances als Globale ACL: Wer darf anlegen, editieren, löschen auf den master, etc. Rollen, die wir halt momentan haben.
- Wir brauchen KEINE Absicherung von einzelnen Layerset-Instanzen. Wer das nur einzelnen Nutzern zugänglich machen will, muss eine Anwendung extra absichern, etc.


### Export/Import von Anwendungen mit zentraler LI

Wird nicht unterstützt. Wenn Anwendungen mit zentraler LI exportiert werden, ist die Information verloren. Der Benutzer muss nach dem Import das wieder neu verknüpfen.

### Kopieren einer Anwendung

Wird die zentrale LI unterstützt und auch in der neuen kopierten Anwendung honoriert.