# Deutsche Anleitung
## Motivation
Seit Firefox 60.* sind bestimmte adhoc-hook-Mechanismen ohne lange Vorlaufzeit und ohne hinreichend aktualisierte Dokumention zur rechtzeitigen Selbsthilfe vor der sauberen Umstellung auf das neue Modell einfach so mit "ich darf das" entfernt worden. 

Das ist typisch für Communities, die mehr gealterte Scriptkiddies als ausgebildete Servicetechniker sind. Die sind zwar sehr schnell, wenn es darum geht etwas dokumentationsfrei zusammenzuhacken was bei ihnen selbst dank rüder Patches und undokumentieren Änderungen in der Registry läuft, aber schlecht wenn es darum geht bei allen Anwendern einen reibungslose Umstellung ohne "dirty hacks" zu bewirken, aber sie dürfen das - sagen sie.

Man spart sich einfach so die Mühe eines Ablaufplanes und der rechtzeitigen Bereitstellung von Developerdocs und zieht sich lieber noch dran hoch den Restart wegen Plugin-Installation generell zu verbieten, statt sich daran zu erinnern, daß das Emailporgramm schon regulär vom Anwender wegen zu hohem load von Javaspeichermüll jede Schicht neu gestartet und beendet wird - soviel zum Thema Übertreibung und Herbeireden von Problemem, die keine sind.

Am Ende des ich-darf-das-Theaters stellt man fest, daß Habul nicht mehr funktioniert und man wieder mit Tonnen von Spam vom Tagesgeschäft abgehalten worden ist. Spam stielt einem auf einem Hauptaccount mit mehreren Emailadressen jeden Tag 1-2h Lebenszeit, sind im Jahr rund 500 Stunden, die jedem an der Freizeit oder an der bezahlten Leitungszeit fehlen und das nur, um den Lebensunterhalt einiger nigerianischer Vorschußtrickbetrüger, Piratereivertriebler, Falschgeldbetrüger und Medikamentenfälschern sichern.

Eine Gesellschaft, die sich zwar um "links" und "rechts" kümmert, aber sich nicht mehr in der Lage sieht den Ottonormal vor Kriminellen zu schützen, sondern sie noch als parteiliches Geschäftsmodell in die Politik entsendet, hat eigentlich keine Überlebenschance, aber dank jederzeit wegen Fastfoodernährung reichlich nachwachsender Dummheit, hospitalischer Beratungsresistenz und an Drogenmißbrauch grenzendes Gutmenschentum immer genug Opfer, die diese Zustände dulden und sich noch gut dabei fühlen.** Wenn Sie das alles noch ok finden, dann sind sie hier völlig falsch.**

Es ist also an der Zeit die Ärmel hochzukrämpeln und diesen Mißständen endlich mal den Kampf anzusagen. Jedes Jahr gehen wegen solchen arbeitsscheuen Kriminellen in den Verwaltungen, Parlamenten und Justiz fleißige, bürgerliche Existenzen kaputt, sterben Menschen an Medikamentfakes, vermehren nicht mehr überlebensfähige Zombiebanken die Staatsschulden und betreiben so auch ihren eigenen Untergang, früher oder später.

Also investieren wir doch lieber die 500h die zur Spamabwehr so oder so noch aufgewendet werden in einem Jahr, um in allen Folgejahren Habul wieder lauffähig zu bekommen und Habul noch um weitere Fähigkeiten - bis hin vorbereiteten DSGVO-Unterlassungserklärungen und anwaltlichen Abwahnbriefen, Filtergenerator und Anbindung an das Mozilla-Antispamkonzept auszubauen und dann pfänden wir die ganze arbeitsscheue Spamindustrie solange bis die Schwarte hnacklt und sie alle Konkurs anmelden müssen. 

**Allein geht man ein - gemeinsam schaffen wir das also let's go!**

## Sponsoring
Die Hälfte des Sponsorengelder dieses Projekts geht an das [Medienprojekt Kaiserrundfunk zur Aufklärung über das was hier wirklich ist und das was hier nach Aktenlage nicht ist](https://www.patreon.com/kaiserrundfunk) , andernfalls wird das Ankommen in der Realität einer Weltwirtschaftskrise brutal. Wenn Du nicht weißt worum es geht, dann zieh den Finger und lese mal die Rubrik Deutschland und Cartons bei [Hartgeld.com](http://www.hartgeld.com)
## Vorgehensweise

## Bestandsaufnahme
Zunächst geht es mal darum herauszufinden was ist Kunst und was kann weg, also was vom alten Modul noch verwendbar ist und was gelöscht werden kann. 

### TODO-Liste
* Die MPL 1.1 wird von github nicht mehr unterstützt, also MPL 2.0
* die sonst übliche Vorgehensweise mit makefiles entfällt, da hier alles mit Scripten läuft und entsprechend fehleranfällig sind Links in leere, folglich wurden im ersten Schritt alle Habul1-Referenzen, die nicht direkt in das alte Modell verweisen in Habul2 umbenannt und im zweiten Schritt die Habul2-Referenzen auf das neue Modell umgebogen.
* 
