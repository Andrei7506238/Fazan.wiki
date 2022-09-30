# Fazan Cheat fara duplicate
## Prezentare
In acest mod de joc nu sunt permise cuvinte duplicate pe tot parcursul jocului.   
Programul va sterge din dictionar toate cuvintele care au aparut deja cel putin o data. Programul va recomanda jucatorului un cuvant care sa dea dificultati urmatorului adversar (posibilitati minime de continuare a lantului) pe baza cuvantului primit de la adversarul anterior. Programul va verifica daca cuvintele introduse de adversari sunt cuvinte valide.

## Instructiuni mod de joc
- Introdu cuvantul adversarului aflat inaintea ta pentru a sugera un cuvant cu numar cat mai mic de posibilitati de continuare pentru urmatorul jucator.
- Introdu un cuvant cu caracterul ```-``` in fata pentru a il scoate din lista de cuvinte fara a recomanda un cuvant nou (util pentru a sterge cuvintele spuse de alti adversari, dar si pentru eliminarea cuvantului propriu din prima runda in care nu se accepta blocari)
- Pentru a sari peste etapa de verificare daca un cuvant e valid introdu ```*``` in spatele cuvantului. Acest mod va procesa cuvantul fortat si va recomanda un cuvant nou, chiar daca cuvantul curent nu e unul considerat valid.
- Introdu cuvantul ```0``` pentru a opri jocul

___
# Fazan Cheat (se accepta duplicate)
## Prezentare
In acest mod de joc un cuvant poate fi folosi de oricate ori.   
Programul va recomanda jucatorului un cuvant care sa dea dificultati urmatorului adversar (posibilitati minime de continuare a lantului) pe baza cuvantului primit de la adversarul anterior. Programul va verifica daca cuvintele introduse de adversari sunt cuvinte valide in mod implicit. Programul nu va sterge cuvintele folosite din dictionar

## Instructiuni mod de joc
- Introdu cuvantul adversarului aflat inaintea ta pentru a sugera un cuvant cu numar cat mai mic de posibilitati de continuare pentru urmatorul jucator.
- In mod implicit se va verifica daca cuvantul adversarului exista si va afisa un mesaj in cazul in care acesta nu se afla in lista. Pentru a anula acest lucru adauga * dupa cuvant, fortand procesarea si recomandarea unui cuvant nou pentru urmatorul adversar.
- Introdu cuvantul ```0``` pentru a opri jocul

___
# Detalii implementare
Programul cauta cuvantul cu cele mai putine posibilitati de continuare care incepe cu prefixul oponentului anterior, strategie Greedy.
Aceasta problema functioneaza extrem de bine (existand un numar surprinzator de cuvinte care pot fi folosite pentru blocare in limba romana), majoritatea cuvintelor recomandate de program fiind cuvinte care blocheaza imediat adversarul urmator.   
Datorita acestui fapt am decis sa renunt la ideea de a implementa un algoritm minimax pentru aceasta problema.