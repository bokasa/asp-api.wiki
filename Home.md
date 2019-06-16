Opis:

Projekat se sastoji od oglasa, korisnika koji prave oglase, kategorija kojima oglasi pripadaju i komentarima na oglase. Sadrzi Api i MVC projekte. Koriste se servisi kroz interfejse i komande.

Api aplikacija obezbedjue CRUD za kljucne entitete ( Users i Ads ) i vraca potrebne informacije i statusne kodove. Za ostale entitete odradjene su komande za dohvatanje svih i dohvatanje jednog.

/users vraca sve informacije o korisniku, kao i njegove oglase i komentare dok /ads vraca informacije o oglasima, komentarima na oglase, kategoriju kojoj pripadaju i komentare koje poseduju.

Web aplikacija obezbedjuje CRUD za Users, Ads I Categories i vraca potrebne informacije i statusne kodove.

Odradjeno je slanje maila, pretraga, klijentska i serverska validacija. Za rad sa bazom koriscen je CodeFirst pristup.

Dijagram baze:


![dijagram](https://user-images.githubusercontent.com/41929562/59567681-f6088080-9070-11e9-94c4-38d4acc77a51.jpeg)