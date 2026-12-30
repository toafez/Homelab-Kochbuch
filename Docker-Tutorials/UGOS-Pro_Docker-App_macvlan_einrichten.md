
# Einrichtung eines macvlan-Netzwerkes für die UGOS-Pro Docker-App
Mit einem macvlan-Netzwerk in der Docker-Compose-Konfiguration der Docker-App in UGOS Pro lassen sich Container direkt in das physische Netzwerk einbinden. Jeder Container erhält eine eigene IP-Adresse und kann wie ein eigenständiges Gerät mit anderen Geräten im Netzwerk kommunizieren. Das ist besonders für Anwendungen geeignet, die eine separate IP-Adresse benötigen oder mit Geräten im lokalen Netzwerk (LAN) kommunizieren müssen.

## UGOS-Pro Systemsteuerung
- Öffne die _**Systemsteuerung**_, wähle _**Netzwerk**_ und wechsel zum Abschnitt _**Netzwerkverbindungen**_.

- Dort werden alle Netzwerk­schnittstellen angezeigt – unabhängig davon, ob sie verbunden sind oder nicht.

- Im folgenden Beispiel richten wir eine virtuelle Netzwerkbrücke für _**LAN1**_ ein. Klicke dazu auf die Schaltfläche _**Netzwerkbrücke**_.

  ![UGOS-Pro_Virtuelle_Netzwerkbrecke_010](/Docker-Tutorials/images/UGOS-Pro_Virtuelle_Netzwerkbrecke_010.png)

- Wähle den Punkt _**Virtuelle Brücke**_ aus dem Aufklappmenü aus.

  ![UGOS-Pro_Virtuelle_Netzwerkbrecke_020](/Docker-Tutorials/images/UGOS-Pro_Virtuelle_Netzwerkbrecke_020.png)

- Setze im geöffneten Fenster die Häkchen bei _**Virtuelle Netzwerkbrücke verwenden**_ sowie bei der gewünschten Netzwerkverbindung – in diesem Beispiel _**LAN1**_. Klicke anschließend auf _**Übernehmen**_.

  ![UGOS-Pro_Virtuelle_Netzwerkbrecke_030](/Docker-Tutorials/images/UGOS-Pro_Virtuelle_Netzwerkbrecke_030.png)

- Klicke im sich nun öffnenden Fenster auf _**Weiter**_ um fortzufahren.

  ![UGOS-Pro_Virtuelle_Netzwerkbrecke_040](/Docker-Tutorials/images/UGOS-Pro_Virtuelle_Netzwerkbrecke_040.png)

- Die virtuelle Netzwerkbrücke für _**LAN1**_ wurde erfolgreich eingerichtet. Du erkennst das an der Umbenennung der Netzwerkschnittstelle von _**LAN1**_ in _**VRB-LAN1**_ _(VRB steht für "Virtuelle Brücke" bzw. "Virtual Bridge")_.

  ![UGOS-Pro_Virtuelle_Netzwerkbrecke_050](/Docker-Tutorials/images/UGOS-Pro_Virtuelle_Netzwerkbrecke_050.png)

## UGOS-Pro Docker-App
- Öffne die _**UGOS Pro Docker App**_ und wähle _**Netzwerk**_. Dort werden alle bereits eingerichteten Netzwerkmodi angezeigt. Klicke auf die Schaltfläche _**+ Hinzufügen**_, um ein macvlan-Netzwerk einzurichten.

  ![UGOS-Pro_Docker-App_macvlan_010](/Docker-Tutorials/images/UGOS-Pro_Docker-App_macvlan_010.png)

- Gib im geöffneten Fenster unter _**Netzwerkname**_ einen kurzen, eindeutigen Namen für das macvlan-Netzwerk ein. In diesem Beispiel lautet der Name _**mvl**_.

- Wähle anschließend unter Modus die Option macvlan aus und wähle im Ausklappmenü als Netzwerkkarte die zuvor konfigurierte Netzwerkschnittstelle von _**VRB-LAN1**_ aus.

- Die IPv4-Konfiguration sollte standardmäßig bereits auf _**Ein**_ stehen. Unter _**Zuweisung**_ sollte außerdem bereits die Option _**Auto. Zuweisung**_ ausgewählt sein.

- Klicke abschließend auf die Schaltfläche _**Bastätigen**_ um das macvlan-Netzwerk zu erstellen.

  ![UGOS-Pro_Docker-App_macvlan_020](/Docker-Tutorials/images/UGOS-Pro_Docker-App_macvlan_020.png)

- Das macvlan-Netzwerk _**mvl**_ wurde erfolgreich erstellt und kann nun verwendet werden.

  ![UGOS-Pro_Docker-App_macvlan_030](/Docker-Tutorials/images/UGOS-Pro_Docker-App_macvlan_030.png)

## Docker-Compose Beispiel
Damit ein Container dem macvlan-Netzwerk beitritt, wird in der _**services**_-Sektion beim betreffenden Dienst ein _**networks**_-Abschnitt ergänzt. Zusätzlich wird das Netzwerk in der globalen _**networks**_-Sektion der Compose-Datei definiert. Im folgenden Beispiel wird das zuvor eingerichtete, extern verwaltetes Docker-Netzwerk namens _**mvl**_ verwendet.

```
services:

  # Docker Projektname
  project:
    image: ...
    ...
    ..
    . 

    # Das Netzwerk, dem der Container beitritt.
    networks:
      macvlan:

        # Feste IPv4-Adresse des Containers. Sie muss innerhalb des unten angegebenen Subnetzes liegen,
        # darf nicht anderweitig vergeben sein und sollte außerhalb des DHCP-Adressbereichs deines
        # Routers liegen.
        ipv4_address: 172.16.8.88

        # Die IPv6-Adresse des Containers sollte nur aktiviert werden, wenn das externe Netzwerk "mvl"
        # IPv6 unterstützt und die Adresse zu dessen IPv6-Subnetz gehört.
        # ipv6_address: "fd12:3456:789a:8::88"

networks:
  macvlan:

    # Name des physischen Netzwerkinterfaces des Docker-Hosts, beispielsweise mvl oder eth0.
    name: mvl

    # Ein bereits vorhandenes Docker-Netzwerk wird außerhalb dieser Compose-Datei verwaltet.
    external: true
```
