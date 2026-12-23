# Timeclocking GTMC · Manual de pontaj

Draft pentru revizuire. **Nicio fișă nu este aprobată și manualul nu este publicat.**

## Deschidere

Deschide `index.html` în browser. Nu are nevoie de instalare, server sau internet. Numai linkurile către surse cer internet.

Pagina nu încarcă resurse externe și nu colectează date. Dacă JavaScript este oprit, toate fișele rămân vizibile.

## Cum revizuiești o fișă

1. Citește „Ce trebuie confirmat”. Acolo sunt întrebările pentru HR, avocat sau salarizare.
2. Deschide linkul către Portalul Legislativ și compară articolul cu textul fișei. Portalul a blocat citirea automată, deci **forma la zi nu a fost verificată acolo**.
3. Verifică exemplul și datele.
4. Verifică secțiunea „În Timeclocking” în versiunea instalată la client.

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
| Lucrul în Timeclocking | `inchidere-luna`, `rapoarte-hr` |

Exemplu: `index.html#ore-suplimentare`. Merg și codurile fișelor: `#EV-119`, `#OT-90`, `#PT-105`, `#SL-142`, `#CM-EP`.

## Înainte de publicare

1. Aprobă fișele sau decide dacă publici manualul cu fișe „În verificare”.
2. Șterge „Draft în revizuire” din antet și linia `noindex`, dacă manualul trebuie găsit de motoarele de căutare.
3. Actualizează lista sărbătorilor legale pentru anul nou.
4. Caută „pauza de masa”, „art 119”, „noapte”, „cod 06” și „reges suspendare”.
5. Verifică pe telefon și pe calculator.

## Publicare pe GitHub Pages, după aprobare

1. Creează un repository separat pentru manual.
2. Adaugă **numai** `index.html` și, dacă vrei, `README.md`. Nu încărca tot folderul: fișierele `.log` sunt interne.
3. Deschide Settings → Pages.
4. Alege Deploy from a branch, apoi `main` și `/ (root)`.
5. Apasă Save și verifică adresa publică și câteva ancore.

[Documentația GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
