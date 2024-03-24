# Specifikacije softverskih zahtjeva za _Sustav za praćenje narudžbi u studentskom restoranu_
* **Kolegij**: Programsko inženjerstvo
* **Akademska godina**: 2023./2024.
* **Autor**: Tomislav Ćosić
* **Datum**: 21.3.2024

## 1. UVOD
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
U **poglavlju 2** definira se perspektiva proizvoda i uzimaju se u obzir osnovne funkcionalnosti koje će softver posjedovati. Promatraju se aspekti korisnika koji su povezani sa radom sustava, a uz to se iznose i potencijalna ograničenja. Postavljaju se pretpostavke o mogućim utjecajima na razvoj i daljnji rad softvera.

U **poglavlju 3** detaljnije se opisuje svaki funkcionalni zahtjev kojeg softver mora zadovoljiti. To uključuje davanje šire definicije zahtjeva, načina na koji će se moći provjeriti ispravnost zahtjeva te postavljanje prioriteta zahtjeva. Svaki opis zahtjeva, za kojeg je to moguće, je popraćen pripadnom slikom zaslona.

U **poglavlju 4** detaljnije se razmatraju nefunkcionalni zahtjevi sustava te se grupiraju prema određenim područjima korištenja kao što su dizajn, sigurnost, okruženje i dr.

U **poglavlju 5** prikazuje se prototip sustava i način na koji su sve skice zaslona povezane u jednom konačno grafičko sučelje.

## 2. OPĆENITI OPIS
### 2.1 Perspektiva proizvoda
MyMenu je zamišljen kao aplikacija koja obuhvaća već postojeće usluge studentskog restorana kao što su naručivanje jela i evidentiranje narudžbi, a uz to će nuditi i dodatne funkcionalnosti koje da sada nisu bile u uporabi. Softversko rješenje će se realizirati kao desktop aplikacija kako bi ju zaposlenici mogli koristiti na službenim računalima studentskog restorana, a studenti na svojim pametnim računalima. Iako bi bilo poželjno da se razvije i mobilna verzija aplikacije kako bi bila dostupna što većem broju studenata, za sada to nije planirano u sklopu ovih zahtjeva. Baza podataka će biti centralizirana jer joj pristupaju samo zaposlenici studentskog restorana preko službenih računala. Aplikacija će biti u interakciji sa sustavom naplaćivanja u studentskom restoranu jer će na temelju uspješno odrađene transakcije moći kreirati evidenciju za narudžbu. Osim toga, u svrhu provjere ispravnosti studentske X-ice, MyMenu mora imati interakciju sa Informacijskim sustavom studentskih prava (ISSP) iz kojeg će vaditi podatke o studentu.

MyMenu ne koristi nikakav dodatan hardver ili komunikacijske tehnologije već će ukoliko je to potrebno, taj posao obavljati operacijski sustav ili "runtime" okruženje.

### 2.2 Funkcije proizvoda
Očekivane funkcije budućeg softverskog rješenja:
* _Prijava studenta u aplikaciju_- Studenti se prijavljuju u aplikaciju pomoću X-ice ili svog JMBAG-a i korisničke lozinke.
* _Naručivanje jela preko aplikacije_- Studenti prijavljeni u aplikaciju mogu naručiti jedan od menija definiranih za taj dan.
* _Praćenje statusa narudžbe_- Nakon što naruči jelo preko aplikacije, student može pratiti status njegovog izvršavanja, od samog zaprimanja zahtjeva pa do završetka narudžbe. Prilikom promjene statusa narudžbe, bilježi se trenutno vrijeme kako bi se na kraju dobilo ukupno vrijeme potrebno za pripremu i izvršenje narudžbe.
* _Recenziranje naručenih jela_- Svaki student ima pravo jednom recenzirati naručeni meni davanjem ocjene od 1 do 5 te dodatnog komentara u svrhu poboljšanja usluge i ponude hrane
* _Korištenje kupona_- Student koji ostavi recenziju za nagradu dobiva kupon koji može koristiti prilikom naručivanja kako bi umanjio cijenu narudžbe
* _Evidencija studentskih narudžbi_- Svaka narudžba studenta mora biti evidentirana bez obzira radi li se o narudžbi preko aplikacije ili uživo na blagajni. Evidencija sadrži broj X-ice studenta, datum i vrijeme, naručeni meni, cijenu narudžbe, popust (ako se koristi kupon).
* _Kreiranje dnevnog menija_- Zaposlenici za svaki dan u tjednu kreiraju 3 različita menija od kojih svaki mora imati određene stavke kako bi bio valjan: juhu, glavno jelo, prilog i desert.
* _Analiza recenzija studenata_- Na kraju dana, tjedna ili mjeseca, uzimaju se u obzir sve recenzije studenata te se prema tome rangiraju sva jela i pronalazi se najpopularnije među njima.
* _Analiza vremena pripreme narudžbi_- Gledajući ukupno vrijeme potrebno za pripremu svake narudžbe, pronalaze se jela koja zahtijevaju previše vremena za pripremu i potencijalno se moraju maknuti iz ponude.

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

