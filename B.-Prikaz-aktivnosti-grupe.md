#Dnevnik sastajanja

## 1. sastanak
* **Datum:** 9. 10. 2025.
* **Prisustvovali:** Luka Kovacević, Luka Majcen, Luka Uršić, Timon Menalo, Ante Galić, Filip Šturlić
* **Teme sastanka:**
  > * Definirali ideju i izgled cijelog sustava
  > * Napravili inicijalnu podjelu posla, uz dogovor da će se po potrebi mijenjati nakon što vidimo kako se tko snašao


## 2. sastanak
* **Datum:** 15. 10. 2025.
* **Prisustvovali:** Luka Kovacević, Luka Majcen, Luka Uršić, Timon Menalo, Ante Galić, Filip Šturlić
* **Teme sastanka:**
  > * Daljnja razrada organizacije rada: postavljanje GitHub Projects i objašnjenje rada s issues
  > * Dogovor da se prvo napravi dizajn u Figmi te da se prema njemu vodi kod programiranja
  > * U backendu odlučeno prvo napraviti inicijalni model baze


## 3. sastanak
* **Datum:** 23. 10. 2025.
* **Prisustvovali:** Luka Kovacević, Luka Majcen, Luka Uršić, Timon Menalo, Ante Galić, Filip Šturlić
* **Teme sastanka:**
  > * Napravljen veliki dio dokumentacije
  > * Daljnja podjela koraka za frontend i backend: login i register funkcionalnosti


## 4. sastanak
* **Datum:** 29. 10. 2025.
* **Prisustvovali:** Luka Kovacević, Luka Majcen, Luka Uršić, Timon Menalo, Ante Galić, Filip Šturlić
* **Teme sastanka:**
  > * Backend planovi: profile setup, dodavanje transakcija, Google OAuth, povezivanje OpenAI API-ja
  > * Frontend planovi: Camera view (odabir tipa unosa – slika ili ručno) te dizajn za profile setup


## 5. sastanak
* **Datum:** 9. 11. 2025.
* **Prisustvovali:** Luka Kovacević, Luka Majcen, Luka Uršić, Timon Menalo, Ante Galić, Filip Šturlić
* **Teme sastanka:**
  > * Sve je bilo spremno za prvu predaju, pa je dogovoreno poboljšati dizajn i user experience na frontendu
  > * Dodano još 3 stavke u dokumentaciji

# Plan rada
<p align="center">
  <img src="https://github.com/user-attachments/assets/34a6b9ab-3eb6-4a68-8ae6-42d0c6a34c92">
</p>
<p align="center">Slika B.1: Gantt Dijagram</p>

# Tablica aktivnosti

* Inicijalno postavljanje repozitorija (README, CODE_OF_CONDUCT, inicijalni backend projekt) - L. Kovačević (2h)
* Upravljanje projektom - L. Kovačević (6h)

## Dokumentacija:

* Opis projektnog zadatka - F. Šturlić (2h)
* Funkcionalni i Nefunkcionalni zahtjevi - F. Šturlić (3h)
* Opis pojedinih obrazaca - F. Šturlić (2h)
* Dijagram obrazaca - F. Šturlić (3h)
* Sekvencijski dijagrami - F. Šturlić (2h)
* Arhitektura i dizajn sustava - F. Šturlić (2h)
* Baza podataka - L. Uršić (3.5h). F. Šturlić (1h)
* Dijagram razreda - L. Uršić (2h), F. Šturlić (0.5h)
* Dijagram stanja
* Dijagram aktivnosti
* Dijagram komponenti
* Korištene tehnologije i alati
* Ispitivanje programskog rješenja
* Dijagram razmještaja
* Upute za puštanje u pogon
* Dnevnik sastajanja - L. Kovačević (0.5h)
* Zaključak i budući rad
* Popis literature - F. Šturlić (0.5h)
 ---
## Izrada aplikacije:

### Backend:
* Modeli i serijalizeri, autentikacija (register/login), AI obrada računa, kategorije u adminu, priprema za deploy na Heroku - L. Kovačević (15h)
* Modeli baze podataka - A. Galić (3h)
* Unit testovi modela baze podataka- A. Galić (4h)
* Pisanje modela – L. Uršić (0.5h)
* Pisanje Serializer-a za modele – L. Uršić(4h)
* Pisanje API endpoint-a – L. Uršić (6h)
* Testiranje endpoint-a – L. Uršić (2h)

### Frontend:
* Landing, login i signup ekrani, dizajn (boje, sjene, tab bar), state za inpute, validacija i osnovni API pozivi - L. Kovačević (5h)
* Dizajn na figmi - T. Menalo (10h)
* Izrada prijave i registracije - T. Menalo (15h)
* Izrada ručnog unosa - T. Menalo (25h)
* Spajanje s bazom podataka - T. Menalo (5h)
* Dizajn na figmi - L. Majcen (7h)
* Postavljene rute - L. Majcen (3h)
* Kamera tab - L. Majcen (5h)
* Profile tab- L. Majcen (2h)
* Početna stranica - L. Majcen (5h)
* Postavljanje profila nakon registracije - L. Majcen (20h)
* Povezivanje podataka za postavljanje profila sa bazom i backendom - L. Majcen (10h)

### Frontend transakcije:
* Hook za slanje transakcija, analiza računa, available categories, popup za kategorije, poboljšanja manual unosa i bottom bara - L. Kovačević (5h)

### Google prijava:
* Google login u frontend i backendu, ispravci redirecta i errora, dodavanje profile_completed polja i redirect na profile setup - L. Kovačević (6h)
* Uspostava Oauth 2.0 tokena za google authentikaciju na backendu - A. Galić (15h)


# Dijagram pregleda promjena 

Prenijeti dijagram pregleda promjena nad datotekama projekta. Potrebno je na kraju
projekta generirane grafove s githuba prenijeti u ovo poglavlje dokumentacije. Dijagrami
za vlastiti projekt se mogu preuzeti s github.com stranice, u izborniku Repository, pritiskom
na stavku Contributors.

# Kjučni izazovi i rješenja

* Zaključno
* Opis izazova: Glavni izazovi tijekom projekta (npr. kašnjenje u razvoju, tehnički problemi).
* Rješenja: Način na koji su izazovi riješeni, kao i naučene lekcije koje su doprinijele napretku tima.


