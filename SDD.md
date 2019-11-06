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

**4.5 Descrierea bazei de date**

Baza noastra de date este stocata in [RealTime DataBase](https://console.firebase.google.com/project/testproject-38d88/database/testproject-38d88/data), deoarece este o soluție eficientă, cu latență scăzută, pentru aplicațiile mobile care necesită sincronizarea datelor între clienți în timp real.

Structura este asemanatoare unui JSON tree.

**4.5.1 Diagrama schemei bazei de date**

![Screenshot from 2019-11-06 12-58-40](https://user-images.githubusercontent.com/48839945/68297266-2ba11b00-009f-11ea-8f9a-c9c97a2ea895.png)


**4.5.2 Descrierea tabelelor**

![Screenshot from 2019-11-05 20-36-48](https://user-images.githubusercontent.com/48839945/68235581-2c3ca180-000c-11ea-85d5-aa9b32495a19.png)

_"ADMIN"_ - loggedIn : "true", dupa ce utilizatorul admin s-a logat; daca altcineva doreste sa se logheze cu aceste credentiale, va primi eroare; se face "false" cand organizatorul apasa "Log Out".

![Screenshot from 2019-11-05 20-40-41](https://user-images.githubusercontent.com/48839945/68235798-8b9ab180-000c-11ea-934d-f7512fc73ce5.png)

_"JUDGES"_ - in functie de "nrOfJudges" se genereaza linii in tabelul JUDGES cu id-urile "jurryX", unde X de la 1 la nrOfJudges; loggedIn : "true", dupa ce juratul s-a logat altul nu mai poate fi logat consecutiv, se face "false" dupa ce juratul da "submit"; voted: "true" cand a votat toti participantii disponibili. 

![Screenshot from 2019-11-05 20-45-47](https://user-images.githubusercontent.com/48839945/68236133-44f98700-000d-11ea-8baa-e47108a047e6.png)

_"criteria"_ - toate criteriile pentru formularul de votare; in fereastra "Set Up Contest" se aleg si ponderile pentru aceste criterii si sunt salvate apoi in baza de date in campul "pondere".

![Screenshot from 2019-11-06 12-49-42](https://user-images.githubusercontent.com/48839945/68292157-efb48880-0093-11ea-9b58-ce337ad21d98.png)
![Screenshot from 2019-11-06 12-52-16](https://user-images.githubusercontent.com/48839945/68292327-4d48d500-0094-11ea-8bee-a8437b707497.png)


_"participants"_ - se impart participantii pe serii; in fiecare serie este un numar aprox. egal de participanti

Pentru fiecare participant setam:

disqualified - daca administratorul l-a descalificat pe concurent sau nu (caz in care juratul nu il va mai putea vota)

lastRounds_points - punctele din runda precendenta

name

outOfCompetition - daca participantul nu a promovat

thisRound_juriesThatVoted - cati jurati au votat un concurent

thisRound_number - runda curenta

thisRound_results - rezultatele pentru runda curenta in functie de categorii

thisRounds_points - suma punctelor de mai sus

Atunci cand toti juratii sunt logati, se poate porni concursul "Start Contest"; atunci cand toti juratii au votat, se poate opri concursul "Stop Contest".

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

![Untitled Diagram(3)](https://user-images.githubusercontent.com/48839945/68246889-644edf00-0022-11ea-9f65-8ea60f2f1f6c.png)



**6. Modelul interfeței cu utilizatorul**
    
**6.1 Succesiunea interfețelor**

In cadrul componentei front-end,  ferestrele aplicatiei sunt afisate respectand un flux stabilit.
Acest flux este descris in figura de mai jos.

![Untitled Diagram(2)](https://user-images.githubusercontent.com/48839945/68242453-39ac5880-0019-11ea-8a38-962bc10794ec.png)



**6.2 Ferestrele aplicației**

**6.2.1 Fereastra principala (Main)**

Din fereastra principala, aplicatia poate fifolosita de utilizatorii neînregistrați pentru a 
vizualiza leader-boardul (Leader board) împărțit pe runde (numarul de runde setat de catre admin). 

De asemenea cei care detin un cont in aplicatie (admin sau jury) se pot log (Log In).

![74634679_2338944242902006_3850617203690831872_n](https://user-images.githubusercontent.com/48839945/68154575-71030280-ff50-11e9-821e-66830a80f010.jpg)

**6.2.1.1 Fereastra de log-in (Auth)**

Din aceasta fereastra se pot conecta doua tipuri de utilizatori:
* admin: cu credentialele “admin/adminmps”
* jurat: cu credentialele “jury1/jury1mps” etc. in functie de numarul de jurati setati de admin in fereastra “Set Up Jury”.

![73388537_2474028722875416_1349589319811072000_n](https://user-images.githubusercontent.com/48839945/68154614-90019480-ff50-11e9-8138-698e1f1981af.jpg)

**6.2.1.2 Fereastra de Leader Board (LeaderBoard)**

In aceasta fereastra poate avea acces orice utilizator, nu neaparat logat.
In functie de numarul de runde setat de administrator, vor fi generate atatea liste:

![75264796_2578702008880711_5365468635894644736_n](https://user-images.githubusercontent.com/48839945/68291110-d0b4f700-0091-11ea-82cd-3da5a899d885.jpg)


**6.2.1.1.1 Fereastra pentru admin (AdminMenu)**

In aceasta pagina are acces doar organizatorul concursului.
Aici se afla toate setarile necesare bunei organizari ale concursului: inscriere participanti, setare numar de jurati, setare tip de concurs, setare numar de serii, setare ponderi categorii, start concurs (atunci cand toti juratii sunt logati), stop concurs (dupa ce toti juratii au votat) si vizualizarea tuturor participantilor dupa inscriere.

De asemenea doar un cont de administrator poate fi conectat. Daca se doreste conectarea de pe un alt dispozitiv, trebuie ca cel conectat in acel moment sa se delogheze.

![72657098_951409658579441_1666324857035423744_n](https://user-images.githubusercontent.com/48839945/68290063-fa6d1e80-008f-11ea-8c18-b42842c564d1.jpg)


**6.2.1.1.1.1 Fereastra pentru setare număr jurați (Jury)**

Aici organizatorul poate seta numarul de jurati din acest concurs.

De asemenea, dupa ce setat un numar, in baza de date se genereaza tot atatea intrari (conturi de jurat).

De exemplu, daca numarul setat este “2” conturile de jurat vor fi: jury1, jury2.

Daca nu se seteaza niciun numar, se va considera “0”, adica niciun jurat nu se va putea loga/vota.

![73422540_438604606859370_6273604024268750848_n](https://user-images.githubusercontent.com/48839945/68154728-d820b700-ff50-11e9-8b14-be0be91d8847.jpg)

**6.2.1.1.1.2 Fereastra pentru setare concurs(ContestSetUp)**

Aici sunt afisate numarul de runde: in functie de numarul de participanti inscrisi in concurs.

Se alege tipul de concurs si numarul de serii in care acestia vor intra in concurs in cursul unei runde.

Tot in aceasta fereastra se pot seta ponderile pentru criteriile de evaluare in cadrul acestui concurs: 0 - nu se ia in considerare la votare.

![74237641_465034857463517_6259320943022178304_n](https://user-images.githubusercontent.com/48839945/68290155-212b5500-0090-11ea-97c0-9713dad5b8c0.jpg)


**6.2.1.1.1.3 Fereastra pentru setare numar participanti și numele lor (Contestants)**

Se seteaza numarul de participanti din cadrul acestui concurs si numele fiecaruia.

![75534832_786764931752731_6144823939613851648_n](https://user-images.githubusercontent.com/48839945/68289970-d1e52480-008f-11ea-8406-7ebc927632a9.jpg)

**6.2.1.1.1.4 Fereastra pentru vizualizarea participantilor**

Aici admin-ul poate descalifica concurenti si de asemenea poate vedea lista participantilor.

![74417327_554485751977324_5092059246988623872_n](https://user-images.githubusercontent.com/48839945/68290726-19b87b80-0091-11ea-9e1f-756b00463acd.png)


**6.2.1.1.2 Fereastra pentru jurat - lista participantilor inscrisi (Grading)**

In aceasta fereastra au acces doar juratii inregistrati (un numar fix de jurati setat de catre administrator). Se pot loga doar juratii care nu sunt conectati simultan. 

Inainte ca juratul sa voteze, toti concurentii sunt colorati cu mov.

Dupa ce juratul si-a exprimat votul, numele devine verde.

Participantii descalificati sunt gri.

Dupa ce a votat tot participantii disponibili, pentru a se considera punctajele acordate, un jurat trebuie sa apese pe “submit” pentru a retine in baza de date punctajele (doar atunci cand toti a acordat note tutuoror participantilor promovati).

Butonul verde - votat
Butonul gri - descalificat
Butonul mov inchis - promovat, dar nevotat
Butonul mov dechis - nepromovat

![75412070_2447740558880745_7241562160977936384_n](https://user-images.githubusercontent.com/48839945/68154936-5715ef80-ff51-11e9-9654-c99fdb5cf3ac.jpg)


**6.2.1.1.2.1 Fereastra pentru formularul de votare**

In functie de criteriile de votare setate de catre administrator din fereastra "Set Up Contest", juratul acorda note unui participant. Pentru ca votul sa fie luat in considerare, trebuie la final sa apese "Done"

![75439289_2492365454178964_5349044968717549568_n](https://user-images.githubusercontent.com/48839945/68155108-b1af4b80-ff51-11e9-8448-14923deb9f5e.jpg)


**6.2.1.1.2 Fereastra pentru terminarea votului - submit**

Ajuns aici, juratul si-a exprimat votul pentru toti participantii si a fost deconectat.


“Return” inseamna intoarcerea la pagina principala.


![submit](https://user-images.githubusercontent.com/48839945/68148086-fe8c2580-ff43-11e9-8505-50db98b79a97.jpg)

**6.2.1.2.1 Fereastra pentru rundele**


![71522450_417542135849512_7330499809712799744_n](https://user-images.githubusercontent.com/48839945/68297409-863a7700-009f-11ea-844e-adc8fdebf6f5.jpg)


Aici este afisat leader boardul pt fiecare runda.

**7. Elemente de testare**
**7.1 Elemente critice**

Componenta critica a aplicatiei este interactiunea cu back-end-ul, FireBase. Fara server-ul
functional, aplicatia este nefunctionala, deoarece stocarea datelor este facuta de catre
server.

**7.2 Alternative**

Nu am gasit inca o alternativa.


