&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![IPv6Droid](https://github.com/pelzvieh/IPv6Droid/raw/1.0_Maintainance/IPv6Droid/src/main/res/drawable-hdpi/ic_launcher.png)



# Wofür ist IPv6Droid gut?

IPv6Droid ist ein IPv6-Tunnel-Client für Android, d.h. stellt IPv6-Unterstützung auf Android Mobilgeräten in Netzen zur Verfügung, die IPv6 selbst nicht unterstützen. Dies sind derzeit insbesondere alle deutschen Mobilfunknetze.

# Wie kommt IPv6Droid auf mein mobiles Gerät?

## Unterstützte Geräte

Die App kann grundsätzlich gleichermaßen auf Smartphones oder Tablets laufen, vielleicht sogar auf einem Android-Fernseher :-)

Auf dem Gerät muss eine der folgenden Versionen von Android laufen:
* 4.0.x, 4.1.x, 4.2.x, 4.3.x
* 5.0.x, 5.1.x
* 6.0.x
(und hoffentlich viele zukünftige).

**Sie benötigen keinen Root-Zugriff auf Ihr Gerät!**

Allerdings: Ein **Fehler in Android 4.4x** verhindert, dass IPv6Droid überhaupt funktioniert. Sollten Sie ihr Gerät für Root-Zugriff geöffnet haben, können Sie eine Option in IPv6Droid aktivieren, dieses Problem von Android zu umgehen; in diesem Fall wird IPv6Droid brutale Änderungen am IPv6-Routing Ihres Gerätes vornehmen.

Ich empfehle jedoch, IPv6Droid unter Android 4.4x nicht zu verwenden.

## IPv6Droid herunterladen und installieren
* direkt auf’s Gerät: [Google Play](https://play.google.com/store/apps/details?id=de.flyingsnail.ipv6droid)
* oder bauen Sie die App selbst: [[how to build]]

## Einen IPv6-Tunnel beantragen
Sie benötigen ein Konto bei SixXS und müssen darüber einen AYIYA-Tunnel beantragen. Folgen Sie der [10-Schritte-Anleitung](https://www.sixxs.net/faq/account/?faq=10steps) bis zu Schritt 6 (tunnel request phase).

**Passen Sie auf, dass Sie als Tunnel-Typ AYIYA beantragen**

Dieser Dienst ist kostenfrei, allerdings müssen Sie einige personenbezogene Daten und ein Erklärung über den geplanten Einsatz des Tunnels abgeben.

Innerhalb einiger Tage haben Sie Konto, Benutzername und Passwort für den Log-In und einen Ihnen zugeordneten Tunnel.

![Example screenshot of SixXS account listing](https://github.com/pelzvieh/IPv6Droid/raw/1.0_Maintainance/IPv6Droid/Documentation/Bildschirmfoto%20SixXS.png)

## IPv6Droid erstmals starten

Halten Sie Ihre SixXS-Kontodetails griffbereit und starten IPv6Droid. Sie gelangen direkt zu den Konto-Einstellungen. Geben Sie Usernamen und Passwort ein. Als TIC-Server geben Sie an: **tic.sixxs.net**

![Einstellungen](https://lh4.ggpht.com/UaLi6zrYaaJC45onxe57HqHpOou1SCl28Advytz-7Ic5pqDv-xeNUSBZHkPq7s2t5X8=h900)

Wechseln Sie zurück ins Hauptfenster und drücken den Knopf **Bitte starten** (oder auf das Abspielen-Symbol). Führen Sie diesen Schritt beim ersten Mal an einem Ort mit möglichst stabiler Netzverbindung aus.


![Hauptfenster](https://github.com/pelzvieh/IPv6Droid/raw/1.0_Maintainance/IPv6Droid/Documentation/Bildschirmfoto%20Handy%20Start.png)

Die Tunnel-Daten werden abgefragt und der IPv6-Tunnel sollte aufgebaut werden. Symbolisiert wird der Aufbau durch einen Fortschrittsbalken und eine Beschreibung der einzelnen Schritte.

![Hauptfenster mit laufendem Tunnel](https://lh6.ggpht.com/MHTSMXgOiWwKfmwduJqoJsd2H-_DMXHM1AmQEYIOUr14nzJ1sAPQFvtDehjeMgFlXYk=h900)

Am besten testen Sie gleich, ob IPv6 nun auf Ihrem Gerät funktioniert, z.B. mit folgendem Dienst: http://test-ipv6.com

# Weitere Informationen

* Lesen Sie die [[Anleitung]]. Und tragen Sie gerne etwas zu IPv6Droid bei!
* Treten Sie der IPv6-Gruppe auf [Google Plus](https://plus.google.com/communities/117623321213806991611) bei.

# Lizenzen

Die App steht unter den folgenden Lizenzen:

* [[License for Android specific sources]]
* [[License for protocol specific sources]]
* [[License for Google icons]]


# Was kann ich zu IPv6Droid beitragen?

Der Quellcode der App steht unter der GPL - helfen Sie, die App weiter zu entwickeln!

# Datenschutzerklärung

[Lesen](http://www.flying-snail.de/datenschutzrichtlinie.html#ipv6droid)