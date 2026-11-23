<h1><span>API dokumentazioa</span></h1><p><span>Aplikazioaren backend-ak PHP bidez garatutako API bat erabiltzen du. APIaren bidez, frontend-ak datu-baseko informazioa kontsultatu eta aldatu dezake.</span></p><p><span>Eskaerak JavaScript-eko </span><code><span>fetch()</span></code><span> funtzioaren bidez bidaltzen dira, eta erantzunak JSON formatuan jasotzen dira.</span></p><h2><span>API nagusiak</span></h2>
Fitxategia | Funtzioa
-- | --
login.php | Erabiltzailearen saioa hastea.
logout.php | Erabiltzailearen saioa ixtea.
baliabideak.php | Baliabideak zerrendatzea, bilatzea eta ID bidez kontsultatzea.
sortuBaliabide.php | Baliabideak sortzea edo eguneratzea.
ezabatuBaliabide.php | Baliabideak ezabatzea.
erabiltzaileak.php | Erabiltzaileak kudeatzea.
mugimenduak.php | Baliabideen mugimenduak kontsultatzea.
sesioaBalidatu.php | Erabiltzailearen saioa eta rola egiaztatzea.

<h2><span>Saioa hasteko prozesua</span></h2><ol start="1"><li><p><span>Erabiltzaileak bere kredentzialak sartzen ditu.</span></p></li><li><p><span>Frontend-ak datuak </span><code><span>login.php</span></code><span> APIra bidaltzen ditu.</span></p></li><li><p><span>Backend-ak erabiltzailea egiaztatzen du.</span></p></li><li><p><span>Datuak zuzenak badira, saioa sortzen da.</span></p></li><li><p><span>Erabiltzailea aplikazioaren atal babestuetara sartzen da.</span></p></li></ol><h2><span>Baliabideen kudeaketa</span></h2><p><span>Aplikazioak baliabideen CRUD eragiketak eskaintzen ditu:</span></p><ul><li><p><strong><span>Create:</span></strong><span> baliabide berriak sortzea.</span></p></li><li><p><strong><span>Read:</span></strong><span> baliabideak kontsultatzea.</span></p></li><li><p><strong><span>Update:</span></strong><span> baliabideen informazioa eguneratzea.</span></p></li><li><p><strong><span>Delete:</span></strong><span> baliabideak ezabatzea.</span></p></li></ul><p><span>Eragiketa horiek PHP APIaren bidez egiten dira, eta erabiltzailearen baimenak egiaztatzen dira.</span></p><h2><span>Erantzunen formatua</span></h2><p><span>APIak JSON formatuko erantzunak erabiltzen ditu, frontend-ak informazioa modu errazean prozesatu ahal izateko.</span></p>