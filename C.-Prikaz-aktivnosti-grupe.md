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

## 6. sastanak

* **Datum:** 10. 12. 2025.
* **Teme sastanka:**

  > * Definirani planovi:
  >
  >   * Imati funkcionalnu aplikaciju do Božića
  >   * Nakon Božića prilagoditi dizajn i popraviti sitne bugove
  > * Plan za sljedeća dva tjedna:
  >
  >   * Chatbot page
  >   * Home page
  >   * Group page
  >   * Profile page
  > * Raspodjela zadataka:

**Frontend:**

> * Chatbot page – Luka Kovačević
> * Group page – Timon Menalo
> * Home page – Luka Majcen

**Backend:**

> * Sve potrebno za chatbot – Ante Galić i Luka Kovačević
> * Sve za Group i Home page – Luka Uršić i Luka Kovačević


## 7. sastanak

* **Datum:** 5. 1. 2026.
* **Teme sastanka:**

  > * Dogovorena daljnja implementacija:
  >
  >   * Home tab (analytics endpoint)
  >   * Group page


## 8. sastanak

* **Datum:** 14. 1. 2026.
* **Teme sastanka:**

  > * Napravljena daljnja podjela zadataka:

  > * **Timon Menalo** – prikaz ekrana za člana grupe pri kliku na člana (slično kao u Home pageu)
  > * **Luka Uršić** – vraćanje expenses u analytics endpoint te endpoint za dodavanje i brisanje expenses
  > * **Luka Majcen** – dio Home pagea ispod glavnog prikaza za prikaz i upravljanje expensesima
  > * **Ante Galić** – logout endpoint usklađen s Google autentifikacijom (ako bude potrebno)
  > * **Luka Kovačević** – ispravak bugova vezanih uz chatbot i izrada testova


# Plan rada
<p align="center">
  <img src="https://github.com/user-attachments/assets/34a6b9ab-3eb6-4a68-8ae6-42d0c6a34c92">
</p>
<p align="center">Slika C.1: Gantt Dijagram</p>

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
* Implementacijski dijagram razreda - F. Šturlić (0.5h)
* Dijagram stanja - F. Šturlić (2h)
* Dijagram aktivnosti - F. Šturlić (2h)
* Dijagram komponenti - F. Šturlić (3h)
* Korištene tehnologije i alati - F. Šturlić (1h)
* Ispitivanje programskog rješenja - A. Galić (Backend - 3h), L. Kovačević (Frontend - 2h), F. Šturlić (1h)  
* Dijagram razmještaja - F. Šturlić (1h)
* Upute za puštanje u pogon - L. Kovačević (2h)
* Dnevnik sastajanja - L. Kovačević (0.5h)
* Zaključak i budući rad - F. Šturlić (1h)
* Popis literature - F. Šturlić (0.5h)
* Prezentacija - F.Šturlić (2h)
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
* Chatbot funkcionalnost - L. Kovačević (1h)
* Analitika za home page - L. Kovačević (1h)
* Različita nadogradnja - L. Kovačević (2h)
* Endpoint za logout i poziv na endpoint u frontendu - A. Galić (1h)
* Backend dio chatbota - A. Galić (10h)
* Endpointi za group page - T. Menalo (2h), L. Uršić (5h)
* Endpointi za expense - L. Uršić(3h)
* Endpointi za home page i expensove - L. Majcen (2h)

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
* Chatbot page - L. Kovačević (2h)
* Home page - L. Kovačević (2h)
* Razliciti bug fixed i nadogradnja - L. Kovačević (2h)
* Profile page na frontendu sa osnovnim informacijama korisnika - A. Galić (2h)
* Endpoint testovi za user, transaction i chatbot app- A. Galić (3h)
* Mali popravci u frontendu - A. Galić(~1h)
* Group page - T. Menalo (6h)
* Bug fix na frontendu - T. Menalo (2h)
* Home page frontend - L. Majcen (6h)

### Frontend transakcije:
* Hook za slanje transakcija, analiza računa, available categories, popup za kategorije, poboljšanja manual unosa i bottom bara - L. Kovačević (5h)

### Google prijava:
* Google login u frontend i backendu, ispravci redirecta i errora, dodavanje profile_completed polja i redirect na profile setup - L. Kovačević (6h)
* Uspostava Oauth 2.0 tokena za google authentikaciju na backendu - A. Galić (15h)


# Dijagram pregleda promjena 
<p align="center">
  <img src="https://github.com/user-attachments/assets/65aacc3e-fb60-4633-b7b6-7367fb26fb10">
</p>
<p align="center">Slika C.2: Dijagram pregleda promjena</p>


# Kjučni izazovi i rješenja

Tijekom razvoja aplikacije najveći izazovi bili su usklađivanje rokova, implementacija složenih funkcionalnosti poput AI prepoznavanja računa i upravljanja grupama te sinkronizacija backend i frontend dijela. Problemi su riješeni kroz redovite timske sastanke, podjelu zadataka prema ekspertizi članova tima i stalno testiranje implementiranih rješenja. Naučili smo važnost komunikacije, planiranja i prilagodbe prioriteta, što je značajno doprinijelo uspješnom završetku projekta.

