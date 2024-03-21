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
Problemska domena pokriva područje rada studentskog restorana. Uvodi se novo softversko rješenje koje bi trebalo olakšati rad trenutnog sustava i pomoći pri poboljšanju usluge. Služi kao potpora već postojećem sustavu naručivanja u studentskom restoranu tako što nudi nova poboljšanja studentima i zaposlenicima. Uz trenutnu mogućnost naručivanja jela uživo u studentskom restoranu preko studentske X-ice, softversko rješenje uvodi novi način naručivanja jela pomoću aplikacije. Studenti će se moći prijaviti u aplikaciju pomoću X-ice ili JMBAG-a te će moći naručiti jelo po želji bez dodatnog čekanja na red u studentskom restoranu. Time bi se trebale smanjiti potencijalne gužve u studentskom restoranu, a uz to će se moći evidentirati narudžba i njen trenutni status.

Uz potporu pri naručivanju, softver će dodati novu uslugu recenziranja jela od strane studenata. Svaki student će nakon konzumiranja jela dobiti mogućnost da ostavi recenziju za to jelo na skali od 1 do 5 što uključuje njegovo zadovoljstvo sa okusom i količinom hrane te po želji dodatan komentar. Time će se dati do znanja zaposlenicima koja jela su poželjnija od drugih, a studenti, koji su ostavili povratnu informaciju, biti će nagrađeni kuponima.

Kroz aplikaciju će se moći pratiti i vrijeme pripreme svake narudžbe što će dati do znanja zaposlenicima koja jela zahtijevaju možda previše vremena za pripremu te time usporavaju protok narudžbi. Dok će se preko studentskih recenzija moći vidjeti koja jela su najpopularnija u određenom danu, tjednu ili mjesecu. Sve to će utjecati na izbor jela za izradu budućih menija tj. koja jela će biti najpoželjnija i stvarati najmanje zastoja prilikom naručivanja.

### 1.3 Definicije, akronimi i skraćenice
* **studentska X-ica**- službeni dokument kojeg posjeduje svaki redovni student preko kojeg je evidentiran u sustav za praćenje studenata te mu omogućuje hranjene u studentskom restoranu po nižoj cijeni
* **JMBAG**- skraćeno od Jedinstveni Matični Broj Akademskog Građana, dodjeljuje se pri upisu u visokoobrazovnu ustanovu
* **SCVZ**- skraćeno od Studentski centar Varaždin

