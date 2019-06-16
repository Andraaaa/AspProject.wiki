Tema projekta je prodavnica.
Funkcionalnosti:
CRUD Api za Proizvode
CRUD Api za Ordere
CRUD Api za Usere
CRUD Api za Grupe
CRUD Api za Kategorije
CRUD Web MVC za Proizvode i za Kategorije

Za svaki api postoji pretraga.Postoji validacija podataka,svaki api zahtev je obradjen statusnim kodovima. Arhitektura je razdvojena po projektima.Posto ima puno obradjenih entiteta u projektu EfCommand i projektu Application,komande i interfejsi su razdvojeni po zasebnim folderima.Unutar projekta Application,Lokacija Interfejsa je Application/Commands/Entitet/Interfejs.Prilikom selekcije proizvoda korisnik mora biti ulogovan da bi mogao da izlista sve proizvode.Swagger specifikacija je implementirana u projekat,ali iz nekog meni trenutno nepoznatnog razloga se ne dobija rezultat koji swagger treba da daje. 

Dijagram baze podataka:
https://imgur.com/a/TFbbYPU