## 3. FUNKCIONALNI ZAHTJEVI

Identifikator|FZ-1
-|-
Zahtjev|Sustav će omogućiti pristup samo autentificiranim korisnicima
Obrazloženje|Zbog osjetljivih podataka unutar sustava, sustavu mogu pristupiti samo oni korisnici koji su zadovoljili uvjete prijave. Zasebno se prijavljuju studenti i zaposlenici jer se njihova razina prava i funkcije unutar aplikacije razlikuju.
Način provjere|Ako se radi o studentu, trebaju biti unošeni ispravni podaci što se odnosi na broj studentske X-ice ili unošenje JMBAG studenta i lozinke koju on postavlja prilikom prve prijave u sustav. S druge strane, zaposlenici se prijavljuju pomoću svog e-maila-a i unaprijed zadane lozinke koju dobivaju od voditelja restorana. U oba slučaja, kod uspješne autentifikacije, korisnik dobiva pristup sustavu i funkcijama ovisno o njegovoj ulozi, a u slučaju neuspjele autentifikacije, ne može pristupiti sustavu do kad ne unese točne podatke.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/beddbcf9-cfb3-4d31-98dd-d1ae9ca239c0)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/beddbcf9-cfb3-4d31-98dd-d1ae9ca239c0)

_Slika 1. Prijava u sustav_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/2145c4c4-7189-48d4-a8cf-d553ea9fdd7c)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/2145c4c4-7189-48d4-a8cf-d553ea9fdd7c)

_Slika 2. Početni ekran zaposlenika_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/b45457e8-b92d-479a-bfee-07e4be116ee1)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/b45457e8-b92d-479a-bfee-07e4be116ee1)

_Slika 3. Početni ekran studenta_

Identifikator|FZ-2
-|-
Zahtjev|Sustav će omogućiti zaposlenicima kreiranje menija
Obrazloženje|Zaposlenicima je omogućeno kreiranje dnevnih menija kako bi ih mogli uvrstiti u dnevni katalog i kasnije pregledati statistiku vezanu uz pojedini meni. Meni se kreira na način da se za svaku stavku menija odabere jelo prikladne kategorije. Novokreirani meni će se zabilježiti u sustavu kako bi se mogao nastaviti koristiti veći broj puta.
Način provjere|Prilikom izrade novog menija, zaposlenik ne smije unijeti isto jelo više puta te mora ispuniti sve kategorije jela. U slučaju neispravnog menija, neće ga moći kreirati i biti će mu javljena poruka pogreške. 
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/48a16798-de6c-4a77-a120-de07b7459e45)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/48a16798-de6c-4a77-a120-de07b7459e45)

_Slika 4. Kreiranje menija_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/a0632379-6f4f-41df-b692-c676b9965b87)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/a0632379-6f4f-41df-b692-c676b9965b87)

_Slika 5. Potvrda o uspješnosti kreiranja menija_

