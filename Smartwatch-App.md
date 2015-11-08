### 1. Entwicklungsumgebung


Um für Android Wear Smartwatches zu entwickeln, müssen im SDK-Manager (Tools->Android->SDK-Manager) folgende Pakete installiert worden sein:
- mindestens eine SDK Platform ab API Level 20 (Android 4.4W2)
- Android SDK Tools ab Version 23
- Android SDK Build Tools
- Google USB Driver


Verbinden der Smartwatch mit Android Studio
Ich habe das Deployen und Debuggen nur über einen Umweg zum Laufen bekommen:
- Smartphone per USB an den Rechner anschließen
- Smartwatch über Bluetooth mit dem Handy verbinden
- auf der Smartwatch "Bluetooth Debugging einschalten"
- in der Android Wear App auf dem Smartphone unter Einstellungen "Bluetooth Debugging" einschalten
- unter Host sollte noch keine Verbindung bestehen
- In der Windows Konsole unter ...\AppData\Local\Android\sdk\platform-tools folgende Befehle eingeben:
    * "adb" für eine Übersicht über die Platform tools
    * "adb devices" für eine Übesicht über verbundene Geräte (dort sollte nur das Handy erscheinen)
    * "adb forward tcp:1234 localabstract:/adb-hub" für das Weiterleiten der Verbindung an die Watch
    * "adb connect localhost:1234" für das Verbinden von Android Studio mit der Watch (jetzt müsste unter die Watch unter devices aufgeführt sein)
    * "adb disconnect" Um die Uhr wieder zu entfernen

Wenn unter "adb devices" beide Geräte erscheinen und in der Android Wear App auf dem Smartphone unter Einstellungen->BluetoothDebugging Host und Ziel verbunden sind, kann in Android Studio mit der bereits angelegten Run Configuration "wear" die App auf der Uhr ausprobiert werden (inkl. umfangreichem Ressourcenmonitor)


Wer einen Treiber für die LG Urbane Watch findet, der Android Studio die Uhr erkennen lässt, möge ihn bitte hier mit den Anderen teilen...