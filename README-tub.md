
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
* Subscriptions mit Problemen
    * Property [agreementStatus] of class [class org.olf.erm.SubscriptionAgreement] cannot be null (Grund scheinbar: bereits gelöscht und nur noch Rumpfdaten mit dieser Info in Laser)
        * subscription:1ae44da4-6c2a-48e8-85bb-817abfb73480 (Springer Nature Journals / PuR)
        * subscription:3d07ae58-4a63-44b6-b960-cecd984f0a12 (Test VDE E-Journals Fachzeitschriften für Elektrotechnik, Automation und Gebäudetechnik (via Content-Select))
        * subscription:3f1c4d96-8a3b-4b19-bcaf-1d32a4b889b1 (Springer Nature Journals / PuR)
        * subscription:4a51f973-7ae0-4593-ad88-3b012abec9a4 (ACM Digital Library)
        * subscription:6c81232b-6f38-4afa-9c50-740b72e38ba1 (Statista DACH)
        * subscription:9c4b6b52-e30a-4840-9915-111b78b1388c (Test VDE E-Journals Fachzeitschriften für Energietechnik, Energie- Versorgung und Energiewirtschaft (via Content-Select))
        * subscription:bcb450fc-41b9-4278-86d0-bfcb92e2c2fa (AIAA Journals and Meeting Papers)
        * subscription:e0eb73cc-0b81-432c-b63e-0ba639fcfb81 (DIN Normen Test Kopie)
    * Property [startDate] of class [class org.olf.erm.Period] cannot be null
        * subscription:bd9bacf9-54c6-4687-9d34-1a81d76ec0b9 (Elsevier: E-Journals (DEAL) 2023-2028)
    * 

## Änderungen PHP
* util.php
    * neu
        * if ($pre =='FORBIDDEN') continue;
        * if ($su =='FORBIDDEN') continue;
        * if ($linked['license'] =='FORBIDDEN') continue;
    * if(isset($resource['licenses'])){
        * if(isset($resource['licenses']) && $resource['licenses'][0] !== 'FORBIDDEN'){