Identifikator|FZ-3
-|-
Zahtjev|Sustav će omogućiti zaposlenicima definiranje dnevnog kataloga
Obrazloženje|Zaposlenici će moći kreirati dnevni katalog za određeni dan tako što odaberu potrebne stavke za 3 različita menija. Potrebno je odabrati datum na koji se odnosi katalog i nakon toga zaposlenici će moći pristupiti prozoru za dodavanje menija. Za svaku kategoriju biti će im ponuđene moguće stavke koje mogu unijeti u meni. 
Način provjere|Pri kreiranju menija, potrebno je zadovoljiti sve 4 stavke menija, bez ponavljanja. Ako meni nije ispravno postavljen, neće se moći kreirati. Katalog se može uređivati do datuma kada katalog bude primijenjen, a nakon toga se više neće moći uređivati.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/1e19bc23-2edc-4102-ad09-d26110705fe9)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/1e19bc23-2edc-4102-ad09-d26110705fe9)

_Slika 6. Prikaz menija koji se nalaze u dnevnom katalogu_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/0953d4dc-70a0-4f78-9b42-7a0bd913d18e)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/0953d4dc-70a0-4f78-9b42-7a0bd913d18e)

_Slika 7. Dodavanje menija u katalog_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/6ce2e737-6d1f-4aa4-b985-8c976af20830)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/6ce2e737-6d1f-4aa4-b985-8c976af20830)

_Slika 8. Ažurirani prikaz menija u dnevnom katalogu_

Identifikator|FZ-4
-|-
Zahtjev|Sustav će omogućiti studentima naručivanje jela _a la carte_ preko aplikacije
Obrazloženje|U svrhu stvaranja manje gužve u restoranu, prijavljeni studenti u sustavu mogu podnijeti narudžbu. Studenti će moći odabrati između 3 menija definiranih u dnevnom katalogu.
Način provjere|Odabirom jednog od menija, narudžba postaje validna i student će biti obavješten o uspješnom naručivanju te će moći nastaviti dalje na praćenje statusa narudžbe. Student neće moći potvrditi narudžbu do kad nije odabran jedan od ponuđenih menija. Također ne smije podnijeti drugu narudžbu do kad prethodna nije izvršena u cijelosti.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/16cab410-2568-427b-95cc-ffb640a832de)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/16cab410-2568-427b-95cc-ffb640a832de)

_Slika 9. Izbor menija za naručivanje_

Identifikator|FZ-5
-|-
Zahtjev|Sustav će omogućiti studentima praćenje statusa narudžbe
Obrazloženje|Kako bi studenti znali kada treba preuzeti narudžbu, biti će omogućeno praćenje statusa narudžbe, od potvrde, pa do same isporuke. Narudžba prolazi kroz četiri statusa koji se odnose na razinu njene završenosti. Studenti će moći uživo pratiti status narudžbe te će biti obaviješteni porukom u sustavu kada se promjeni status njihove narudžbe. Nakon što studenti preuzmu narudžbu, status narudžbe se više neće mijenjati i zatvorit će se prozor za praćenje narudžbe.
Način provjere|Ako trenutni status narudžbe odgovora onom zabilježenom u pregledu trenutnih narudžbi, tada funkcija radi ispravno.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/873a4f82-28eb-4d7b-8ce7-539c0acf64ba)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/873a4f82-28eb-4d7b-8ce7-539c0acf64ba)

_Slika 10. Prikaz statusa narudžbe_

Identifikator|FZ-6
-|-
Zahtjev|Sustav će omogućiti zaposlenicima da promjene status narudžbe
Obrazloženje|Zbog toga što promjena statusa narudžbe neće biti automatska, potrebno je omogućiti zaposlenicima da imaju uvid nad pristiglim narudžbama te im mijenjaju statuse po potrebi. Narudžba će netom nakon što ju student potvrdi biti automatski stavljena u status _"Narudžba zadana"_. Kada zahtjev za narudžbu stigne do zaposlenika, on će je moći potvrditi tako što će status narudžbe promijeniti u _"U obradi"_. Kada je narudžba spremna, zaposlenik sa svoje strane aplikacije potvrđuje završenost narudžbe i status se mijenja u _"Jelo pripremljeno"_. Nakon što student preuzme i plati narudžbu, status postaje _"Posluženo"_ i narudžba se može evidentirati.
Način provjere|Jednom kada zaposlenik promjeni status narudžbe više ga neće moći vratiti na prethodni status pa je zbog toga potrebno pripaziti pri mijenjanju statusa narudžbe.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/25b84dee-e9eb-46b8-8cdb-ed02c2df4ce4)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/25b84dee-e9eb-46b8-8cdb-ed02c2df4ce4)

