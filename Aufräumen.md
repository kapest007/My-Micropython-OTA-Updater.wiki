Nach Beendigung der Updates wird dieser Programmteil nicht mehr benötigt und entfernt.
Dazu dient die Funktion **sauber_machen()**:

~~~
def sauber_machen():
    for o in objekts:
        try:
            del(o)
        except:
            pass
~~~
Sie arbeitet die Liste **objekts** ab, die die zu löschenden Objekte enthält.
~~~
objekts = [machine, time, network, SSID, PW, urequests, json, write_log, github_version_holen,
           lokale_version_holen, software_holen, jobs, json.loads]
~~~
Hier das Ergebnis eines Testlaufs:
~~~
66704
192.168.5.105
v0.0.0
v0.0.0
v0.0.007
v0.0.007
47296
63312
~~~