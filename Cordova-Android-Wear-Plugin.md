Hier kurz eine Zusammenfassung der notwendigen Schritte, um eine Wear-App in eine Ionic-App zu integrieren. 
Eine Android Wear App kann entweder Standalone bestehen oder zusammen mit einer Android Companion-App mit der sie kommunizieren kann. Wir geben also die Ionic App als Companion-App app aus, um den bestehenden Kommunikationskanal über das Plugin von tgardner https://github.com/tgardner/cordova-androidwear zu benutzen. 

### Wear-App in Ionic-App integrieren

Alle Permissions, die in der Manifest der Wear-App enthalten sind auch in das Manifest der Ionic-App eintragen

Wear-App und Ionic-App müssen den selben Package-Namen und die selbe Versionsnummer tragen. 
Einstellbar ist dies in der Ionic-App unter /config.xml - Dort einfach für das Attribut id den Package-Namen der MainActivity angeben

Wear-App mit Debug-Zertifikat signen und in den Ordner /platforms/android/res/raw der Ionic-App kopieren

XML Datei mit dem Namen <nameDerEbenKopiertenAPK>_desc.xml unter /platforms/android/res/xml mit folgendem Inhalt erstellen:  
> `<wearableApp package="[Full.Package.Name]"> 
  <versionCode>1</versionCode>
  <versionName>1.0</versionName>
  <rawPathResId>[NameDerWearAPK]</rawPathResId> 
</wearableApp>`

In der Manifest-Datei der Ionic-App innerhalb des Application-Tags einen meta-data Tag einfügen:
> `<meta-data android:name="com.google.android.wearable.beta.app" android:resource="@xml/[NameDerWearAPK + _desc]"/>`

Nun kann die Ionic App gebaut werden und pusht bei Installation automatisch die Wear-App auf die verbundene Smartwatch


### Android Wear Communication Plugin in die Ionic-App einfügen

einfach in das Ionic Projekt navigieren und ausführen:

> `cordova plugin add net.trentgardner.cordova.androidwear`