_Slika 11. Prikaz svih narudžbi i njihovih statusa_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/367cd674-9969-4598-9e81-db2e907819fe)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/367cd674-9969-4598-9e81-db2e907819fe)

_Slika 12. Ažurirani prikaz narudžbi nakon promjene statusa_

Identifikator|FZ-7
-|-
Zahtjev|Sustav će omogućiti praćenje vremena potrebnog za pripremu narudžbe
Obrazloženje|U svrhu sakupljanja podataka o duljini pripreme pojedinih narudžbi, sustav će omogućiti praćenje trenutnog vremena koje će biti zabilježeno svaki puta kada se promjeni status narudžbe. Uzimajući u obzir vrijeme kada je narudžba promijenila status u _"U obradi"_ te vrijeme kada je dospjela u status _"Posluženo_, automatski će se izračunati razlika tih dvaju vremena kako bi se dobilo ukupno vrijeme pripreme narudžbe. Izračunato ukupno vrijeme će se zabilježiti u sustavu u svrhu kasnijeg izvještavanja podataka.
Način provjere|Izračunato vrijeme mora biti izneseno precizno u minutama i sekundama.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-8
-|-
Zahtjev|Sustav će omogućiti evidentiranje narudžbe netom nakon što je izvršena
Obrazloženje|Bilo da se radi o narudžbi preko aplikacije MyMenu ili klasične narudžbe na blagajni studentskog restorana, potrebno je voditi evidenciju o svim izvršenim narudžbama. Evidencija sadrži broj studentske X-ice, datum i vrijeme narudžbe, naručeni meni, popust (ako je korišten kupon) te konačnu cijenu koju je student platio. Narudžba će se automatski evidentirati u sustavu i biti će vidljiva u "Evidencije narudžbi"
Način provjere|Ako se radi o narudžbi preko aplikacije, evidentirati se može samo narudžba koja je dospjela u status _"Posluženo"_ što podrazumijeva i da je uspješno izvršena transakcija. Klasične narudžbe na blagajni se mogu evidentirati nakon što je uspješno izvršeno plaćanje studenta. Ako je narudžba zbog bilo kakvog razloga neuspjela, ona se neće evidentirati u sustavu.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/6db19db7-1d7c-481b-aa53-616051a7242b)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/6db19db7-1d7c-481b-aa53-616051a7242b)

_Slika 13. Odrađene narudžbe evidentirane u sustavu_

Identifikator|FZ-9
-|-
Zahtjev|Sustav će omogućiti recenziranje narudžbe od strane studenata
Obrazloženje|U svrhu prikupljanja podataka o poželjnosti određenih menija sa dnevnog kataloga, sustav će omogućiti prijavljenim studentima da ostave recenziju za meni koji su naručili. Recenziju ostavljaju na za to predviđenom mjestu unutar aplikacije gdje će se nalaziti popis narudžbi za koje mogu dati recenziju. Recenzija se sastoji od 2 obavezna dijela koja uključuju davanje ocjene od 1 do 5 za okus i količinu hrane, a osim toga postoji i opcionalan dio gdje studenti mogu ostaviti komentar vezan uz samo jelo ili uslugu. Ispunjena recenzija će se pohraniti u sustavu zajedno sa ostalim recenzijama koje će biti vidljive samo zaposlenicima.
Način provjere|Student ne može predati recenziju do kad nije ispunio oba obavezna dijela tj. dao ocjenu za okus i količinu. Ako je narudžba starija od 24 sata, ona se neće prikazivati studentu kao moguća za recenziranje. Također je potrebno da narudžba za recenziranje bude dostupna samo studentu koju je za nju vezan brojem na X-ici, u protivnom se neće moći pristupiti recenziji narudžbe. Nakon što student preda recenziju, ocijenjena narudžba se miče sa popisa kako ju student ne bi mogao recenzirati više puta.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/9f2b692d-8b79-4ee0-be05-d7fdbdabaa51)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/9f2b692d-8b79-4ee0-be05-d7fdbdabaa51)

_Slika 14. Popis narudžbi koje se mogu recenzirati_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/c67cdfef-ce1f-459e-b747-7fb6873bf08f)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/c67cdfef-ce1f-459e-b747-7fb6873bf08f)

