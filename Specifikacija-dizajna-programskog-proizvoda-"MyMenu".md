# Specifikacija dizajna i programskog proizvoda za _Sustav za praćenje narudžbi u studentskom restoranu_
* **Kolegij**: Programsko inženjerstvo
* **Akademska godina**: 2023./2024.
* **Autor**: Tomislav Ćosić
* **Datum**: 20.4.2024

## 2.1 Opis slučajeva korištenja
Iz dijagrama slučaja korištenja vidljivo je kako u sustavu sudjeluju zaposlenik i student kao glavne uloge što se ujedno odražava na podjelu uloga unutar same aplikacije. Obje uloge moraju izvršiti slučaj korištenja "Prijava u sustav" (FZ-1) prije nego mogu pristupiti ostalim slučajevima u sustavu. Zaposlenik ima mogućnost izvršavanja slučaja korištenja "Kreiranje menija" (FZ-2) čime se kreira menija i pohranjuje u sustav, a radnja se proširuje sa slučajem "Definiranje dnevnog kataloga" (FZ-3) koji se ne može izvršiti ako ne postoji kreiran meni u sustavu.

Student može izvršiti slučaj korištenja "Naručivanje a la carte" (FZ-4) što se direktno nadovezuje na slučaj "Praćenje statusa narudžbe"(FZ-5) kojem se ne može pristupiti ako nije izvršeno naručivanje. Zaposlenik može pristupiti slučaju korištenja "Promjena statusa narudžbe" (FZ-6) čime direktno utječe na "Praćenje statusa narudžbe" (FZ-5) studenta jer ako zaposlenik ne promjeni status to se neće ni odraziti kod praćenja statusa sa strane studenta. Slučaj korištenja "Praćenje vremena za pripremu jela" (FZ-7) ujedno uključuje i slučaj korištenja "Promjena statusa narudžbe" (FZ-6) jer se vrijeme za pripremu prati na temelju promjene statusa od strane zaposlenika. Slučaj korištenja "Praćenje vremena za pripremu jela" omogućuje zaposleniku da pristupi slučaju "Prikazivanje vremena pripreme jela" (FZ-14) jer se vremena pripreme ne mogu prikazati ako nisu pohranjena negdje u sustavu.

Zaposlenik može izvršiti slučaj "Evidentiranje narudžbe" (FZ-8) čime omogućuje studentu da izvrši slučaj "Recenziranje narudžbe" (FZ-9). Nakon što student izvrši "Recenziranje narudžbe" može se izvršiti slučaj korištenja "Dobivanje bodova za poslanu recenziju" (FZ-10). Tek nakon što se izvrši slučaj FZ-10, student može izvršiti slučaj "Pretvaranje bodova u kupone" (FZ-11) na koji se proširuje slučaj "Korištenje kupona za smanjenje cijene narudžbe" (FZ-12). Nakon što je student predao recenziju (slučaj FZ-9), zaposlenik može izvršiti slučaj "Prikazivanje popularnosti jela" (FZ-13) jer popularnost jela direktno ovisi o recenzijama studenata. Slučaj "Preuzimanje izvještaja o jelima" (FZ-15) se može izvršiti samo ako su omogućeni slučajevi "Prikazivanje vremena pripreme jela" (FZ-14) i "Prikazivanje popularnosti jela" (FZ-13).

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/blob/master/Documentation/MyMenu.jpg)](https://github.com/foivz/pi2024-zadace-tcosic22/blob/master/Documentation/MyMenu.jpg)

_Slika 1. Dijagram slučajeva korištenja za "My Menu"_

## 2.2 Specifikacija slučaja korištenja 1
## 2.3 Specifikacija slučaja korištenja 2
## 2.4 Kompletan dijagram klasa
## 2.5 Kompletan model podataka (ERA dijagram)