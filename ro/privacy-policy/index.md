---
layout: default
title: "Politica de confidențialitate"
permalink: /ro/privacy-policy/
lang: ro
---

*Aceasta este o traducere. În caz de conflict, prevalează [versiunea în limba engleză](https://etcho.github.io/poopify-legal/privacy-policy/).*

# Poopify - Politica de confidențialitate

**Data intrării în vigoare:** 21 octombrie 2026
**Versiunea:** 1.0

Această Politică de confidențialitate explică ce date cu caracter personal prelucrează aplicația Poopify („Aplicația”), de ce le prelucrează și ce drepturi ai. Se aplică Aplicației pe toate dispozitivele și serviciului opțional Sincronizare în cloud.

## Rezumat

- **În mod implicit, înregistrările tale de sănătate nu părăsesc niciodată dispozitivul.** În Modul local, tot ce înregistrezi (evacuări, ciclul menstrual, simptome, notițe, profiluri) este stocat numai pe telefonul tău. Noi nu îl primim.
- **Sincronizarea în cloud este opțională.** Dacă o activezi și îți dai consimțământul explicit, o copie a înregistrărilor tale este stocată în cloud (Google Firebase, în Uniunea Europeană) pentru a putea fi sincronizată între dispozitivele tale. Sincronizarea în cloud este pusă la dispoziție treptat și **poate să nu fie disponibilă în toate regiunile**.
- **Nu îți vindem niciodată datele, nu folosim niciodată înregistrările tale de sănătate pentru publicitate și nu le partajăm cu nimeni pentru scopurile lui.**
- Aplicația afișează reclame și folosește servicii Google de analiză și de raportare a blocărilor. Aceste servicii primesc identificatori ai dispozitivului și informații despre utilizarea aplicației, **dar nu și conținutul înregistrărilor tale de sănătate.**
- Poți dezactiva Sincronizarea în cloud, poți exporta datele sau poți șterge contul din cloud oricând, direct în Aplicație (Meniu > Confidențialitate).

---

## 1. Cine răspunde pentru datele tale

Operatorul datelor tale cu caracter personal este:

Everton Carvalho Leite, dezvoltator independent, Rio de Janeiro, Brazilia
E-mail: **poopify.dev@gmail.com**

- **Contact pentru protecția datelor / Encarregado (LGPD):** Everton Carvalho Leite, poopify.dev@gmail.com

## 2. Date stocate numai pe dispozitivul tău (Modul local)

Când folosești Aplicația fără Sincronizare în cloud, următoarele date sunt stocate **numai pe dispozitivul tău**, în spațiul de stocare privat al Aplicației:
- înregistrările pe care le introduci: data și ora, caracteristicile scaunului, simptome, durere, notițe despre medicamente și alimentație, metoda de igienă, informații despre ciclul menstrual, notițe cu text liber;
- profilurile pe care le creezi (nume, pictogramă, data nașterii - opțional) și setările Aplicației.

Nu avem acces la aceste date. Ele nu sunt trimise nici nouă, nici vreunei terțe părți, cu excepția cazurilor următoare, pe care le controlezi tu:
- **Exporturi și partajare:** când exporți o copie de rezervă, un fișier CSV, JSON sau PDF, fișierul este creat pe dispozitivul tău și este trimis doar unde alegi tu să-l partajezi.
- **Copia de rezervă a dispozitivului Android:** în funcție de setările dispozitivului, Android poate include datele Aplicației în propria copie de rezervă a dispozitivului în contul tău Google. Această copie este gestionată de Google și de setările dispozitivului tău, nu de noi.

## 3. Sincronizarea în cloud (opțională)

Sincronizarea în cloud este o funcție opțională, pusă la dispoziție treptat. **Poate să nu fie disponibilă în toate țările sau regiunile**, iar acolo unde nu este disponibilă, Aplicația nu o afișează.

### 3.1 Ce prelucrăm
Dacă activezi Sincronizarea în cloud, prelucrăm:
- **Date de cont:** un identificator unic al contului și adresa de e-mail a contului cu care te autentifici (de exemplu, contul tău Google), gestionate de Firebase Authentication.
- **Înregistrările tale de sănătate:** o copie a înregistrărilor și a profilurilor descrise în Secțiunea 2, **fără datele de localizare**.
- **Date tehnice de sincronizare:** identificatorul dispozitivului generat de Aplicație, momentele modificărilor și starea sincronizării.
- **Înregistrarea consimțământului:** versiunea Politicii de confidențialitate și a Termenilor de utilizare pe care le-ai acceptat și când.
- **Semnale de integritate a Aplicației:** informații care confirmă că cererile provin de la o copie autentică a Aplicației (Firebase App Check cu Google Play Integrity).

### 3.2 De ce și pe ce temei juridic
- **Scop:** exclusiv pentru a-ți stoca înregistrările și a le sincroniza între dispozitivele autentificate în contul tău și pentru a-ți permite să le restaurezi pe un dispozitiv nou.
- **Temei juridic:** **consimțământul tău explicit** (GDPR art. 6 alin. (1) lit. (a) și art. 9 alin. (2) lit. (a); LGPD art. 7, I și art. 11, I; precum și reguli echivalente din alte jurisdicții). Datele de cont și datele tehnice sunt prelucrate pentru că sunt necesare furnizării serviciului solicitat de tine (GDPR art. 6 alin. (1) lit. (b); LGPD art. 7, V).
- Îți poți **retrage consimțământul oricând**, ștergând datele din cloud în Aplicație (Secțiunea 9). Dezactivarea Sincronizării în cloud oprește doar sincronizarea: copia aflată deja în cloud rămâne acolo până o ștergi, iar Aplicația îți propune să o ștergi când dezactivezi Sincronizarea în cloud. Retragerea nu afectează prelucrarea efectuată înainte de ea.
- **Nu** folosim datele tale din cloud pentru analiză, publicitate, creare de profiluri, cercetare, antrenarea inteligenței artificiale sau în alt scop decât furnizarea Sincronizării în cloud către tine.

### 3.3 Unde sunt stocate datele
Datele Sincronizării în cloud sunt stocate pe servere Google Cloud situate în **Uniunea Europeană** (Firestore multi-regiune „eur3”). Google acționează ca împuternicit al nostru în temeiul Firebase Data Processing and Security Terms.

### 3.4 Cine are acces
- **Prin Aplicație, numai contul tău.** Regulile de securitate de pe servere împiedică orice alt cont să citească sau să scrie datele tale.
- **Dezvoltatorul, numai în cazuri excepționale.** Datele sunt criptate în tranzit și în repaus, dar nu cap-coadă: din punct de vedere tehnic, pot fi văzute prin consola de administrare a serviciului. Această consolă este limitată la contul dezvoltatorului, protejată cu autentificare în doi pași, iar accesul la ea este înregistrat. Ne uităm la datele tale din cloud numai dacă ne ceri explicit ajutor pentru contul tău sau dacă legea ne obligă.
- **Google**, în calitate de furnizor al infrastructurii noastre, prelucrează datele numai pentru a le găzdui în numele nostru.

### 3.5 Disponibilitatea în funcție de regiune
Sincronizarea în cloud poate fi indisponibilă în unele țări sau regiuni din motive juridice sau tehnice. Dacă Sincronizarea în cloud devine indisponibilă unde te afli, sincronizarea se oprește, datele de pe dispozitivele tale nu sunt afectate, iar contul și datele din cloud le poți șterge oricând în Meniu > Confidențialitate.

## 4. Publicitate

- Aplicația afișează reclame furnizate de **Google AdMob**. AdMob poate prelucra identificatorul de publicitate al dispozitivului tău, adresa IP și informații despre reclamele afișate și accesate.
- În Spațiul Economic European, în Regatul Unit și în Elveția, precum și oriunde altundeva este cerut de lege, îți cerem consimțământul înainte ca reclamele să fie personalizate, folosind instrumentul de consimțământ al Google. Îți poți schimba alegerea oricând în meniul Aplicației, la **Opțiuni de confidențialitate pentru reclame** (afișat acolo unde se aplică această alegere).
- Pe Android îți poți reseta sau șterge și ID-ul de publicitate din setările dispozitivului.
- **Conținutul înregistrărilor tale de sănătate nu este niciodată partajat cu AdMob și nu este folosit pentru a alege reclamele.**
- Dacă achiziționezi „Elimină reclamele”, reclamele nu mai sunt afișate.
- Mai multe informații: https://policies.google.com/technologies/partner-sites

## 5. Analiză și rapoarte de blocare

- Folosim **Google Analytics pentru Firebase** pentru a înțelege cum este folosită Aplicația (de exemplu, ce ecrane sunt deschise și ce funcții sunt folosite) și **Firebase Crashlytics** pentru a primi rapoarte despre blocări și erori.
- Aceste servicii prelucrează un identificator al instanței Aplicației, informații despre dispozitiv și sistemul de operare, localizarea aproximativă dedusă din adresa IP (țară și regiune) și evenimente de utilizare.
- Evenimentele de utilizare înregistrează **faptul că** o funcție a fost folosită (de exemplu, „a fost creată o înregistrare”), **niciodată conținutul** a ceea ce ai înregistrat.
- **Temei juridic:** interesul nostru legitim de a menține Aplicația funcțională și de a o îmbunătăți (GDPR art. 6 alin. (1) lit. (f); LGPD art. 7, IX) sau consimțământul tău, acolo unde legea îl cere.
- Analytics este legat de Google AdMob numai pentru a măsura performanța și veniturile reclamelor afișate în Aplicație. **Datele de analiză nu sunt folosite pentru a personaliza reclamele** (personalizarea reclamelor și semnalele Google sunt dezactivate în setările noastre Analytics) și nu sunt partajate cu alți parteneri de publicitate.
- **Păstrare:** datele evenimentelor de analiză sunt păstrate 2 luni, iar datele de analiză la nivel de utilizator, până la 14 luni. Rapoartele de blocare sunt păstrate până la 90 de zile.

## 6. Achiziții

Achizițiile (cum ar fi „Elimină reclamele”) sunt procesate de **Google Play**. Primim doar informațiile necesare pentru a confirma achiziția (cum ar fi un token de achiziție și starea). Nu primim datele tale de plată. Pentru plată se aplică politica de confidențialitate a Google.

## 7. E-mailuri de suport

Dacă ne trimiți un e-mail, îți prelucrăm adresa de e-mail și conținutul mesajului numai pentru a-ți răspunde și păstrăm conversația ca evidență a istoricului nostru de suport, până ne ceri să o ștergem. Te rugăm să nu trimiți informații despre sănătate prin e-mail decât dacă este necesar.

## 8. Cu cine partajăm datele

Nu vindem date cu caracter personal și nu le „partajăm” pentru publicitate comportamentală între contexte.

Folosim următorii furnizori de servicii (împuterniciți), care prelucrează datele în numele nostru și conform instrucțiunilor noastre, sau ca operatori independenți acolo unde se precizează:

| Furnizor | Serviciu | Date | Rol |
|---|---|---|---|
| Google (Firebase Authentication, Cloud Firestore, App Check) | Sincronizare în cloud | Cont, date ale Sincronizării în cloud | Împuternicit |
| Google (Analytics pentru Firebase, Crashlytics) | Analiză și rapoarte de blocare | Evenimente de utilizare, date despre dispozitiv, identificatori | Împuternicit |
| Google (AdMob) | Publicitate | ID de publicitate, IP, interacțiuni cu reclamele | Operator independent pentru reclame, vezi Secțiunea 4 |
| Google (Google Play) | Achiziții | Date despre achiziții | Operator independent |

Putem dezvălui date și atunci când legea o cere sau pentru a proteja drepturile, siguranța sau securitatea utilizatorilor ori ale Aplicației, dar numai în măsura strict necesară, și te vom anunța atunci când legea permite.

## 9. Opțiunile și drepturile tale

### 9.1 Disponibile oricând în Aplicație
- **Dezactivează Sincronizarea în cloud:** datele rămân pe dispozitivul tău, iar Aplicația continuă să funcționeze în Modul local.
- **Șterge contul din cloud și datele din cloud:** în Aplicație (Meniu > Confidențialitate > Șterge un cont de Sincronizare în cloud sau Meniu > Sincronizare în cloud > Șterge contul și datele din cloud) sau la [https://etcho.github.io/poopify-legal/ro/delete-account/](https://etcho.github.io/poopify-legal/ro/delete-account/).
- **Exportă-ți datele** (copie de rezervă SQL, CSV, JSON, PDF), pentru acces și portabilitate.
- **Corectează sau șterge înregistrări** direct în Aplicație.

### 9.2 Drepturile tale
În funcție de locul în care locuiești, poți avea dreptul de a: accesa datele; a le corecta; a le șterge; a restricționa prelucrarea sau a te opune acesteia; la portabilitatea datelor; a retrage consimțământul; a nu face obiectul unor decizii bazate exclusiv pe prelucrare automată; și a fi informat cu cine sunt partajate datele.
- **Uniunea Europeană / SEE / Regatul Unit (GDPR / UK GDPR):** toate drepturile de mai sus. Poți depune o plângere și la autoritatea locală de protecție a datelor.
- **Brazilia (LGPD, art. 18):** confirmarea prelucrării, accesul, corectarea, anonimizarea, blocarea sau ștergerea datelor inutile, portabilitatea, ștergerea datelor prelucrate pe baza consimțământului, informații despre partajare, informații despre posibilitatea de a refuza consimțământul și consecințele refuzului, precum și retragerea consimțământului. Poți depune o plângere și la ANPD (Autoridade Nacional de Proteção de Dados).
- **Statele Unite:** vezi Secțiunile 11 și 12.
- **Alte țări:** respectăm drepturile echivalente prevăzute de legea ta locală.

Pentru a-ți exercita un drept care nu este disponibil direct în Aplicație, trimite un e-mail la **poopify.dev@gmail.com**. Vom răspunde în termenul cerut de lege pentru fiecare tip de cerere (de exemplu, până la 15 zile pentru confirmarea completă a prelucrării și accesul la datele tale conform LGPD și o lună conform GDPR, termen pe care GDPR îl permite prelungit în unele cazuri). Este posibil să fie nevoie să verificăm că cererea provine de la titularul contului.

## 10. Cât timp păstrăm datele

| Date | Păstrare |
|---|---|
| Datele din Modul local | Pe dispozitivul tău, până le ștergi sau dezinstalezi Aplicația |
| Datele Sincronizării în cloud | Până ștergi contul din cloud sau datele din cloud; sau, cel târziu, până când contul nu a fost folosit de niciun dispozitiv timp de 24 de luni consecutive; sau până când Sincronizarea în cloud este întreruptă definitiv. Datele de pe dispozitivele tale nu sunt afectate în niciunul dintre aceste cazuri |
| Datele șterse din cloud | Eliminate imediat din sistemele noastre active; copiile reziduale din sistemele de backup ale Google sunt șterse în termenele stabilite de condițiile de ștergere a datelor Google Cloud |
| Evidența consimțămintelor (ce versiuni ale acestor documente ai acceptat și când) | Stocată împreună cu contul tău de Sincronizare în cloud și ștearsă odată cu el sau când îți ștergi datele din cloud |
| Analiză / rapoarte de blocare | Vezi Secțiunea 5 |
| E-mailuri de suport | Vezi Secțiunea 7 |

## 11. Informații suplimentare pentru rezidenții din Statele Unite

- **Categorii colectate:** identificatori (ID de cont, ID de instanță a Aplicației, ID de publicitate, adresă IP); activitate pe internet sau electronică (evenimente de utilizare a Aplicației); geolocalizare aproximativă (din IP, pentru analiză); **informații personale sensibile / date de sănătate ale consumatorilor** (doar cu Sincronizarea în cloud, vezi Secțiunea 12); informații comerciale (starea achizițiilor).
- Nu vindem informații personale și nu le partajăm pentru publicitate comportamentală între contexte și nu am făcut-o nici în ultimele 12 luni.
- Folosim informațiile personale sensibile doar pentru a furniza serviciul solicitat de tine, așa că dreptul de a limita utilizarea lor este aplicat în mod implicit.
- **California, Colorado, Connecticut, Virginia, Oregon, Texas și alte state cu legi privind confidențialitatea consumatorilor:** ai dreptul de a afla, a accesa, a corecta și a șterge informațiile tale personale și de a nu fi discriminat pentru exercitarea acestor drepturi. Poți contesta orice decizie privind cererea ta răspunzând la răspunsul nostru.
- Nu colectăm cu bună știință informații personale de la copii sub 13 ani prin conturile de Sincronizare în cloud (vezi Secțiunea 13).

## 12. Politica de confidențialitate privind datele de sănătate ale consumatorilor (Washington, Nevada, Connecticut și legi similare)

{% include ro/consumer-health-data.md %}

## 13. Copii

- Aplicația este un jurnal personal de sănătate și nu se adresează copiilor.
- **Conturile de Sincronizare în cloud sunt numai pentru adulți** (18 ani sau vârsta majoratului din locul în care locuiești).
- Părinții și tutorii pot folosi Aplicația pentru a ține evidența copiilor lor, în profiluri separate. În acest caz, părintele sau tutorele răspunde pentru aceste informații și își dă consimțământul în numele copilului.
- Dacă crezi că un copil a creat un cont de Sincronizare în cloud, contactează-ne și îl vom șterge.

## 14. Securitate

Îți protejăm datele cu măsuri tehnice și organizatorice adecvate sensibilității lor, printre care:
- criptare în tranzit (TLS) și în repaus;
- reguli pe server care permit fiecărui cont să acceseze numai propriile date;
- verificarea faptului că cererile provin de la Aplicația autentică;
- acces administrativ restricționat, protejat cu autentificare în doi pași și înregistrat;
- minimizarea datelor (de exemplu, datele de localizare nu sunt niciodată sincronizate);
- teste automate ale regulilor noastre de securitate.

Niciun sistem nu este complet sigur. Dacă un incident de securitate îți afectează datele cu caracter personal, vom notifica autoritățile competente și pe tine, când și așa cum cere legea (de exemplu, în 72 de ore către autoritatea de supraveghere conform GDPR).

## 15. Transferuri internaționale

Ne aflăm în Brazilia, iar furnizorii noștri pot prelucra date în alte țări. Datele Sincronizării în cloud sunt stocate în Uniunea Europeană. Când datele cu caracter personal sunt transferate internațional, ne bazăm pe garanții adecvate, cum ar fi clauzele contractuale standard ale Comisiei Europene, cadrul de confidențialitate a datelor UE-SUA, acolo unde se aplică, și mecanismele prevăzute la art. 33 din LGPD, așa cum le oferă Google în condițiile sale de prelucrare a datelor.

## 16. Modificări ale acestei politici

Te vom anunța în Aplicație despre modificările importante înainte ca acestea să intre în vigoare. Dacă o modificare afectează modul în care prelucrăm datele Sincronizării în cloud, îți vom cere din nou consimțământul. Versiunile anterioare rămân disponibile la adresa versiunii în limba engleză urmată de numărul versiunii (de exemplu, https://etcho.github.io/poopify-legal/privacy-policy/1.0/).

Această politică poate fi tradusă în alte limbi. În caz de conflict între o traducere și versiunea în limba engleză, prevalează versiunea în limba engleză, cu excepția cazului în care legea țării tale impune altfel.

## 17. Contact

E-mail: **poopify.dev@gmail.com**

## Istoricul versiunilor

| Versiunea | Data intrării în vigoare | Modificări |
|---|---|---|
| 1.0 | 21 octombrie 2026 | Prima versiune |