_Slika 15. Potvrda o uspješnoj predaji recenzije_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/5d77d5d1-2d18-4fb9-9ee8-1fa4cd5961c6)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/5d77d5d1-2d18-4fb9-9ee8-1fa4cd5961c6)

_Slika 16. Ažurirani popis narudžbi nakon predane recenzije_

Identifikator|FZ-10
-|-
Zahtjev|Sustav će omogućiti dodjeljivanje bodova studentima nakon davanja recenzije
Obrazloženje|Kao poticaj studentima za ostavljanje recenzija, svaki student koji preda recenziju biti će nagrađen dodatnim bodovima. Svaka recenzija studentu donosi 100 bodova. Studenti će status svojih bodova moći pratiti u dijelu aplikacije "Dodatni bodovi" gdje mogu vidjeti trenutni broj bodova koji su osvojili.
Način provjere|Studenti će dobiti bodove samo ako predaju do kraja ispunjenu recenziju. U slučaju korektno predane recenzije, trenutan broj bodova za pojedinog studenta će se povećati.
Prioritet [1-5]|2
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/34088c45-be6e-4946-a2ba-19a2c296bd72)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/34088c45-be6e-4946-a2ba-19a2c296bd72)

_Slika 17. Prikaz trenutnih bodova studenta_

Identifikator|FZ-11
-|-
Zahtjev|Sustav će omogućiti pretvaranje dodijeljenih bodova u kupone za popust
Obrazloženje|Studenti u bilo kojem trenutku mogu pratiti stanje njihovih dodatnih bodova, a u istom prozoru mogu odabrati opciju pretvorbe bodova kupon za popust. Pretvorba funkcionira na način da se odabere broj bodova koji se želi iskoristiti i kreirati će se privremeni kupon. Vrijednost kupona će biti jednaka broju bodova podijeljenih sa 100 pa će tako npr. 300 bodova rezultirati kuponom vrijednim 3 eura. Nakon što student iskoristi bodove za kreiranje kupona, broj njegovih bodova će se smanjiti te će mu biti dodijeljen kupon u obliku šifre kojeg će moći koristiti za plaćanje buduće narudžbe. Student može kreirati više kupona toliko dugo dok ima dovoljno bodova za kreiranje. Svi kreirani kuponi nalaziti će se odmah kraj trenutne količine bodova koje student posjeduje.
Način provjere|Ako student pokuša unijeti veći broj bodova nego što posjeduje, sustav će javiti da nije moguće kreirati kupon. S druge strane ako student iskoristi prikladan broj bodova i uspješno kreira kupon, o tome će biti obaviješten porukom i kupon će biti vidljiv na ekranu.
Prioritet [1-5]|2
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/9c2f1a47-ee1a-49aa-a087-516f1da7af1e)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/9c2f1a47-ee1a-49aa-a087-516f1da7af1e)

_Slika 18. Unošenje broja bodova za kreiranje kupona_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/fecb8322-d659-45a9-bb76-dc49b1d2d889)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/fecb8322-d659-45a9-bb76-dc49b1d2d889)

_Slika 19. Potvrda o uspješnom kreiranju kupona_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/fc656a85-45f4-486d-8e11-ecad7831bfcd)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/fc656a85-45f4-486d-8e11-ecad7831bfcd)

_Slika 20. Prikaz trenutnih kupona koje student posjeduje_

Identifikator|FZ-12
-|-
Zahtjev|Sustav će omogućiti korištenje kupona za smanjenje cijene narudžbe
Obrazloženje|Prilikom naručivanja, studentima će biti omogućeno da iskoriste kupone koje su kreirali uz pomoć dodatnih bodova. Za narudžbe rađene preko aplikacije, studentima će prilikom naručivanja biti otvorena dodatna opcija za iskorištavanje kupona za plaćanje. Kupon se iskorištava tako da se odabere među ponuđenim kuponima koje student posjeduje. Kupon će se izbrisati iz sustava nakon što se narudžba izvrši do kraja i evidentira. Na sličan način funkcionira i naručivanje preko blagajne u studentskom restoranu, samo što će student morati unaprijed obavijestiti zaposlenika da želi koristiti kupon pri plaćanju te mu pokazati šifru kupona.
Način provjere|Student smije iskoristiti samo 1 kupon po narudžbi. Pravilno korištenje kupona će rezultirati smanjenjem cijene za određen postotak te će se kupon nakon evidencije deaktivirati i više neće biti vidljiv u sustavu
Prioritet [1-5]|2
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/6421405b-4e54-4c32-a1d1-7e596cd94e0e)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/6421405b-4e54-4c32-a1d1-7e596cd94e0e)

