# Datu-basearen dokumentazioa

Aplikazioak MySQL edo MariaDB erabiltzen du informazioa gordetzeko eta kudeatzeko.

## Datu-basearen izena

`e1inbentarioa`

Datu-basearen egitura eta hasierako datuak `db/e1inbentarioa.sql` fitxategian daude.

## Konexioa

Datu-basearekiko konexioa `backend/config/db.php` fitxategian konfiguratzen da.

Konexiorako parametro nagusiak:

- `DB_HOST`: zerbitzariaren helbidea.
- `DB_NAME`: datu-basearen izena.
- `DB_USER`: konexiorako erabiltzailea.
- `DB_PASS`: konexiorako pasahitza.

## Datu-basearekiko komunikazioa

Backend-ak PDO erabiltzen du datu-basearekin komunikatzeko.

PDO bidez, aplikazioak datuak kontsultatu, sortu, aldatu eta ezabatu ditzake.

## Datu-basearen inportazioa

Datu-basea instalatzeko, proiektuaren `db/e1inbentarioa.sql` fitxategia exekutatu behar da.

```bash
sudo mysql < db/e1inbentarioa.sql
```

Inportazioa amaitu ondoren, datu-basea erabilgarri egongo da, betiere konexio-parametroak behar bezala konfiguratu badira.