# Willkommen bei My-Micropython-OTA-Updater wiki!
In diesem Wiki werde ich die Funktion und die Benutzung meines OTA-Updaters beschreiben.
# Voraussetzungen:
Diese OTA-Updater ist mit dem Micropython von M5Stack geschrieben worden. Ob er auch mit dem Micropython.org funktioniert habe ich bisher nicht getestet. Meine Testumgebung ist ein M5Stick C Plus (Firmware v1.11.6) mit ENVII-Sensor und Thonny 3.3.13. Die aktuelle Version von Thonny funktioniert leider nicht mit den M5-Geräten.

Die Updates müssen in einem Github Repository in der obersten Directory-Ebene liegen. Unterordner kann diese Version nicht handeln.
Die Versionierung muss nach den Vorgaben von Github, als als Tag vorliegen. Der Vergleich der Versionen erfolgt als Stringvergleich. Die dabei gegebenen Besonderheiten sind zu berücksichtigen!

Die Software besteht aus ota.py und benötigt im Dateisystem auf dem M5-Gerät in der selben Ebene noch die Dateien:
* wlansecrets.py - Für die Zugangsdaten zum Wlan.
* m5imports.py - Enthält die für M5 erforderlichen Importanweisungen.
* job.json - Enthält die erforderlichen Daten der upzudatenden Dateien.
* current_versions.json - Enthält die aktuellen Versionsnummern der upzudatenden Dateien.

Zum Erzeugen der beiden Json-Dateien gibt es die Tools mk_job_file.py und mk_current_versions.py. Diese brauchen nur bei der Einrichtung auf dem M5-Gerät ausgeführt zu werden.

# Funktion des Programms


 
