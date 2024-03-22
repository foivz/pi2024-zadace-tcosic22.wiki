# Specifikacije softverskih zahtjeva za _Sustav za praćenje narudžbi u studentskom restoranu_
* **Kolegij**: Programsko inženjerstvo
* **Akademska godina**: 2023./2024.
* **Autor**: Tomislav Ćosić
* **Datum**: 21.3.2024

## 1. Uvod
### 1.1 Svrha
Svrha ovog dokumenta jest iznijeti sve potrebne specifikacije za razvoj „Sustava za praćenje narudžbi u studentskom restoranu“ koje su dane od strane nastavnika na kolegiju Programskog inženjerstva. Ovaj dokument je namijenjen osobama koje će razvijati softver, dizajnerima te projekt menadžerima kojima će ove specifikacije biti nit vodilja prilikom izrade novog softverskog rješenja. One jasno opisuju što se očekuje od budućeg softvera, kome će biti namijenjen te služe kao potvrda o sklapanju suradnje između naručitelja softvera i osoba koje će ga isporučiti.
Struktura dokumenta se temelji na predlošku danom od strane nastavnika na kolegiju Programskog inženjerstva.

### 1.2 Opseg
Problemska domena pokriva područje rada studentskog restorana. Uvodi se novo softversko rješenje _MyMenu_ koje bi trebalo olakšati rad trenutnog sustava i pomoći pri poboljšanju usluge. Služi kao potpora već postojećem sustavu naručivanja u studentskom restoranu tako što nudi nova poboljšanja studentima i zaposlenicima. Uz trenutnu mogućnost naručivanja jela uživo u studentskom restoranu preko studentske X-ice, softversko rješenje uvodi novi način naručivanja jela pomoću aplikacije. Studenti će se moći prijaviti u aplikaciju MyMenu pomoću X-ice ili JMBAG-a te će moći naručiti jelo po želji bez dodatnog čekanja na red u studentskom restoranu. Time bi se trebale smanjiti potencijalne gužve u studentskom restoranu, a uz to će se moći evidentirati narudžba i njen trenutni status.

Status narudžbe | Opis
-|-
Narudžba zadana | zaprimljen zahtjev za narudžbu
U obradi | narudžba je u tijeku pripreme
Jelo pripremljeno | narudžba je završena
Posluženo | narudžba je preuzeta od strane studenta

_Tablica 1. Mogući statusi narudžbe_

Uz potporu pri naručivanju, MyMenu će dodati novu uslugu recenziranja jela od strane studenata. Svaki student će nakon konzumiranja jela dobiti mogućnost da ostavi recenziju za to jelo na skali od 1 do 5 što uključuje njegovo zadovoljstvo sa okusom i količinom hrane te po želji dodatan komentar. Time će se dati do znanja zaposlenicima koja jela su poželjnija od drugih, a studenti, koji su ostavili povratnu informaciju, biti će nagrađeni kuponima.

Kroz aplikaciju će se moći pratiti i vrijeme pripreme svake narudžbe što će dati do znanja zaposlenicima koja jela zahtijevaju možda previše vremena za pripremu te time usporavaju protok narudžbi. Dok će se preko studentskih recenzija moći vidjeti koja jela su najpopularnija u određenom danu, tjednu ili mjesecu. Sve to će utjecati na izbor jela za izradu budućih menija tj. koja jela će biti najpoželjnija i stvarati najmanje zastoja prilikom naručivanja.

Poredak | Stavke menija  
-|-
1.|Juha
2.|Glavno jelo
3.|Prilog
4.|Desert

_Tablica 2. Stavke potrebne za kreiranje dnevnog menija_

### 1.3 Definicije, akronimi i skraćenice
* **studentska X-ica**- službeni dokument kojeg posjeduje svaki redovni student preko kojeg je evidentiran u sustav za praćenje studenata te mu omogućuje hranjene u studentskom restoranu po nižoj cijeni
* **JMBAG**- skraćeno od Jedinstveni Matični Broj Akademskog Građana, dodjeljuje se pri upisu u visokoobrazovnu ustanovu
* **SCVZ**- skraćeno od Studentski centar Varaždin
* **a la carte**- mogućnost naručivanja jela neovisno o unaprijed zadanom meniju tj. odabir skupa jela po želji

### 1.4 Reference
1. Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu
2. Specifikacija softverskih zahtjeva – Predložak
3. Smjernice za pisanje zahtjeva

### 1.5 Struktura dokumenta
(dodaj na kraju)

## 2. Općeniti opis
### 2.1 Perspektiva proizvoda
MyMenu je zamišljen kao aplikacija koja obuhvaća već postojeće usluge studentskog restorana kao što su naručivanje jela i evidentiranje narudžbi, a uz to će nuditi i dodatne funkcionalnosti koje da sada nisu bile u uporabi. Softversko rješenje će se realizirati kao desktop aplikacija kako bi ju zaposlenici mogli koristiti na službenim računalima studentskog restorana, a studenti na svojim pametnim računalima. Iako bi bilo poželjno da se razvije i mobilna verzija aplikacije kako bi bila dostupna što većem broju studenata, za sada to nije planirano u sklopu ovih zahtjeva. Baza podataka će biti centralizirana jer joj pristupaju samo zaposlenici studentskog restorana preko službenih računala. Aplikacija će biti u interakciji sa sustavom naplaćivanja u studentskom restoranu jer će na temelju uspješno odrađene transakcije moći kreirati evidenciju za narudžbu. Osim toga, u svrhu provjere ispravnosti studentske X-ice, MyMenu mora imati interakciju sa Informacijskim sustavom studentskih prava (ISSP) iz kojeg će vaditi podatke o studentu.

