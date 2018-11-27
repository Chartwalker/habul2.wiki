# Deutsche Anleitung
## Motivation
Seit Firefox 60.* sind bestimmte Mechanismen ohne lange Vorlaufzeit und ohne hinreichend aktualisierte Dokumention zur rechtzeitigen Selbsthilfe vor der Umstellung einfach so mit "ich darf das" entfernt worden. 

Das ist typisch für Communities, die mehr gealterte Scriptkiddies als ausgebildete Servicetechniker sind, sie sind zwar sehr schnell, wenn es darum geht etwas zusammenzuhacken was bei ihnen selbst dank rüder Patches und undokumentieren Änderungen in der Registry läuft, aber schlecht wenn es darum geht bei allen Anwendern einen reibungslose Umstellung ohne "dirty hacks" zu bewirken. 

Man spart sich einfach so die Mühe eines Ablaufplanes und der rechtzeitigen Bereitstellung von Developerdocs und zieht sich lieber noch dran hoch den Restart wegen Plugin-Installation generell zu verbieten, statt sich daran zu erinnern, daß das Emailporgramm schon regulär vom Anwender jede Schicht neu gestartet und beendet wird - soviel zum Thema Übertreibung und Herbeireden von Problemem, die keine sind.

Am Ende des Theaters stellt man fest, daß Habul nicht mehr funktioniert und man wieder mit Tonnen von Spam vom Tagesgeschäft abgehalten worden ist. Spam stielt einem auf einem Hauptaccount jeden Tag 1-2h Lebenszeit, sind im Jahr rund 500 Stunden, die der Freizeit oder der bezahlten Leitungszeit fehlen und das bei Jedem, nur um den Lebensunterhalt einiger nigerianischer Vorschußtrickbetrüger, Vertriebskriminellen, Anlagebetrügen und Medikamentenfälschern sichern.

Eine Gesellschaft, die sich zwar um "links" und "rechts" kümmert, aber sich nicht in der lage sie den Ottonormal vor Kriminellen zu schützen, sondern sie als geschäftsmodell in die Politik entsendet, hat eigentlich keine Überlebenschance, aber dank jederzeit nachwachsender Dummheit, Beratungsresistenz und Gutmenschentum immer genug Opfer, die diese Zustände dulden und sich noch gut dabei fühlen. Wenn Sie das ok finden, dann sind sie hier völlig falsch.

Es ist also an der Zeit die Ärmel hochzukrämpeln und diesen Mißständen endlich mal den Kampf anzusagen. Jedes Jahr gehen wegen solchen arbeitsscheuen Kriminellen in den Verwaltungen, Parlamenten und Justiz bürgerliche Existenzen kaputt, sterben Menschen an Medikamentfakes, halten nicht mehr überlebensfähige Zombiebanken weiter am Leben und betreiben so auch ihren eigenen Untergang, früher oder später.

Also investieren wir doch lieber die 500h die zur Spamabwehr aufgewendet werden in einem Jahr um in allen Folgejahren Habul wieder lauffähig zu bekommen und es um weitere Fähigkeiten - bis hin vorbereiteten DSGVO-Unterlassungserklärungen und anwaltlichen Abwahnbriefen, Filtergenerator und Anbindung an das Mozilla-Antispamkonzept auszubauen und dann pfänden wir die ganze arbeitsscheu Spamindustrie solange bis sie Konkurs anmelden muss. Allein geht man ein - gemeinsam schaffen wir das also let's go!
## Vorgehensweise

## Bestandsaufnahme
Zunächst geht es mal darum herauszufinden was ist Kunst und was kann weg, also was vom alten Modul noch verwendbar ist und was gelöscht werden kann. 

### TODO-Liste
* Die MPL 1.1 wird von github nicht mehr unterstützt, also MPL 2.0
* die sonst übliche Vorgehensweise mit makefiles entfällt, da hier alles mit Scripten läuft und entsprechend fehleranfällig sind Links in leere, folglich wurden im ersten Schritt alle Habul1-Referenzen, die nicht direkt in das alte Modell verweisen in Habul2 umbenannt und im zweiten Schritt die Habul2-Referenzen auf das neue Modell umgebogen.
* 
