# Instalazioa eta konfigurazioa

## 1. Beharrezko softwarea

Aplikazioa instalatzeko, honako osagai hauek behar dira:

- Apache2 web zerbitzaria.
- PHP.
- PHP MySQL eta PDO luzapenak.
- MySQL edo MariaDB datu-base zerbitzaria.
- Git (proiektua deskargatzeko).

Ubuntu edo Debian sistemetan, beharrezko paketeak instalatzeko:

```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php php-mysql git mariadb-server
```

## 2. Proiektua deskargatzea

GitHub-etik proiektua deskargatzeko:

```bash
git clone https://github.com/huugoo-v/E1T1-3WAG2.git
```

Ondoren, proiektuaren karpetara sartu:

```bash
cd E1T1-3WAG2
```

## 3. Apache-n instalatzea

Proiektuaren karpeta Apache-ren web direktorioan kokatu:

```bash
sudo cp -r E1T1-3WAG2 /var/www/html/
```

## 4. Datu-basea sortzea

Datu-basea sortzeko, proiektuaren `db/` karpetako `e1inbentarioa.sql` fitxategia inportatu behar da.

Terminaletik:

```bash
sudo mysql < db/e1inbentarioa.sql
```

SQL fitxategiak `e1inbentarioa` datu-basea eta beharrezko taulak sortzen ditu.

## 5. Datu-basearen konexioa konfiguratzea

`backend/config/db.php` fitxategian datu-basearen konexio-parametroak egiaztatu behar dira:

- DB_HOST: datu-basearen zerbitzaria.
- DB_NAME: datu-basearen izena.
- DB_USER: datu-basearen erabiltzailea.
- DB_PASS: erabiltzailearen pasahitza.

Konfigurazio lehenetsian `wesuser` erabiltzailea eta `123456` pasahitza agertzen dira. Benetako instalazioan, erabiltzaile eta pasahitz egokiak konfiguratu behar dira.

## 6. Aplikaziora sartzea

Apache zerbitzaria martxan dagoenean, nabigatzailean helbide hau ireki:

```text
http://localhost/E1T1-3WAG2/
```

Saioa hasteko orria zuzenean irekitzeko:

```text
http://localhost/E1T1-3WAG2/frontend/login.html
```

**Oharra:** aplikazioa Apache eta PHP bidez exekutatu behar da. Ez dira HTML fitxategiak zuzenean `file://` bidez ireki behar, backend-eko APIak ez bailuke behar bezala funtzionatuko.