MyMenu ne koristi nikakav dodatan hardver ili komunikacijske tehnologije već će ukoliko je to potrebno, taj posao obavljati operacijski sustav ili "runtime" okruženje.

### 2.2 Funkcije proizvoda
Očekivane funkcije budućeg softverskog rješenja:
* _Prijava studenta u aplikaciju_- Studenti se prijavljuju u aplikaciju pomoću X-ice ili svog JMBAG-a i korisničke lozinke.
* _Naručivanje jela preko aplikacije_- Studenti prijavljeni u aplikaciju mogu naručiti jedan od menija definiranih za taj dan.
* _Praćenje statusa narudžbe_- Nakon što naruči jelo preko aplikacije, student može pratiti status njegovog izvršavanja, od samog zaprimanja zahtjeva pa do završetka narudžbe. Prilikom promjene statusa narudžbe, bilježi se trenutno vrijeme kako bi se na kraju dobilo ukupno vrijeme potrebno za pripremu i izvršenje narudžbe.
* _Recenziranje naručenih jela_- Svaki student ima pravo jednom recenzirati naručeni meni davanjem ocjene od 1 do 5 te dodatnog komentara u svrhu poboljšanja usluge i ponude hrane
* ** _Korištenje kupona_- Student koji ostavi recenziju za nagradu dobiva kupon koji može koristiti prilikom naručivanja kako bi umanjio cijenu narudžbe**
* _Evidencija studentskih narudžbi_- Svaka narudžba studenta mora biti evidentirana bez obzira radi li se o narudžbi preko aplikacije ili uživo na blagajni. Evidencija sadrži broj X-ice studenta, datum i vrijeme, naručeni meni, cijenu narudžbe, popust (ako se koristi kupon).
* _Kreiranje dnevnog menija_- Zaposlenici za svaki dan u tjednu kreiraju 3 različita menija od kojih svaki mora imati određene stavke kako bi bio valjan: juhu, glavno jelo, prilog i desert.
* ** _Analiza recenzija studenata_- Na kraju dana, tjedna ili mjeseca, uzimaju se u obzir sve recenzije studenata te se prema tome rangiraju sva jela i pronalazi se najpopularnije među njima. **
* ** _Analiza vremena pripreme narudžbi_- Gledajući ukupno vrijeme potrebno za pripremu svake narudžbe, pronalaze se jela koja zahtijevaju previše vremena za pripremu i potencijalno se moraju maknuti iz ponude.**
* _Izvještavanje o narudžbama_- Na temelju analize popularnosti i vremena pripreme jela, zaposlenici mogu kreirati izvještaj za jela u određenom danu, tjednu i mjesecu. Izvještaj se predaje voditelju menze koji na temelju rezultata može odlučiti o budućoj ponudi jela.

### 2.3 Karakteristike korisnika
Glavni korisnici koji će koristiti softversko rješenje su studenti i zaposlenici studentskog restorana. Ovisno o njihovoj ulozi, korisnici će imati različita prava i skup funkcija unutar aplikacije. Studenti će se moći prijaviti pomoću svojih podataka sa X-ice ili JMBAG-a i kreirane lozinke. Biti će im omogućene funkcije naručivanja jela sa dnevnog menija, praćenje statusa narudžbe te ostavljanje povratne informacije. Evidencije narudžbi i recenzije studenata biti će vidljive samo zaposlenicima koji će se prijavljivati u sustav preko vlastite lozinke. Zaposlenici će također moći kreirati dnevne menije te izvještaje o narudžbama za određeni dan, tjedan ili mjesec.

Studenti su dovoljno tehnički pismeni kako bi mogli koristiti aplikaciju, a zaposlenicima je potrebno nešto obuke prije korištenja aplikacije kako bi se upoznali sa sustavom za evidentiranje i kreiranje izvještaja.

### 2.4 Ograničenja
Softversko rješenje uključuje unošenje osobnih podataka studenata prilikom prijave u sustav što uključuje i unaprijed zadanu lozinku koja bi trebala biti vidljiva samo pojedinom studentu. S druge strane zaposlenici će prilikom prijave u sustav imati uvid u popis evidentiranih narudžbi gdje će im biti vidljiv samo broj X-ice kojem je pridružena narudžba, a ostali podaci o studentu kao što je ime i njihova lozinka neće biti vidljivi.
Uzimajući u obzir problemsku domenu i karakteristike rješenja, ne postoje neka dodatna ograničenja vezana uz uporabu aplikacije. Iako će sustav biti u interakciji sa određenim vanjskim sustavima, oni ne utječu direktno na njegov razvoj jer služe samo za provjeru ispravnosti podataka. Što se tiče same izrade aplikacije, nisu postavljena neka određena ograničenja, ali se očekuje da izrada bude u skladu sa dobrim praksama struke.

