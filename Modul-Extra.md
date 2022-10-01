# Modul generare cuvinte care pot fi folosite la blocare
Programul va genera toate cuvinte care pot fi folosite la blocare, sortate alfabetic dupa prefix (si apoi dupa sufix).
Implementare: Se cauta pe fiecare linie din matricea de vectori de cuvinte, pe fiecare linie (dupa fiecare prefix) coloanele (sufixele) pentru care exista cuvinte in dictionar (astfel ne asiguram ce exista cuvinte care incep cu prefixul si sufixul dat) si pentru care valoarea corespunzatoare din vectorul de prefixe este 0. Apoi se returneaza toate cuvintele care indeplinesc aceasta proprietate. 

Aceasta lista poate fi consultata aici: [BAZA](https://github.com/Andrei7506238/Fazan/wiki/Lista-de-cuvinte-care-poate-fi-folosita-pentru-blocare-%5BBAZA%5D) | [FLEX](https://github.com/Andrei7506238/Fazan/wiki/Lista-de-cuvinte-care-poate-fi-folosita-pentru-blocare-%5BFLEX%5D)

# Modul generare cel mai lung lant
Care este cel mai lung lant de cuvinte care se poate obtine intr-un joc de fazan?
Nu se accepta duplicate, singurul cuvant care blocheaza se afla la sfarsit
Programul foloseste un algoritm heuristic, nu se garanteaza ca solutia generata este cea mai lunga.
La fiecare pas se alege unul din cuvintele pentru care sufix garanteaza cele mai multe posibilitati de continuare (se cauta sufixe pentru care avem cuvinte in matrice corespunzatoare prefixului necesar, se alege sufixul pentru care numarul de cuvinte este maxim, dupa care se returneaza primul cuvant din vector), in maniera Greedy.

Desi este posibil ca solutia sa nu fie cea mai lunga, rezultatul generat de acest simplu algoritm este destul de interesant: Lista de cuvinte cu forma flexionara contine 706320 de cuvinte ( dar 30300 dintre acestea sunt cuvinte folosite la blocare si nu pot aparea in interiorul lantului) iar solutia gasita de algoritmul heuristic contine 49047 de cuvinte, ceea ce inseamna ca putem forma un lant cu **cel putin** 6.94% din cuvintele din limba romana intr-un joc de Fazan, fara a ne repeta.

Acest lant poate fi gasit aici: [BAZA](https://github.com/Andrei7506238/Fazan/wiki/Cel-mai-lung-lant-%5BBAZA%5D) | [FLEX](https://github.com/Andrei7506238/Fazan/wiki/Cel-mai-lung-lant-%5BFLEX%5D)