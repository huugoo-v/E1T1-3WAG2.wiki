# Mantentze-lanak eta eguneraketak

Aplikazioaren funtzionamendu egokia bermatzeko, beharrezkoa da proiektua eta zerbitzariaren osagaiak eguneratuta mantentzea.

## Git bidezko eguneraketak

Proiektuaren azken bertsioa deskargatzeko, lehenik proiektuaren direktorioan sartu:

```bash
cd /var/www/html/E1T1-3WAG2
```

Ondoren, urrutiko errepositorioko aldaketak eskuratu:

```bash
git pull origin main
```

## Apache zerbitzaria berrabiaraztea

Apache zerbitzaria berrabiarazteko:

```bash
sudo systemctl restart apache2
```

Zerbitzuaren egoera egiaztatzeko:

```bash
sudo systemctl status apache2
```

## Erroreen egiaztapena

Apache-ren erroreak kontsultatzeko:

```bash
sudo tail -f /var/log/apache2/error.log
```

## Konexio-arazoak

Datu-basearekiko konexio-arazoak gertatzen badira, honako elementu hauek egiaztatu behar dira:

- Datu-basearen zerbitzaria martxan dagoela.
- `db.php` fitxategiko erabiltzaile-izena eta pasahitza zuzenak direla.
- `e1inbentarioa` datu-basea sortuta dagoela.
- PHP-ren `pdo_mysql` luzapena instalatuta eta aktibatuta dagoela.

## Gomendioak

- Aplikazioa eguneratu aurretik, datu-basearen kopia bat egitea.
- Zerbitzariaren log-ak aldizka aztertzea.
- Erabiltzaile eta pasahitz seguruak erabiltzea.
- PHP eta Apache eguneratuta mantentzea.