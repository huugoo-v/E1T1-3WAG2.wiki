# Segurtasuna eta sarbide-kontrola

Aplikazioak segurtasun-neurriak erabiltzen ditu erabiltzaileen informazioa eta baliabideak babesteko.

## Erabiltzaile motak

Bi erabiltzaile-rol daude:

### Admin

Administratzaileak baimen zabalagoak ditu:

- Erabiltzaileak zerrendatzea.
- Erabiltzaile berriak sortzea.
- Erabiltzaileen datuak aldatzea.
- Erabiltzaileak ezabatzea.
- Aplikazioaren kudeaketa administratiboa egitea.

Azken administratzailea ezin da ezabatu edo erabiltzaile arrunt bihurtu.

### User

Erabiltzaile arruntak aplikazioaren funtzio baimenduak erabil ditzake, baina ezin ditu beste erabiltzaileak administratu.

## Autentifikazioa

Aplikazioaren atal babestu guztietara sartzeko saioa hasi behar da.

Saioa hasteko orria (`login.html`) da salbuespen bakarra.

Saioa baliozkotzeko, `sesioaBalidatu.php` APIa erabiltzen da.

## Saioen kudeaketa

- Saioek ordubeteko iraupena dute jarduerarik gabe.
- Eskaera bakoitzean erabiltzailearen saioa eta rola egiaztatzen dira.
- Erabiltzailea ezabatzen bada edo bere rola aldatzen bada, aldaketa hurrengo eskaeran aplikatzen da.
- Saioa hastean, saioaren IDa berritzen da.

## Pasahitzen babesa

Erabiltzaileen pasahitzak ez dira testu arruntean gordetzen. PHP-ren `password_hash()` funtzioa erabiltzen da pasahitzak hash moduan gordetzeko.

Gainera, bost saio-hasierako saiakera huts egin ondoren, minutu bateko blokeoa aplikatzen da.

## Datuen baliozkotzea

Datuen baliozkotzea bi mailatan egiten da:

- Bezeroaren aldean: JavaScript bidez.
- Zerbitzariaren aldean: PHP bidez.

Horrela, erabiltzaileak bidalitako datuak egiaztatzen dira datu-basean gorde aurretik.

## Fitxategien babesa

`.htaccess` fitxategien bidez direktorio eta konfigurazio jakin batzuetarako sarbidea mugatzen da:

- `.git` direktorioa blokeatzea.
- Direktorioen zerrendak ezkutatzea.
- Konfigurazio-fitxategiak babestea.
- SQL dump fitxategietarako zuzeneko sarbidea blokeatzea.
- Frontend-eko orrien cachea kontrolatzea.

Babes-neurri horiek behar bezala aplikatzeko, Apache-ren `AllowOverride All` konfigurazioa eta beharrezko moduluak aktibatuta egon behar dira.