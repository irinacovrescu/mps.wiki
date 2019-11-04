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

**5.1.2 Diagrama de arhitectura**


![Untitled Diagram](https://user-images.githubusercontent.com/48839945/68147253-5c1f7280-ff42-11e9-84b3-1f0679e341bb.png)


**5.2 Descrierea componentelor**

Componenta Front-End contine activități pentru fiecare acțiune/fereastra. Aplicația se axeaza pe interactiunea cu utilizatorul, deoarece toate datele necesare sunt setate de către acesta. Partea de back-end, baza de date doar stocheaza datele necesare pentru autentificare, formularele de grading, leader board etc. care devin disponibile de asemenea in componenta front-end.


**5.3 Restricțiile de implementare**

Modulele aplicației trebuie sa acopere următoarele restricții de implementare:
* Componenta Front-End va fi dezvoltată utilizând limbajul de programare Java.
* Respectarea în scrierea codului a “Android code style guidelines”.
* Interfața grafica va fi implementată folosind Android framework.

**5.4.1 Interacțiunea dintre componente**

![Untitled Diagram(1)](https://user-images.githubusercontent.com/48839945/68147485-ce905280-ff42-11e9-8731-75c62228dc24.png)


**5.4.2 Diagrama claselor**


**6. Modelul interfeței cu utilizatorul **
    
**6.1 Succesiunea interfețelor**

In cadrul componentei front-end,  ferestrele aplicatiei sunt afisate respectand un flux stabilit.
Acest flux este descris in figura de mai jos.


**6.2 Ferestrele aplicației**

**6.2.1 Fereastra principala (Main)**

Din fereastra principala, aplicatia poate fifolosita de utilizatorii neînregistrați pentru a 
vizualiza leader-boardul (Leader board) împărțit pe runde (numarul de runde setat de catre admin). 

De asemenea cei care detin un cont in aplicatie (admin sau jury) se pot log (Log In).


![main](https://user-images.githubusercontent.com/48839945/68147754-74dc5800-ff43-11e9-87c2-332498cd427f.jpg)

**6.2.1.1 Fereastra de log-in (Auth)**

Din aceasta fereastra se pot conecta doua tipuri de utilizatori:
* admin: cu credentialele “admin/adminmps”
* jurat: cu credentialele “jury1/jury1mps” etc. in functie de numarul de jurati setati de admin in fereastra “Set Up Jury”.


![auth](https://user-images.githubusercontent.com/48839945/68147813-8b82af00-ff43-11e9-9cf4-5402451d0cc3.jpg)

**6.2.1.2 Fereastra de Leader Board (LeaderBoard)**

**6.2.1.1.1 Fereastra pentru admin (AdminMenu)**

In aceasta pagina are acces doar organizatorul concursului.
Aici se afla toate setarile necesare bunei organizari ale concursului: inscriere participanti, setare numar de jurati, setare tip de concurs, setare numar de serii, setare ponderi categorii, start concurs (atunci cand toti juratii sunt logati), stop concurs (dupa ce toti juratii au votat) si vizualizarea tuturor participantilor dupa inscriere.

De asemenea doar un cont de administrator poate fi conectat. Daca se doreste conectarea de pe un alt dispozitiv, trebuie ca cel conectat in acel moment sa se delogheze.


![adminmenu](https://user-images.githubusercontent.com/48839945/68147812-8aea1880-ff43-11e9-9d1a-ec260df1141b.jpg)

**6.2.1.1.1.1 Fereastra pentru setare număr jurați (Jury)**

Aici organizatorul poate seta numarul de jurati din acest concurs.

De asemenea, dupa ce setat un numar, in baza de date se genereaza tot atatea intrari (conturi de jurat).

De exemplu, daca numarul setat este “2” conturile de jurat vor fi: jury1, jury2.

Daca nu se seteaza niciun numar, se va considera “0”, adica niciun jurat nu se va putea loga/vota.


![jury](https://user-images.githubusercontent.com/48839945/68147948-c5ec4c00-ff43-11e9-9ac2-ffe995968a64.jpg)

**6.2.1.1.1.2 Fereastra pentru setare concurs(ContestSetUp)**

Aici sunt afisate numarul de runde: in functie de numarul de participanti inscrisi in concurs.

Se alege tipul de concurs si numarul de serii in care acestia vor intra in concurs in cursul unei runde.

Tot in aceasta fereastra se pot seta ponderile pentru criteriile de evaluare in cadrul acestui concurs: 0 - nu se ia in considerare la votare.

![contestsetup](https://user-images.githubusercontent.com/48839945/68147816-8b82af00-ff43-11e9-83ac-5b79a25f297b.jpg)

**6.2.1.1.1.3 Fereastra pentru setare numar participanti și numele lor (Contestants)**

Se seteaza numarul de participanti din cadrul acestui concurs si numele fiecaruia.

![contestants](https://user-images.githubusercontent.com/48839945/68147815-8b82af00-ff43-11e9-93fc-cdebff904486.jpg)

**6.2.1.1.2 Fereastra pentru jurat - lista participantilor inscrisi (Grading)**

In aceasta fereastra au acces doar juratii inregistrati (un numar fix de jurati setat de catre administrator). Se pot loga doar juratii care nu sunt conectati simultan. 

Inainte ca juratul sa voteze, toti concurentii sunt colorati cu mov.

Dupa ce juratul si-a exprimat votul, numele devine verde.

Participantii descalificati sunt gri.

Dupa ce a votat tot participantii disponibili, pentru a se considera punctajele acordate, un jurat trebuie sa apese pe “submit” pentru a retine in baza de date punctajele.

!!!!! pune poza cu ei descalificati/ netrecuti in runda urmatoare


![grading](https://user-images.githubusercontent.com/48839945/68147818-8b82af00-ff43-11e9-8b5e-a8c0fd7ec836.jpg)

**6.2.1.1.2.1 Fereastra pentru formularul de votare**

**6.2.1.1.2 Fereastra pentru terminarea votului - submit**

Ajuns aici, juratul si-a exprimat votul pentru toti participantii si a fost deconectat.


“Return” inseamna intoarcerea la pagina principala.


![submit](https://user-images.githubusercontent.com/48839945/68148086-fe8c2580-ff43-11e9-8505-50db98b79a97.jpg)



