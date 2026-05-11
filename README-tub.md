
## Über
Nur temporäre (unordentliche) Notizen

## Datenbank
~/Data/sshfs/laser2folio-t-lbshar/laserfolio.sqlite

## Feststellungen
* Es scheint bei unseren Lizenzen im Json "Reference" zu fehlen, das eigentlich für den Namen genutzt wird. Dadruch wird nur eine Jahreszahl eingetragen
* Dateien mit Abbrüchen verschoben nach
    * tub/licenseList/_not working/
        * Das sind einige Felder mit dem Wert "FORBIDDEN", die zum Abbruch führen
    * tub/subscriptionList/_not working/
        * Meist (alle?) wegen Upload failed?
* Lizenverträge mit FORBIDDEN: Für die zwei TUB-Lizenverträge gibt es Probleme:
    * "laserID": "license:ccf943e7-a4de-4823-b068-65674e8e23f7" (Statista),
    * "laserID": "license:3c71a9af-fee4-4864-8dd5-4034a5a26836" (Emerald)
    * Da sind für predecessors (~Vorgänger), successors (~Nachfolger) und/oder linked licences as Note (~Verknüpfte Lizenz als Freitext) als Wert "FORBIDDEN" eingetragen, die das TIB-Script nicht mag. Ich vermute, das klärt sich am ehesten mit Blick in Laser direkt. Das scheinen Sonderfälle zu sein.
        * Workaround temporär: FORBIDDEN ignorieren

## Änderungen PHP
* util.php
    * neu
        * if ($pre =='FORBIDDEN') continue;
        * if ($su =='FORBIDDEN') continue;
        * if ($linked['license'] =='FORBIDDEN') continue;
    * if(isset($resource['licenses'])){
        * if(isset($resource['licenses']) && $resource['licenses'][0] !== 'FORBIDDEN'){



