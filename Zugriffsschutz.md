# Zugriffsschutz

*[English version](Access-Protection)*

PCB-Control startet einen kleinen Webserver (Port 3020, sonst 3000/3200/3220), über den die
Oberfläche mit dem Hauptprogramm spricht. Er ist auch für die mobile Jog-Seite im Netzwerk erreichbar.

In GrooveControl/OpenBuilds CONTROL erlaubte dieser Server Anfragen von **jeder** Webseite
(`Access-Control-Allow-Origin: *`). Eine beliebige im Browser geöffnete Seite hätte so eine
Verbindung zur App öffnen und z. B. über `/runjob` G-Code an die Maschine schicken können.

## Was PCB-Control anders macht

- Bei jedem Start erzeugt das Programm ein zufälliges **Sitzungs-Token** und gibt es dem App-Fenster mit.
  Die Oberfläche schickt es bei der Socket.IO-Verbindung und bei `/runjob` und `/saveFile` mit.
- Eine Anfrage wird nur angenommen, wenn der Host lokal ist (`localhost`, IP-Adresse, einfacher
  Rechnername, `*.local`) **und** sie entweder das gültige Token trägt, von derselben Adresse kommt
  (mobile Jog-Seite im Browser) oder gar keine Herkunft (`Origin`) angibt.
- Anfragen an fremde Hostnamen werden komplett abgelehnt, nicht vertrauenswürdige schreibende
  Anfragen mit `403`.
- Die Wildcard-Header `Access-Control-Allow-*` sind entfernt.

Am G-Code, an Echtzeitbefehlen, der Queue und den Zeitabläufen ändert das nichts.

## Was man merkt

Normalerweise nichts. Die App und die mobile Jog-Seite im Browser des Handys funktionieren wie gewohnt. Eigene Skripte oder Webseiten, die bisher von außen auf die API
zugegriffen haben, werden jetzt abgewiesen.
