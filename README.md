# Timeclocking GTMC · Manual de pontaj

Draft pentru revizuire. **Nicio fișă nu este aprobată.**

Draftul din 23.12.2026 este public la <https://liviunastasescu.github.io/timeclocking-help/>. Descrie și versiunea nouă a aplicației, care poate să nu fie încă instalată la toți clienții.

## Ce s-a schimbat la 23.12.2026

- Secțiunea „În Timeclocking” este actualizată în toate cele 30 de fișe.
- A apărut fișa `reguli-de-calcul`: opțiunile firmei și trecerea la un export nou.
- A apărut fișa `fereastra-pontaj`: încărcarea automată a lunii, culorile, legenda și majusculele din Excelul pontajului.
- A apărut fișa `documente-hr`: fereastra „Date lipsa” și ce se completează la fiecare document.
- A apărut fișa `tablou-hr`: problemele, datele lipsă și termenele apropiate. Sunt acum 34 de fișe.
- Închiderea lunii: verificarea pornește singură înainte de închidere și avertizează, fără să blocheze.
- Concediul de odihnă: fără drept introdus, soldul rămâne gol; minimul legal este numai informativ.
- REGES: la concediul medical, raportul numără de la data eliberării certificatului.
- Ghidul explică etichetele și cum recunoști versiunea nouă.
- „Ce trebuie confirmat” spune și ce variantă folosește aplicația până la răspuns.
- Regulile legale, exemplele, ID-urile și sursele existente nu s-au schimbat. S-au adăugat două linkuri oficiale: structura Declarației 112 (ANAF) și Codul muncii cu textul din 27.04.2026 (Ministerul Muncii).

## Etichetele din „În Timeclocking”

| Eticheta | Înseamnă | În cod |
|---|---|---|
| fără etichetă | Valabil și în versiunile mai vechi, cu denumiri care pot diferi | – |
| În versiunea nouă | Funcționează după actualizare | `<h3 class="tip" data-tip="nou">` |
| Oprit implicit | Nu lucrează până nu o pornește firma | `<h3 class="tip" data-tip="oprit">` |

Ce nu este sigur stă numai la „Ce trebuie confirmat”. După ce toți clienții au versiunea nouă, eticheta „În versiunea nouă” se poate scoate.

## Deschidere

Deschide `index.html` în browser. Nu are nevoie de instalare, server sau internet. Numai linkurile către surse cer internet.

Pagina nu încarcă resurse externe și nu colectează date. Dacă JavaScript este oprit, toate fișele rămân vizibile.

## Cum revizuiești o fișă

1. Citește „Ce trebuie confirmat”. Acolo sunt întrebările pentru HR, avocat sau salarizare.
2. Deschide linkul către Portalul Legislativ și compară articolul cu textul fișei. Portalul a blocat citirea automată, deci **forma la zi nu a fost verificată acolo**.
3. Verifică exemplul și datele.
4. Verifică secțiunea „În Timeclocking” în aplicație. Pentru textul cu etichetă, folosește versiunea nouă.

## Cum aprobi o fișă

Starea se află sub titlul fiecărei fișe din `index.html`:

```html
<p class="stare" data-stare="in_verificare"><b>În verificare</b> Citit în surse la …</p>
```

După aprobare, înlocuiește tot rândul:

```html
<p class="stare" data-stare="aprobat" data-aprobat-de="Nume, funcție" data-aprobat-la="2027-01-15"><b>Aprobat</b> Aprobat de Nume, funcție, la 15.01.2027.</p>
```

- Fără nume sau fără o dată validă, fișa rămâne „În verificare”.
- După 12 luni, apare „Verificare depășită”.
- Tabelul de pe prima pagină se actualizează singur.
- Mută întrebările rezolvate din „Ce trebuie confirmat” în secțiunea potrivită.
- Dacă schimbi o regulă aprobată, readu fișa în verificare.

Numele persoanei care aprobă devine public odată cu manualul. Cere-i acordul sau scrie numai funcția.

## Ajutor contextual

Aplicația poate deschide direct o fișă, prin adresa manualului urmată de ID. **Nu schimba ID-urile existente.**

| Grup | ID-uri |
|---|---|
| Ghid | `despre-manual` |
| Timpul de muncă | `pontaj-zilnic`, `pauza-de-masa`, `norma-intreaga`, `durata-maxima`, `timp-partial`, `telemunca`, `tineri-sub-18` |
| Ore suplimentare, noapte, sărbători | `ore-suplimentare`, `munca-de-noapte`, `sarbatori-legale` |
| Repaus | `repaus-zilnic`, `repaus-saptamanal` |
| Concedii și absențe | `concediu-odihna`, `concediu-ingrijitor`, `urgenta-familiala`, `concediu-paternal`, `maternitate-program`, `alte-zile-libere`, `absente-nemotivate` |
| Concediul medical | `concediu-medical`, `medical-zi-neplatita`, `medical-coduri` |
| REGES-ONLINE | `reges-ce-contine`, `reges-termene`, `reges-suspendari` |
| Control și date | `control-itm`, `date-personale`, `pastrare-documente` |
| Lucrul în Timeclocking | `fereastra-pontaj`, `inchidere-luna`, `reguli-de-calcul`, `rapoarte-hr`, `documente-hr`, `tablou-hr` |

Exemplu: `index.html#ore-suplimentare`. Merg și codurile fișelor: `#EV-119`, `#OT-90`, `#PT-105`, `#SL-142`, `#CM-EP`.

## Înainte de publicarea finală

1. Aprobă fișele sau decide dacă publici manualul cu fișe „În verificare”.
2. Verifică ce clienți au versiunea nouă. Cei care nu o au folosesc numai textul fără etichetă.
3. Șterge „Draft în revizuire” din antet și linia `noindex`, dacă manualul trebuie găsit de motoarele de căutare.
4. Dacă se schimbă culorile din pontaj, actualizează și mostrele `.celula` din `index.html`.
5. Actualizează lista sărbătorilor legale pentru anul nou.
6. Caută „pauza de masa”, „art 119”, „noapte”, „cod 06”, „reges suspendare” și „export ciel”.
7. Verifică pe telefon și pe calculator.

## Actualizarea pe GitHub Pages, după verificare

1. În repository-ul manualului, înlocuiește **numai** `index.html` și, dacă vrei, `README.md`. Nu încărca tot folderul: fișierele `.log` sunt interne.
2. Așteaptă publicarea, apoi reîncarcă pagina fără cache (Ctrl+F5).
3. Verifică adresa publică și câteva ancore, inclusiv `#reguli-de-calcul`.

[Documentația GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