_Slika 21. Prikaz kupona koji se mogu iskoristiti za plaćanje_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/04e28a45-d31f-4dac-b0f6-45c492e3ad82)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/04e28a45-d31f-4dac-b0f6-45c492e3ad82)

_Slika 22. Potvrda o uspješnom korištenju kupona pri plaćanju_

Identifikator|FZ-13
-|-
Zahtjev|Sustav će omogućiti prikaz popularnosti jela za određen dan, tjedan ili mjesec
Obrazloženje|U svrhu kreiranja izvještaja o popularnosti jela, zaposlenicima će biti omogućen pregled svih menija za određeni vremenski period te pripadni broj recenzija vezanih uz taj meni. Zaposlenik će moći odabrati koji vremenski raspon želi pregledati pa tako ima 3 opcije na odabir: dnevni pregled, tjedni pregled i mjesečni pregled jela. Kod sve 3 opcije jela će biti popisana na način da se na vrhu nalazi jelo sa najvećom ukupnom ocjenom gledajući sve pristigle recenzije unutar tog vremenskog perioda. Popis će se automatski ažurirati sa svakom novom recenzijom do kad ne završi određeni vremenski period.
Način provjere|Na popisu se moraju nalaziti samo ona jela koja su bila dodana u dnevni katalog unutar odabranog vremenskog perioda.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/1547b020-43ce-4a16-a7e4-dcbc315d8b1f)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/1547b020-43ce-4a16-a7e4-dcbc315d8b1f)

_Slika 23. Opcije za prikaz statističkih podataka_

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/d9f9b4fd-9ef8-4333-a64b-161f45adce17)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/d9f9b4fd-9ef8-4333-a64b-161f45adce17)

_Slika 24. Prikaz jela rangiranih prema popularnosti na tjednoj bazi_

Identifikator|FZ-14
-|-
Zahtjev|Sustav će omogućiti prikaz vremena pripreme jela 
Obrazloženje|Uz već spomenuti prikaz popularnosti jela, sustav će omogućiti zaposlenicima uvid u vremena pripreme za pojedini meni. Na tom popisu će se nalaziti samo narudžbe rađene preko aplikacije jer se za narudžbe uživo ne prati vrijeme pripreme. Na popisu će se nalaziti sva jela trenutno evidentirana u sustavu i rangirana prema vremenima pripreme. Uz svako jelo biti će navedeno prosječno vrijeme pripreme te rang u odnosu na ostala jela. Popis će se ažurirati sa svakom novom evidentiranom narudžbom i neće imati neki ograničeni vremenski period.
Način provjere|Na popisu se smiju nalaziti samo ona jela koja su već prethodno kreirana u sustavu. 
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/f5ece835-3a0e-4f94-9d8f-c5149b11064e)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/f5ece835-3a0e-4f94-9d8f-c5149b11064e)

_Slika 25. Prikaz jela rangiranih prema vremenima pripreme_

Identifikator|FZ-15
-|-
Zahtjev|Sustav će omogućiti preuzimanje izvještaja o jelima za određen dan, tjedan ili mjesec
Obrazloženje|Kako bi se o statistici vezanoj uz jela u katalogu studentskog restorana obavijestio voditelj menze, zaposlenicima će biti omogućeno kreiranje izvještaja za određeni vremenski period. Na sličan način kao i kod pregleda popularnosti jela, biti će na odabir ponuđene 3 opcije: dnevni izvještaj, tjedni izvještaj i mjesečni izvještaj. Svaki od izvještaja prikazuje: najpopularnije jelo za određeni vremenski period, popis jela čija je ukupna prosječna ocjena ispod 3.5 (ako takva postoje) te jela koja su zahtijevala nešto dulje vrijeme pripreme od ostalih. Jednostavnim klikom na "Preuzmi", zaposlenik može preuzeti jedan od 3 ponuđena izvještaja koji se automatski generiraju s obzirom na prikladne popise popularnosti i vremena pripreme.
Način provjere|Zbog toga što se statistički podaci o jelima automatski ažuriraju, zaposleniku će biti omogućeno preuzimanje izvještaja u bilo kojem trenutku te neograničen broj puta. 
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/4fe753e1-18d2-4dcc-b396-10f8dd6b04cf)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/4fe753e1-18d2-4dcc-b396-10f8dd6b04cf)

