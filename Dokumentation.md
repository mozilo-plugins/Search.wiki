# Search
Suchen in moziloCMS

## Funktionalität
Das Search Plugin fügt das im Backend konfigurierte HTML ein. Das ist sinnvoll, wenn sich Layout-Änderungen auch auf das Suchformular auswirken, sodass das HTML angepasst werden muss. Da das Suchformular vom CMS generiert wird, würden Änderungen nach einem Update sofort verloren gehen. Mithilfe des Search Plugins wird auch nach einem Update immer das gewünschte HTML eingefügt.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das Search Plugin notwendig:
- moziloCMS ab Version 2.0

## Download
[Search-master.zip](https://github.com/devmount-mozilo/Search/archive/master.zip) [~23 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte Search Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner Search in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte Search Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {Search}

Gibt das HTML des Search Formulars aus.

## Administratoreinstellungen
Für das FileInfo Plugin gibt es zur besseren Übersicht neben der Konfiguration einen eigenen Administrationsbereich, der über den Admin-Button geöffnet wird. Hier gibt es eine Liste der registrierten Dateien und entsprechender Funktionen.  
Durch Klick auf die Spaltennamen, kann die Liste beliebig sortiert werden. Durch Gedrückthalten der Shift-Taste können per Klick beliebig viele Spalten gleichzeitig gewählt werden.

Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Inhalt
- _HTML des Suchformulars_: Hier kann das gewünschte HTML für das Suchformular eingegeben werden. Wichtig: name und action Attribute müssen erhalten bleiben, damit die Funktionalität des Suchformulars weiterhin gewährleistet ist!

## Beispiel
Konfiguration im Backend:

    <form accept-charset="UTF-8" method="get" action="/index.html" class="searchform">
      <input type="hidden" name="action" value="search">
      <input type="search" name="search" value="" class="searchtextfield" placeholder="Suche...">
      <input type="submit" class="searchbutton button prefix" value=">">
    </form>

Ausgabe:

![search](https://cloud.githubusercontent.com/assets/5441654/24478365/e02f7c8c-14da-11e7-95fe-9e66a3079491.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>