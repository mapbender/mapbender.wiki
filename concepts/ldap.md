<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#orgb9a6f05">1. LDAP</a></li>
<li><a href="#orgdabcc70">2. Installation</a></li>
<li><a href="#org6bf9b11">3. Einrichtung</a>
<ul>
<li><a href="#orgff631bc">3.1. Einrichtung LDAP</a>
<ul>
<li><a href="#org750f120">3.1.1. Benutzer</a></li>
<li><a href="#orgc61ff2f">3.1.2. Gruppen</a></li>
</ul>
</li>
<li><a href="#org184d478">3.2. Einrichtung Mapbender</a></li>
<li><a href="#org267c9a0">3.3. Weitere Stellen in Mapbender3 (informativ)</a></li>
</ul>
</li>
<li><a href="#org702b078">4. Nutzung</a>
<ul>
<li><a href="#org517700d">4.1. Mapbender Benutzer</a></li>
<li><a href="#orgdac82a1">4.2. Anmeldung</a></li>
<li><a href="#org1e38694">4.3. Anwendungen absichern</a></li>
<li><a href="#org41135c8">4.4. Elemente absichern</a></li>
</ul>
</li>
</ul>
</div>
</div>

<a id="orgb9a6f05"></a>

# LDAP

Das LDAP Modul ermöglicht es, LDAP Benutzer und Gruppen in Mapbender zu verwenden. Mit diesen Benutzern und Gruppen können Anwendungen und Elemente abgesichert werden.


<a id="orgdabcc70"></a>

# Installation

Die Installation des Mapbender3 Moduls geschieht über den Composer. Dieser zieht sich die Bibliothek „mapbender/ldapintegration“. Der Verweis geschieht in der composer.json Datei.

In den mitgelieferten Builds ist der Eintrag und das Modul automatisch vorhanden. Eine Anpassung ist daher nicht notwendig.

Der Eintrag in der composer.json ist:

    "mapbender/ldapintegration": "dev-master as 0.1.100",

Damit wird bei einem Update der Bibliotheken über composer der aktuelle Stand (dev-master) gezogen und als Version 0.1.100 angezeigt.

Zukünftige Entwicklung: Das LDAP Modul wird Teil des offiziellen Mapbenders. Das Modul gilt dann nur für ähnliche LDAP Konfigurationen. Wenn es Teil des offiziellen Mapbenders wird, wird die Versionierung des LDAP-IntegrationBundles angepasst (1.0) und der Name in mapbender/ldap geändert. Für die Installation wird dann der Eintrag in der composer.json angepasst sein.


<a id="org6bf9b11"></a>

# Einrichtung


<a id="orgff631bc"></a>

## Einrichtung LDAP

Die Einrichtung bzw. die Überprüfung ist zuerst auf der LDAP Seite notwendig. Das Modul funktioniert nur mit einer bestimmten, aber oftmals genutzten Konfiguration eines LDAP.

Das Beispiel:

Gegeben sei eine Domäne com.wheregroup. (dc=wheregroup, dc=com).

In dieser sind zwei Organisational Units vergeben: groups und user (ou=groups und ou=user)


<a id="org750f120"></a>

### Benutzer

Neue Benutzer werden mit den Objektklassen

-   inetOrgPerson und
-   top

angelegt. Dabei werden – je nach LDAP Konfiguration – automatisch die Objektklassen

-   organisationalPerson und
-   person

vergeben.

Verschiedene Attribute können danach ausgefüllt werden. Mandatory sind:

-   sn=nutzer1 (Nachname)

Optional sind:

-   userPassword


<a id="orgc61ff2f"></a>

### Gruppen

Neue Gruppen werden mit den Objektklassen

-   groupOfNames und
-   top

angelegt.

Hier können dann unter dem mehrfach vorkommenden Attribut „member“ die einzelnen Benutzer der Gruppe hinzugefügt. Beispiel:

-   member=cn=nutzer2,ou=user,dc=wheregroup,dc=com

Diese Struktur kann auf diese Art erweitert werden:

-   um Gruppen,
-   um Benutzer
-   und Benutzern in mehreren Gruppen.


<a id="org184d478"></a>

## Einrichtung Mapbender

