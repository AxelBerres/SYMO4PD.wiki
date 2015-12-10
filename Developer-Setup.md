Folgende Packages werden mit den erstellten Oomph-Setup-Dateien installiert:
* Eclipse Mars (Modeling Edition)
* MyLyn
* MyLyn GitHub Connector

Außerdem wird ein GitClone-Task ausgeführt, der das Repository automatisch auscheckt. Für das Setup bitte folgende Schritte ausführen:

* Download des entsprechenden 64bit Eclipse Installers unter https://eclipse.org/downloads/ und ausführen der Executable-Datei.

* Wechsel in den _Advanced Mode_ (Nach Belieben auswählen, ob der Installer am selben Ort bleiben soll, oder nicht.) ![Switching to Advanced Mode](https://github.com/AxelBerres/SYMO4PD/blob/master/setup/screenshots/ScrSh1.png)

* Auswahl des Knotenpunktes _<User Products>_ und hinzufügen der Produkt-Setup Datei _SYMO4PD_IDE.setup_. Weiter mit _Next_. ![](https://github.com/AxelBerres/SYMO4PD/blob/master/setup/screenshots/ScrSh2.png)

* Auswahl des Knotenpunktes _<Eclipse Projects>_ und Hinzufügen der Projekt-Setup Datei _SYMO4PD.setup_ zum Katalog. ANSCHLIESSEND mit Doppelklick auf den _SYMO4PD_-Knoten das Projekt hinzufügen. Weiter mit _Next_. ![](https://github.com/AxelBerres/SYMO4PD/blob/master/setup/screenshots/ScrSh3.png)

* Im _Variables_-Fenster den _Root install folder_, sowie den _Installation folder name_ nach Belieben festlegen. Außerdem beim Feld _SYMO4PD Github repository_ die Option 2 (_HTTPS read-write_) auswählen und dann den GitHub Usernamen im erscheinenden Feld darunter eintragen. Weiter mit _Next_.
HINWEIS: Mit den bisherigen Einstellungen wird im _Root install folder_ ein Ordner mit dem angegebenen _Installation folder name_ erstellt. Darin wiederum werden drei Ordner erstellt:
-	_eclipse_ (enthält die Eclipse-Dateien)
-	_git_ (enthält die Repository-Dateien)
-	_ws_ (enthält die Workspace-Dateien)
Mit den Feldern _Installation location rule_, _worksapce location rule_ und _git clone location rule_ kann die Ordner-Orte bzw. Namen beliebig verändert werden.

* Abschließen des ersten Installations-Schrittes mit _Finish_, sowie anschließendes Akzeptieren des User Agreements UND der Licenses, dann eine Tasse Kaffee trinken.

* Im gestarteten Eclipse wird das Project-Setup ausgeführt und mit einem Fehler abgebrochen, siehe Status Leiste. Mit einem Klick auf das Setup-Symbol kann man das Installations-Protokoll einsehen und stellt fest, dass das notwendige Github Zertifikat fehlt (unable to find valid certification path to requested target).
![](https://github.com/AxelBerres/SYMO4PD/blob/master/setup/screenshots/ScrSh4.png)
Leider wurde noch keine funktionierende Möglichkeit gefunden, das Zertifikat hinzuzufügen/abrufbar abzulegen. Als (nicht optimaler) Workaround kann unter _Window->Preferences->Team->Git->Configuration_ einen Entry hinzugefügt werden, der die SSL-Verification ausschaltet: _AddEntry_, Key: _http.sslverify_, Value: _false_.
Anschließend kann das Setup mit _Help->Perform Setup Tasks…_ noch einmal manuell gestartet werden, und die Projekte am Repository werden automatisch ausgecheckt und zum Workspace hinzugefügt.
Da das Ausschalten der SSL-Verification nicht unbedingt ideal ist, kann der GIT-Checkout vorerst noch manuell mit dem eigenen Git-Client durchgeführt werden.
