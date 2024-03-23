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

## 3. Funkcionalni zahtjevi

Identifikator|FZ-1
-|-
Zahtjev|Sustav će omogućiti pristup samo autentificiranim korisnicima
Obrazloženje|Zbog osjetljivih podataka unutar sustava, sustavu mogu pristupiti samo oni korisnici koji su zadovoljili uvjete prijave. Zasebno se prijavljuju studenti i zaposlenici jer se njihova razina prava i funkcije unutar aplikacije razlikuju.
Način provjere|Korisnika se na početku prijave traži odabir uloge (student ili zaposlenik). Ako se radi o studentu, trebaju biti unošeni ispravni podaci što se odnosi na broj studentske X-ice ili unošenje JMBAG studenta i lozinke koju on postavlja prilikom prve prijave u sustav. Studenti će unutar aplikacije imati ograničena prava i funkcije. S druge strane, zaposlenici se prijavljuju pomoću svog e-maila-a i unaprijed zadane lozinke koju dobivaju od voditelja restorana. U oba slučaja, kod uspješne autentifikacije, korisnik dobiva pristup sustavu i funkcijama ovisno o njegovoj ulozi, a u slučaju neuspjele autentifikacije, ne može pristupiti sustavu.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-2
-|-
Zahtjev|Sustav će omogućiti zaposlenicima unošenje novih stavki za katalog jela
Obrazloženje|Kako bi zaposlenici mogli kreirati katalog jela za određen dan, potrebno im je omogućiti da unesu određena jela u sustav kako bi se kreirala baza jela koja mogu ući u dnevni katalog. Zaposlenik će moći na jednostavan način definirati naziv jela te ga svrstati u jednu od predviđenih kategorija koje uključuju: juhe, glavna jela, priloge i deserte. Kada se stavka kreira, ona će biti smještana zajedno sa ostalim stavkama s kojima dijeli kategoriju  kako bi se kasnije lakše mogla pronaći.
Način provjere|Ako zaposlenik unese pogrešan naziv ili kategoriju jela, u bilo kojem trenutku može promijeniti podatke vezane uz to jelo. Svako novo jelo se može unositi samo jednom u sustav. Ako je jelo vidljivo unutar svoje kategorije, to znači da je uspješno proveden unos nove stavke menija.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-3
-|-
Zahtjev|Sustav će omogućiti zaposlenicima definiranje dnevnih menija
Obrazloženje|Zaposlenicima je omogućeno kreiranje dnevnih menija iz jela koja su prethodno dodali u sustav. Meni se kreira na način da se za svaku stavku menija odabere jelo prikladne kategorije tako što se unosi redni broj jela koji služi kao identifikator. Novokreirani meni će se zabilježiti u sustavu kako bi se mogao nastaviti koristiti veći broj puta. Odabirom 3 menija iz sustava, kreira se dnevni katalog za određen dan.
Način provjere|Prilikom izrade novog menija, zaposlenik ne smije unijeti isto jelo više puta, niti unijeti jelo pod krivo kategoriju. Zaposlenik također može unijeti samo ona jela koja su već prethodno zabilježena u sustavu. U slučaju neispravnog menija, neće ga moći kreirati i biti će mu javljena poruka pogreške. Na sličan način pri kreiranju dnevnog kataloga, nije dozvoljeno ponavljanje menija niti kreiranje kataloga koji se sastoji od manje od 3 menija. Nakon što je uspješno kreiran dnevni katalog za određeni dan, on se neće moći mijenjati u narednih 24 sata.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-4
-|-
Zahtjev|Sustav će omogućiti studentima naručivanje jela _a la carte_ preko aplikacije
Obrazloženje|U svrhu stvaranja manje gužve u restoranu, prijavljeni studenti u sustavu mogu podnijeti narudžbu. Studenti će moći odabrati između 3 menija definiranih u dnevnom katalogu.
Način provjere|Odabirom jednog od menija, narudžba postaje validna i student će biti obavješten o uspješnom naručivanju te će moći nastaviti dalje na praćenje statusa narudžbe. Student neće moći potvrditi narudžbu do kad nije odabran jedan od ponuđenih menija. Također ne smije podnijeti drugu narudžbu do kad prethodna nije izvršena u cijelosti.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-5
-|-
Zahtjev|Sustav će omogućiti studentima praćenje statusa narudžbe
Obrazloženje|Kako bi studenti znali kada treba preuzeti narudžbu, biti će omogućeno praćenje statusa narudžbe, od potvrde, pa do same isporuke. Narudžba prolazi kroz četiri statusa koji se odnose na razinu njene završenosti. Studenti će moći uživo pratiti status narudžbe te će biti obaviješteni porukom u sustavu kada se promjeni status njihove narudžbe. Nakon što studenti preuzmu narudžbu, status narudžbe se više neće mijenjati i zatvorit će se prozor za praćenje narudžbe.
Način provjere|Ukoliko je trenutni status narudžbe pogrešan, studenti će biti obavješteni o promjeni statusa od strane zaposlenika preko poruke u sustavu, slično kako bi i inače bili obavješteni o normalnoj promjeni statusa. Studenti će također biti obavješteni ako dođe do nekih neočekivanih smetnji tijekom pripreme narudžbe i potencijalnog kašnjenja njene isporuke.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-6
-|-
Zahtjev|Sustav će omogućiti zaposlenicima da promjene status narudžbe
Obrazloženje|Zbog toga što promjena statusa narudžbe neće biti automatska, potrebno je omogućiti zaposlenicima da imaju uvid nad pristiglim narudžbama te im mijenjaju statuse po potrebi. Narudžba će netom nakon što ju student potvrdi biti automatski stavljena u status _"Narudžba zadana"_. Kada zahtjev za narudžbu stigne do zaposlenika, on će je moći potvrditi tako što će status narudžbe promijeniti u _"U obradi"_. Kada je narudžba spremna, zaposlenik sa svoje strane aplikacije potvrđuje završenost narudžbe i status se mijenja u _"Jelo pripremljeno"_. Nakon što student preuzme i plati narudžbu, status postaje _"Posluženo"_ i narudžba se može evidentirati.
Način provjere| U slučaju da zaposlenik odabere krivi status, postoji mogućnost promjene statusa na ispravnu verziju pri čemu će o promjeni biti obaviješten i sam student.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-7
-|-
Zahtjev|Sustav će omogućiti praćenje vremena potrebnog za pripremu narudžbe
Obrazloženje|U svrhu sakupljanja podataka o duljini pripreme pojedinih narudžbi, sustav će omogućiti praćenje trenutnog vremena koje će biti zabilježeno svaki puta kada se promjeni status narudžbe. Uzimajući u obzir vrijeme kada je narudžba promijenila status u _"U obradi"_ te vrijeme kada je dospjela u status _"Posluženo_, automatski će se izračunati razlika tih dvaju vremena kako bi se dobilo ukupno vrijeme pripreme narudžbe. Izračunato ukupno vrijeme će se zabilježiti u sustavu u svrhu kasnijeg izvještavanja podataka.
Način provjere|Izračunato vrijeme mora biti izneseno precizno u minutama i sekundama.
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-8
-|-
Zahtjev|Sustav će omogućiti evidentiranje narudžbe netom nakon što je izvršena
Obrazloženje|Bilo da se radi o narudžbi preko aplikacije MyMenu ili klasične narudžbe na blagajni studentskog restorana, potrebno je voditi evidenciju o svim izvršenim narudžbama. Evidencija sadrži broj studentske X-ice, datum i vrijeme narudžbe, naručeni meni, popust (ako je korišten kupon) te konačnu cijenu koju je student platio. Provodi ju zaposlenik na način da unese prikladne podatke u sustav u za to predviđen prostor.
Način provjere|Ako se radi o narudžbi preko aplikacije, evidentirati se može samo narudžba koja je dospjela u status _"Posluženo"_ što podrazumijeva i da je uspješno izvršena transakcija. Klasične narudžbe na blagajni se mogu evidentirati nakon što je uspješno izvršeno plaćanje studenta. Ako je narudžba zbog bilo kakvog razloga neuspjela, ona se neće evidentirati u sustavu.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-9
-|-
Zahtjev|Sustav će omogućiti recenziranje narudžbe od strane studenata
Obrazloženje|U svrhu prikupljanja podataka o poželjnosti određenih menija sa dnevnog kataloga, sustav će omogućiti prijavljenim studentima da ostave recenziju za meni koji su naručili. Recenziju ostavljaju na za to predviđenom mjestu unutar aplikacije gdje će se nalaziti popis narudžbi za koje mogu dati recenziju. Recenzija se sastoji od 2 obavezna dijela koja uključuju davanje ocjene od 1 do 5 za okus i količinu hrane, a osim toga postoji i opcionalan dio gdje studenti mogu ostaviti komentar vezan uz samo jelo ili uslugu. Ispunjena recenzija će se pohraniti u sustavu zajedno sa ostalim recenzijama koje će biti vidljive samo zaposlenicima.
Način provjere|Student ne može predati recenziju do kad nije ispunio oba obavezna dijela tj. dao ocjenu za okus i količinu. Ako je narudžba starija od 24 sata, ona se neće prikazivati studentu kao moguća za recenziranje. Također je potrebno da narudžba za recenziranje bude dostupna samo studentu koju je za nju vezan brojem na X-ici, u protivnom se neće moći pristupiti recenziji narudžbe. Nakon što student preda recenziju, ocijenjena narudžba se miče sa popisa kako ju student ne bi mogao recenzirati više puta.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-10
-|-
Zahtjev|Sustav će omogućiti dodjeljivanje bodova studentima nakon davanja recenzije
Obrazloženje|Kao poticaj studentima za ostavljanje recenzija, svaki student koji preda recenziju biti će nagrađen dodatnim bodovima. Dodatni bodovi se računaju na način da se ukupna cijena narudžbe za koju je dana recenzija zaokruži na više i pomnoži sa 100 kako bi se dobio 3-znamenkasti ili 4-znamenkasti broj. Studenti će status svojih bodova moći pratiti u dijelu aplikacije "Dodatni bodovi" gdje mogu vidjeti trenutni broj bodova koji su osvojili.
Način provjere|Studenti će dobiti bodove samo ako predaju do kraja ispunjenu recenziju. Ako se broj bodova nije povećao nakon uspješno predane recenzije, studenti mogu zatražiti od zaposlenika ponovno slanje recenzije, a pritom će se stara recenzija obrisati iz sustava.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-11
-|-
Zahtjev|Sustav će omogućiti pretvaranje dodijeljenih bodova u kupone za popust
Obrazloženje|Studenti u bilo kojem trenutku mogu pratiti stanje njihovih dodatnih bodova, a u istom prozoru mogu te bodove pretvoriti u određene kupone za popust. Postoje 3 razine kupona od kojih svaka zahtjeva određen dio bodova kako bi se kreirala. Najniža razina kupona zahtjeva 1000 bodova i donosi studentima popust od 10% na njihovu narudžbu. Srednja razina kupona zahtjeva 1500 bodova i donosi studentima popust od 15%, dok najviša razina kupona zahtjeva 2000 bodova i donosi popust od 20%. Nakon što student iskoristi bodove za kreiranje kupona, broj njegovih bodova će se smanjiti te će im biti dodijeljen kupon kojeg će moći koristiti za plaćanje buduće narudžbe.
Način provjere|Ako student pokuša kreirati kupon za kojeg nema dovoljan broj bodova, sustav će ga obavijestiti porukom da nije moguće kreirati kupon. S druge strane ako student iskoristi prikladan broj bodova i uspješno kreira kupon, o tome će biti obaviješten porukom i kupon će biti vidljiv na ekranu.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-12
-|-
Zahtjev|Sustav će omogućiti korištenje kupona za smanjenje cijene narudžbe
Obrazloženje|Prilikom naručivanja, studentima će biti omogućeno da iskoristi kupone koje su kreirali uz pomoć dodatnih bodova. Za narudžbe rađene preko aplikacije, studentima će prilikom naručivanja biti otvorena dodatna opcija za iskorištavanje kupona za plaćanje. Kupon će se izbrisati iz sustava nakon što se narudžba izvrši do kraja i evidentira. Na sličan način funkcionira i naručivanje preko blagajne u studentskom restoranu, samo što će student morati unaprijed obavijestiti zaposlenika da želi koristiti kupon pri plaćanju.
Način provjere|Student će prilikom naručivanja moći odabrati samo one kupone koje posjeduje, ili u slučaju da nema nijedan kupon, neće moći pristupiti opciji za plaćanje pomoću kupona. Pravilno korištenje kupona će rezultirati smanjenjem cijene za određen postotak te će se kupon nakon evidencije deaktivirati.
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-13
-|-
Zahtjev|Sustav će omogućiti prikaz popularnosti jela za određen dan, tjedan ili mjesec
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-14
-|-
Zahtjev|Sustav će omogućiti prikaz vremena pripreme jela 
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo

Identifikator|FZ-15
-|-
Zahtjev|Sustav će omogućiti kreiranje izvještaja o jelima za određen dan, tjedan ili mjesec
Obrazloženje|Kako bi student mogao na vrijeme podići narudžbu, omogućeno je praćenje statusa narudžbe odmah nakon što je ona potvrđena.
Način provjere|
Prioritet [1-5]|1
Izvor|Nastavnici na kolegiju Programsko inženjerstvo