Der Zugriff auf das LDAP geschieht in der parameters.yml des Mapbender.

    ldap_host: Host des LDAP Systems
    ldap_port: Port des LDAP Systems
    ldap_version: Version des LDAP Systems
    ldap_user_base_dn: Organisational Unit, in der die Benutzer hinterlegt sind.
    ldap_user_name_attribute: Attribut, dass den Benutzernamen beschreibt.
    ldap_role_base_dn: Organisational Unit, in dem die Gruppen hinterlegt sind.
    ldap_role_name_attribute: Attribut, dass den Gruppennamen beschreibt.
    ldap_role_user_attribute: Attribut in den Gruppen, welches die zugehörigen Nutzer listet?
    ldap_role_user_id: Welcher Wert ist dort aufgenommen. Zwei Möglichkeiten:
    username = Benutzername,
    dn = Distinguished Name.
    ldap_bind_dn: Nutzer, der für die Operationen auf das LDAP zugreift
    ldap_bind_pwd: Passwort des Nutzers.
    ldap_user_search_filter: Optionaler Filter für die Suche im LDAP.

Ein Beispiel:

    # Host of the LDAP Directory.
    ldap_host: 127.0.0.1
    # Port number (default: 389).
    ldap_port: 389
    # LDAP Version (default: 3)
    ldap_version: 3
    # Where to find users to authenticate with?
    ldap_user_base_dn: ou=user,dc=wheregroup,dc=com
    # Attribute that represents the typed in username in login-form
    ldap_user_name_attribute: cn
    # Where are user-roles stored?
    ldap_role_base_dn: ou=groups,dc=wheregroup,dc=com
    # Whitch attribute represents the user-role?
    ldap_role_name_attribute: cn
    # Which attribute identifies the current user?
    ldap_role_user_attribute: member
    # [username / dn] Which value is stored in user_attribute? Username = Username, dn = Distinguished Name
    ldap_role_user_id: dn
    # User who connects to the LDAP (DN).
    ldap_bind_dn: cn=admin,dc=wheregroup,dc=com
    # His/Her password.
    ldap_bind_pwd: geheim
    # An optional filter.
    ldap_user_search_filter: (objectclass=top)


<a id="org267c9a0"></a>

## Weitere Stellen in Mapbender3 (informativ)

Bislang:

-   security.yml: Vorlage der Konfiguration in der parameters.yml, hierarchisiert, wird im Code genutzt.
-   routing.yml


<a id="org702b078"></a>

# Nutzung


<a id="org517700d"></a>

## Mapbender Benutzer

Es gibt weiterhin einen Mapbender-Benutzer, den root-Acccount.


<a id="orgdac82a1"></a>

## Anmeldung

Man kann sich als lokaler root-Account oder als Benutzer im LDAP anmelden. Bei dieser Konfiguration reicht als Anmeldename der Benutzername (z.B. nutzer1).


<a id="org1e38694"></a>

## Anwendungen absichern

Anwendungen können gegen LDAP Nutzer und Gruppen abgesichert werden. Beispiel: Die „Anwendung1“, für die der lokale Nutzer „root“ und die LDAP-Gruppe „Geogroup“ owner sind und der LDAP-Nutzer „nutzer3“ nur View-Rechte besitzt.

Anmerkung: Gruppen werden in Mapbender3 aus technischen Gründen immer mit dem Wort ROLE\_ erweitert. Die LDAP-Gruppe „Geogroup“ wird im Mapbender als „ROLE<sub>GEOGROUP</sub>“ angezeigt.

Über den normalen Benutzer/Gruppe hinzufügen Dialog können Benutzer und Gruppen hinzugefügt werden. Per Default erscheinen die Einträge aus dem LDAP erst, wenn mindestens 3 Buchstaben in der Suche eingegeben worden sind.
Lokale Nutzer (root) und Gruppen (IS<sub>AUTHENTICATED</sub><sub>ANONYMOUSLY</sub> und hier auch „admin“) werden immer angezeigt.


<a id="org41135c8"></a>

## Elemente absichern

Die Absicherung von Elementen in einer Anwendung geschieht ähnlich. Voraussetzung ist, dass der Benutzer die Anwendung überhaupt sehen darf.

Die Absicherung von Elementen ist eine Whitelist. Benutzer, die dort eingetragen sind, dürfen das Element sehen, alle anderen nicht.

Im folgenden Beispiel ist die Schaltfläche „Legende“ dem Benutzer „nutzer1“ freigeschaltet.

Auf die gleiche Art und Weise können Gruppen hinzugefügt werden.

Die Anwendung listet die geschützten Elemente mit einem roten Schlüsselsymbol auf. Ein Maus-Dialog zeigt die Liste der Nutzer und Gruppen, die auf dieses Element zugreifen können.

Resultat: Der „nutzer1“ kann auf die Anwendung zugreifen (aus seiner Mitgliedschaft in der Rolle „Geogroup“) und sieht die Schaltfläche Legende.

