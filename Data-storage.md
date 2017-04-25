![](https://github.com/andraspiridon/DilyProjectFinal/blob/master/frontend/style/images/Captur%C4%83.PNG)

Specificatii
Conform diagramei de mai mai sus  utilizatorul va putea face o serie de actiuni precum: creare cont, logare, cautare prieteni, adaugare amintiri, adaugare comentarii etc.

Tabela User
Este necesara pentru a pastra o evidenta riguroasa asupra utilizatorilor deoarece accesul la aplicatie poate fi factu doar in baza unui cont de utilizator si a unei parole. 
Aceasta tabela contine si alte date despre utilizator cum ar fi : numele, prenumele , emailul, data nasterii. 


Tabela Friend
Aceasta tabela retine relatiile dintre  toti utilizatorii aplicatiei. 


Tabela Notification
Pentru ca dorim ca utilizatorii nostri sa aiba acces cu usurinta la noutatile din cadrul profilului personal dar si al prietenilor, vom retine in tabela Notification toate textele noficarilor, cui ii sunt adresate si cand au fost create.


Tabela Memory
A fost creata pentru a stoca in mod independent fiecare amintire. O amintire poate fi orice eveniment pe care utilizatorul il considera important (nunta, botez etc). O amintire va avea un titlu, o descriere, data si locatie dar poate avea de asemenea si elemente Media (poze si filmulete). 


Tabela Timeline
Aceasta tabela va stoca perechi de forma userid si memoryid si va fi folosita pentru a identifica carui utilizator ii corespunde o amintire si invers. 


Tabela Media
Va retine elemente de tip imagine sau video precum si id-ul amintirii din care face parte. Aceasta tabela a fost creata deoarce o amintire poate contine mai multe elemente media , fie ele imagini sau video. Elementele media nu au fost retinute direct in tabela memory tocmai datorita faptului ca o amintire paote contine mai multe elemente de acest tip.


Tabela Comment
Datorita faptului ca dorim sa oferim utilizatorului o experienta cat mai placuta, acestia au posibilitatea de a adauga comentarii la amintirea altor utilizatori. Acestea sunt retinute in tabela comments alaturi de alte detalii cum ar fi data si id-ul utilizatorului care a postat comentariul. 


Tabela Tag si Tabela Tag_Memory
In cadrul acestei aplicatii utilizatorii vor putea eticheta fiecare amintire cu mai multe etichete numite tag-uri. Tabela Tag_Memory va retine toate amintirile si tagurile asociate lor. A fost nevoie de aceasta tabela deoarece o amintire poate avea asociate mai multe taguri, dar si un tag poate fi asociat mai multor amintiri. Tabela Tag va retine pentru fiecare tag numele sau, si un id unic. 