### 2.5 Pretpostavke i ovisnosti
Nije predviđeno da će se način rada u studentskom restoranu drastično mijenjati u usporedbi sa trenutnim stanjem pa tako ne bi trebalo doći do nekih drastičnih promjena u zahtjevima za aplikaciju. Uz to, gledajući potencijalne promjene tehnologije u skoroj budućnosti, takve promjene ne bi trebale imati neki izravan utjecaj na softver.

### 2.6 Ostalo
Ne postoje neki dodatni aspekti koji bi se trebali elaborirati.

## 3. Funkcionalni zahtjevi

Identifikator|FZ-1
-|-
Zahtjev|Sustav će omogućiti pristup samo autentificiranim korisnicima
Obrazloženje|Zbog osjetljivih podataka unutar sustava, sustavu mogu pristupiti samo oni korisnici koji su zadovoljili uvjete prijave. Zasebno se prijavljuju studenti i zaposlenici jer se njihova razina prava i funkcije unutar aplikacije razlikuju.
Način provjere|Korisnika se na početku prijave traži odabir uloge (student ili zaposlenik). Ako se radi o studentu, trebaju biti unošeni ispravni podaci sa X-ice što uključuje i JMBAG studenta te lozinka koju student postavlja prilikom prve prijave u sustav. Studenti će unutar aplikacije imati ograničena prava i funkcije. S druge strane, zaposlenici se prijavljuju pomoću svog e-maila-a i unaprijed zadane lozinke koju dobivaju od voditelja restorana. U oba slučaja, kod uspješne autentifikacije, korisnik dobiva pristup sustavu i funkcijama ovisno o njegovoj ulozi, a u slučaju neuspjele autentifikacije, ne može pristupiti sustavu.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-2
-|-
Zahtjev|Sustav će omogućiti studentima naručivanje jela _a la carte_ preko aplikacije
Obrazloženje|U svrhu stvaranja manje gužve u restoranu, prijavljeni studenti u sustavu mogu podnijeti narudžbu. Studenti će moći odabrati između 3 menija definiranih u dnevnom katalogu.
Način provjere|Odabirom jednog od menija, narudžba postaje validna i student će biti obavješten o uspješnom naručivanju te će moći nastaviti dalje na praćenje statusa narudžbe. Student neće moći potvrditi narudžbu do kad nije odabran jedan od ponuđenih menija. Također ne smije podnijeti drugu narudžbu do kad prethodna nije izvršena u cijelosti.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-3
-|-
Zahtjev|Sustav će omogućiti studentima praćenje statusa narudžbe
Obrazloženje|Kako bi student znao kada treba preuzeti narudžbu, biti će omogućeno praćenje statusa narudžbe, od potvrde, pa do same isporuke.
Način provjere|Student će
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-4
-|-
Zahtjev|Sustav će omogućiti zaposlenicima da promjene status narudžbe
Obrazloženje|Zbog toga što promjena statusa narudžbe neće biti automatska, potrebno je omogućiti zaposlenicima da imaju uvid nad pristiglim narudžbama te im mijenjaju statuse po potrebi. Narudžba će netom nakon što ju student potvrdi biti automatski stavljena u status _"Narudžba zadana"_. Kada zahtjev za narudžbu stigne do zaposlenika, on će je moći potvrditi tako što će status narudžbe promijeniti u _"U obradi"_. Kada je narudžba spremna, zaposlenik sa svoje strane aplikacije potvrđuje završenost narudžbe i status se mijenja u _"Jelo pripremljeno"_. Nakon što student preuzme i plati narudžbu, status postaje _"Posluženo"_ i narudžba se može evidentirati.
Način provjere| U slučaju da zaposlenik odabere krivi status, postoji mogućnost promjene statusa na ispravnu verziju pri čemu će o promjeni biti obaviješten i sam student.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-5
-|-
Zahtjev|Sustav će omogućiti praćenje vremena potrebnog za pripremu narudžbe
Obrazloženje|
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-6
-|-
Zahtjev|Sustav će omogućiti evidentiranje narudžbe netom nakon što je izvršena
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-7
-|-
Zahtjev|Sustav će omogućiti recenziranje narudžbe od strane studenata
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-8
-|-
Zahtjev|Sustav će omogućiti dodjeljivanje bodova studentima za ostavljanje povratne informacije
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-9
-|-
Zahtjev|Sustav će omogućiti pretvaranje dodijeljenih bodova u kupone za popust
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-10
-|-
Zahtjev|Sustav će omogućiti korištenje kupona za smanjenje cijene narudžbe
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-11
-|-
Zahtjev|Sustav će omogućiti zaposlenicima definiranje dnevnih menija
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-12
-|-
Zahtjev|Sustav će omogućiti zaposlenicima izvještavanje o popularnosti jela
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-13
-|-
Zahtjev|Sustav će omogućiti zaposlenicima izvještavanje o vremenima pripremi narudžbi
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo






