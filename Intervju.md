# Aplikacija za biblioteku


Primarna svrha aplikacije je pomoć bibliotekaru za upravljanje "knjižnih" transakcija u biblioteci. Činjenica je da se u većini gradskih i školskih biblioteka koriste papirne kartice koje se popunjavaju prilikom svake primopredaje knjige. Zbog toga, aplikacija treba da "simulira" primopredaju knjiga u nekoj biblioteci.

***

Kao back-end projekta, biti će kreirana baza podataka koja će sadržavati sve matične podatke (knjige, autori, korisnici itd...) kao i sve transakcije (kod koga se nalazi trenutno knjiga i sl.).


U GUI dijelu aplikacije, kao prvi prozor pojaviti će se login/register, gdje će biti moguće registrovati novi akaunt i odraditi login na već postojeći kao korisnik. Biti će kreiran jedan administratorski account koji će imati privilegije administratora tj. bibliotekara (moći će upravljati bazom, vršiti transakciju knjiga, ispis zaduženja, pretraga knjiga po svim parametrima, izdavanje i primanje knjiga, dodavanje novih knjiga, prikaz naručenih knjiga i sl.). 
Korisniku će biti omogućen prikaz njegovih zaduženja, lista dostupnih knjiga kao i mogućnost da "naruči" knjigu (ova opcija će zapravo informisati bibliotekara da korisniku pripremi knjigu koju želi podići - slična stvar kao sa dokumentima na zamgeru). 


***
Pitanja:
1. Koji su podaci neophodni da bi se korisnik mogao registrovati?
2. Koji su podaci neophodni da bi se korisnik mogao login-ati na vlastiti račun?
3. Na koji se način razlikuje prijava administratora od običnog korisnika?
4. Koji podaci o knjizi su vidljivi korisniku?
5. Šta se dešava u situaciji kada je tražena knjiga kod drugog korisnika?
6. Da li postoji vremensko ograničenje na posjedovanje knjige?