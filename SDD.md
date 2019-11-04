# Documentul de Proiectare a Soluţiei Aplicaţiei Software (Software Design Document)
### Version 1.0
### 6 Noiembrie, 2019

### Jury Duty - Aplicație pentru jurizarea unui concurs de desenat

### Echipa:
* Badeanu Madalina, Developer
* Covrescu Irina, Project Manager
* Cremenescu Raul, Tester
* Ion Daniela, Development Team Lead
* Labusca Teodora, Developer
* Postolache Eric, Developer

**1. Scopul documentului**

Acest document are rolul de a descrie detaliat structura și componentele sistemului software, ale aplicației noastre: Jury Duty - Aplicație pentru jurizarea unui concurs de desenat. Mai mult, documentul faciliteaza intelegerea proiectului, oferind o vedere mai largă de proiectare a acestuia.


**2. Obiective**
    
Obiectivul acestui proiect este realizarea unei aplicații pentru mobil, Android, pentru a facilita jurizarea în cadrul unui concurs de desen. Aplicatia are doua tipuri de conturi: pentru organizator (admin) si pentru jurati.

Organizatorul se logheaza pentru a stabili detaliile concursului (seteaza numarul de jurati, tipul concursului), inscrie participantii si poate porni/opri concursul.
Juratii se autentifica pentru a acorda note participantilor.

De asemenea, se poate vizualiza clasamentul concursului fara a fi nevoie de autentificare.

    
**3. Conţinutul documentului**

Documentul este format din patru secţiuni esenţiale:
* Modelul datelor – prezintă principalele structuri de date folosite, precum şi schema bazei de date
* Modelul arhitectural şi modelul componentelor – prezintă şabloanele arhitecturale folosite, arhitectura sistemului şi descrie componentele arhitecturii
* Modelul interfeţei cu utilizatorul – prezintă interfaţa cu utilizatorul şi succesiunea ferestrelor acesteia
* Elemente de testare – prezintă componentele critice şi alternative de proiectare a acestora.


**4. Modelul datelor**

**4.1 Structuri de date globale**

Pentru partea de notare, fiecare jurat are cate un formular (obiect de tip GradingForm) pentru fiecare participant (obiect de tip Participant) înscris în runda respectivă. Formularul contine mai multe criterii de jurizare (obiecte de tipul Criteria), unde aceștia aleg nota corespunzătoare (obiect de tip Grade).
    
**4.2 Structuri de date de legătură**

Fiecare fereastra din aplicație este tradusă într-o activitate (clasa Activity). Vezi figura (diagrama de clase).

**4.3 Structuri de date temporare**

Nu se utilizează structuri de date temporare cu rol important.

**4.4 Formatul fișierelor utilizate**

Aplicația folosește fișiere .Java ce implementează functionalitatile și .xml ce implementează designul aplicației.


**5. Modelul arhitectural și modelul componentelor**

**5.1 Arhitectura sistemului**

**5.1.1. Sabloane arhitecturale folosite**


Proiectul nostru a fost proiectat după modelul de arhitectural front-end - back-end.

Componenta front-end este o aplicație Android, ce face legatura intre utilizator (admin sau jurat) și back-end. Componenta back-end oferă indirect sprijin serviciilor front-end, aceasta facand diferite operații ale căror rezultat este returnat front-end-ului pentru a fi afișat în diverse ferestre/campuri.

În cadrul aplicației noastre, componenta back-end este reprezentata de baza de date stocata în FireBase (RealTime database), iar cea de front-end este reprezentată de codul Java din spatele aplicației Android.

**5.1.2 Diagrama de arhitectura  **  


![Diagrama de arhitectura](file:///home/irina/Downloads/Untitled%20Diagram.png)


