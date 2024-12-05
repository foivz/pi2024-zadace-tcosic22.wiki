FZ-6
Identifikator|FZ-6
-|-
Zahtjev|Sustav će omogućiti sudcima evidentiranje i ažuriranje rezultata partija
Obrazloženje|Sudcu je omogućeno unošenje evidencije rezultata partija za pojedino kolo željenog turnira. Za pojedinu partiju unutar kola može se definirati par igrača koji je sudjelovao u njoj te konačni rezultat. U slučaju da se radi o ekipnom natjecanju, sudac može definirati klub te parove igrača koji su sudjelovali u partiji. Ako je unesao pogrešne podatke ili je došlo do promjene, sudac po potrebi može ažurirati unesene evidencije partija.
Način provjere|Potrebno je odabrati par igrača iz sustava te rezultat partije čime će se kreirati evidencija partije unutar odabranog kola turnira. Kod ekipnog natjecanja, potrebno je dodatno odabrati i klub iz sustava te prikladne parove igrača. Kod ažuriranja se mogu, ali i ne moraju mijenjati postojeći podaci. U oba slučaja će se ažuriranje uspješno izvršiti.
Prioritet [1-5]|1
Izvor|Projektna dokumentacija

Naziv|Opis
-|-
Naziv|Evidencija rezultata partija
Kratki opis|Sudac može unositi rezultate pojedinih partija što uključuje informacije o igračima koji su sudjelovali u partiji. Sudac može po potrebi ažurirati evidencije partije.
Sudionici|Sudac 
Okidači|Sudac odabire turnir iz popisa evidentiranih turnira za koji želi evidentirati partije.
Preduvjet|Turnir je evidentiran u sustavu.
Stanje sustava nakon uspješnog izvršenja|Na popisu partija za pojedini turnir se nalazi novokreirana evidencija partije.
Iznimke| Nije odabran par igrača. Nije odabran rezultat partije. Nije odabran klub. Unesen par koji je već evidentiran za odabrano kolo.
Stanje sustava nakon pojave iznimke| Rezultati partije nisu evidentirani.
Standardni proces|(1) Sudac odabire turnir (pojedinačno natjecanje) iz popisa evidentiranih turnira (2) Sudac otvara pregled evidencija za željeno kolo turnira (3) Odabir opcije "Unesi novu evidenciju" unutar odabranog kola (4) Odabir para igrača iz padajućeg izbornika (5) Unos rezultata partije za odabrani par (6) Evidencija partije prikazana na popisu evidencija kola
Alternativni proces 1| (1)-(2) Isto kao kod standardnog (3) Odabir "Ažuriraj evidenciju" unutar odabranog kola (4) Promjena željenih vrijednosti (5)   Ažurirana evidencija partije na popisu 
Alternativni proces 2| (1) Sudac odabire turnir (ekipno natjecanje) iz popisa evidentiranih turnira (2)-(3) Isto kao kod standardnog (4) Odabir kluba iz padajućeg izbornika (5) Odabir parova igrača iz padajućeg izbornika (6) Unos rezultata partije za odabrane klubove (7) Isto kao kod standardnog
Alternativni proces 3| (1) Sudac odabire turnir (ekipno natjecanje) (2) Isto kao kod standardnog (3) Odabir "Ažuriraj evidenciju" unutar odabranog kola (4) Promjena željenih vrijednosti (5) Ažurirana evidencija partije na popisu

FZ-7
Identifikator|FZ-7
-|-
Zahtjev|Sustav će omogućiti sudcima generiranje rang-listi po završetku turnira
Obrazloženje|Na kraju svakog turnira, sudac ima mogućnost generiranja izvještaja u kojem će biti prikazana rang-lista svih igrača koji su sudjelovali na turniru. Igrači su rangirani s obzirom na njihov broj bodova, od najboljeg prema najgorem. U slučaju ekipnog natjecanja, može se generirati rang-lista klubova s obzirom na rezultate njihovih igrača.
Način provjere|Uspješno generiran izvještaj ako su svi preduvjeti zadovoljeni.
Prioritet [1-5]|1
Izvor|Projektna dokumentacija

Naziv|Opis
-|-
Naziv|Prikaz rang-liste turnira
Kratki opis|Sudac može generirati izvještaj koji će sadržavati rang-listu igrača turnira s obzirom na njihove rezultate partija. Ako se radi o ekipnom natjecanju, može generirati rang-listu klubova koji sudjeluju u turniru.
Sudionici|Sudac 
Okidači|Sudac odabire turnir iz popisa evidentiranih turnira za koji želi evidentirati partije.
Preduvjet|Turnir je evidentiran u sustavu. Evidentirane su sve partije za pojedini turnir.
Stanje sustava nakon uspješnog izvršenja|Generiran izvještaj koji sadrži rang-listu.
Iznimke| Pokušaj generiranja izvještaja za turnir s nepotpunom evidencijom partija.
Stanje sustava nakon pojave iznimke| Izvještaj nije generiran.
Standardni proces|(1) Sudac odabire turnir (pojedinačno natjecanje) iz popisa evidentiranih turnira (2) Odabir "Generiraj rang-listu" (3) Otvara se prozor sa generiranom rang-listom igrača
Alternativni proces 1| (1) Sudac odabire turnir (ekipno natjecanje) iz popisa evidentiranih turnira (2) Isto kao kod standardnog (3) Otvara se prozor sa generiranom rang-listom klubova

FZ-10
Identifikator|FZ-10
-|-
Zahtjev|Sustav će omogućiti pregled informacija o pojedinim igračima
Obrazloženje|Omogućeno je pregledavanje informacija o igračima koji su prethodno dodani u sustavu. Prikazuju se osnovne informacije poput imena, prezime, ratinga, kluba i nacionalnosti igrača. Osim toga može se pregledavati i povijest svih partija u kojima je igrač sudjelovao, a evidentirane su u sustavu.
Način provjere|Uspješno dohvaćanje podataka o igraču koji se prikazuju na ekranu.
Prioritet [1-5]|1
Izvor|Projektna dokumentacija

Naziv|Opis
-|-
Naziv|Pregled informacija o igračima
Kratki opis|Prijavljeni korisnik može pregledavati osnovne informacije o odabranom igraču te povijest partija u kojima je sudjelovao
Sudionici|Korisnik
Okidači|Korisnik odabire igrača za kojeg želi pregledati informacije.
Preduvjet|Igrač je dodan u sustav. Pronađeno je ime igrača tijekom pretraživanja.
Stanje sustava nakon uspješnog izvršenja|Prikaz podataka o odabranom igraču.
Iznimke| Nije primjenjivo.
Stanje sustava nakon pojave iznimke| Nije primjenjivo.
Standardni proces|(1) Korisnik odabire igrača za kojeg želi pregledati informacije (2) Prikaz osnovnih informacija o igraču (3) Odabir "Pregled povijesti partija igrača" (4) Prikaz evidentiranih partija u kojima je evidentiran igrač