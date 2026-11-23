# Proiektuaren arkitektura

Aplikazioa frontend, backend eta datu-basearen artean banatuta dago. Banaketa horri esker, atal bakoitzak bere funtzioa betetzen du modu independentean.

## Frontend

`frontend/` karpetan erabiltzaileak ikusten duen interfazea dago.

Erabilitako teknologiak:

- HTML: orrien egitura definitzeko.
- CSS: elementuen diseinua eta itxura kontrolatzeko.
- JavaScript: erabiltzailearen ekintzak kudeatzeko eta APIarekin komunikatzeko.

JavaScript-ek `fetch()` funtzioa erabiltzen du PHP APIari eskaerak bidaltzeko eta JSON formatuan jasotako erantzunak prozesatzeko.

## Backend

`backend/` karpetan zerbitzariaren aldeko logika dago.

Bi atal nagusi ditu:

- `api/`: aplikazioaren APIko PHP fitxategiak.
- `config/`: datu-basearen konexioa eta saioen konfigurazioa.

Backend-aren ardura nagusiak erabiltzaileen autentifikazioa, datuen baliozkotzea, baimenen kontrola eta datu-baseko kontsultak egitea dira.

## Datu-basea

`db/` karpetan `e1inbentarioa.sql` fitxategia dago.

Fitxategi horrek aplikazioak erabiltzen duen datu-basearen egitura eta hasierako datuak definitzen ditu.

## Komunikazioaren funtzionamendua

1. Erabiltzaileak frontend-eko ekintza bat egiten du.
2. JavaScript-ek eskaera bat bidaltzen dio PHP APIari `fetch()` erabiliz.
3. PHP-k eskaera jasotzen du eta datuak balioztatzen ditu.
4. Backend-ak datu-basearekin komunikatzen da PDO erabiliz.
5. PHP-k emaitza JSON formatuan itzultzen du.
6. JavaScript-ek erantzuna prozesatzen du eta interfazea eguneratzen du.

## Direktorioen egitura

```text
E1T1-3WAG2/
│
├── backend/
│   ├── api/
│   └── config/
│
├── db/
│   ├── e1inbentarioa.sql
│   └── .htaccess
│
├── frontend/
│   └── HTML, CSS eta JavaScript fitxategiak
│
├── .htaccess
├── index.html
└── README.md
```