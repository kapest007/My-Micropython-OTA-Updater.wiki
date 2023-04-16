# Logging
Da dieser OTA-Updater meist in Umgebungen zum Einsatz kommt in denen das Ablesen eines Displays nicht möglich ist, ist ein Log-Mechanismus eingebaut. Dieser gibt Rückmeldungen über erfolgreiche und fehlgeschlagene Vorgänge. Diese werden in die Datei **log.txt** geschrieben.

Beispiel:  

Hier die Log-Einträge in **log.txt** für ein erfolgreiches Update:
~~~
2023-04-16 Sun 17:58:02 - Update wird begonnen.  
2023-04-16 Sun 17:58:04 - ota.py ist noch aktuell. 
2023-04-16 Sun 17:58:10 - Home_Markiese.py wurde von v0.0.000 auf v0.0.007 aktualisiert.
2023-04-16 Sun 17:58:10 - Updateprozess beendet.
~~~