_Slika 26. Prikaz izvještaja za preuzimanje_

### 3.1 Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi sa najvećim prioritetom. Oni glase:
* **FZ-1** - Sustav će omogućiti pristup samo autentificiranim korisnicima
* **FZ-2** - Sustav će omogućiti zaposlenicima kreiranje menija
* **FZ-3** - Sustav će omogućiti zaposlenicima definiranje dnevnog kataloga
* **FZ-4** - Sustav će omogućiti studentima naručivanje jela _a la carte_ preko aplikacije
* **FZ-5** - Sustav će omogućiti studentima praćenje statusa narudžbe
* **FZ-6** - Sustav će omogućiti zaposlenicima da promjene status narudžbe
* **FZ-7** - Sustav će omogućiti praćenje vremena potrebnog za pripremu narudžbe
* **FZ-8** - Sustav će omogućiti evidentiranje narudžbe netom nakon što je izvršena
* **FZ-9** - Sustav će omogućiti recenziranje narudžbe od strane studenata
* **FZ-13** - Sustav će omogućiti prikaz popularnosti jela za određen dan, tjedan ili mjesec
* **FZ-14** - Sustav će omogućiti prikaz vremena pripreme jela 
* **FZ-15** - Sustav će omogućiti preuzimanje izvještaja o jelima za određen dan, tjedan ili mjesec

U narednim verzijama realizirati će se zahtjevi manjeg prioriteta:
* **FZ-10** - Sustav će omogućiti dodjeljivanje bodova studentima nakon davanja recenzije
* **FZ-11** - Sustav će omogućiti pretvaranje dodijeljenih bodova u kupone za popust
* **FZ-12** - Sustav će omogućiti korištenje kupona za smanjenje cijene narudžbe

## 4. NEFUNKCIONALNI ZAHTJEVI
### 4.1 Izgled softvera
* **NFZ-1** - Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja
* **NFZ-2** - Sustav će koristiti jednostavan dizajn koji je u skladu s domenom kojoj pripada 

### 4.2 Upotrebljivost softvera
Nema identificiranih zahtjeva vezanih uz upotrebljivost softvera

### 4.3 Performanse softvera
* **NFZ-3** - Sustav će moći istovremeno koristiti minimalno 15 korisnika

### 4.4 Izvođenje softvera i okruženje
* **NFZ-4** - Sustav je namijenjen za rad na računalima sa instaliranim Windows 11 operacijskim sustavom

### 4.5 Sigurnost i privatnost
* **NFZ-5** - Sustav će upotrebljavati podatke o studentima u skladu sa odredbama GDPR-a

### 4.6 Ostalo
Nema identificiranih ostalih nefunkcionalnih zahtjeva.

## 5.SKICE ZASLONA
Skice zaslona su prethodno prikazane u 3.poglavlju ispod svakog pojedinog zahtjeva na kojeg se odnose. 

Link za prototip kreiran u alati Figma: [https://www.figma.com/proto/hj1eZOaZm1Et4d7JtQLKZ3/Untitled?type=design&node-id=1-2&t=Rqn8kYvVS5YXPQng-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=1%3A2](https://www.figma.com/proto/hj1eZOaZm1Et4d7JtQLKZ3/Untitled?type=design&node-id=1-2&t=Rqn8kYvVS5YXPQng-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=1%3A2)

[![image](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/c9bc3fdf-5533-4614-919d-b9ac7a3d9d27)](https://github.com/foivz/pi2024-zadace-tcosic22/assets/162181758/c9bc3fdf-5533-4614-919d-b9ac7a3d9d27)

_Slika 27. Povezanost skica zaslona u Figmi_








