# Implementarea solutiei

* La inceputul programului se introduce starea initiala, urmata de numarul starilor finale si ce eticheta au. Dupa, se apeleaza programul verificare automat care returneaza true/false daca acel cuvant este recunoscut de limbajul automatului. 
* In verificareautomat se apeleaza subprogramul automat. Acest subprogram este recursiv, cu parametrii starecurenta si cuvant. Cuvantul este un string care se modifica la fiecare apelare, eliminandu-se prima litera. Starecurenta este nodul in care am ajuns. In v pun valori de 1 si 0 astfel: daca am ajuns intr-o stare finala si nu mai pot avansa si cuvantul este NULL, pun 1, altfel pun 0. 
* La final, subprogramul "automat" se opreste cand a parcurs toate posibilele drumuri din graf. 
* In "verificareautomat" parcurg vectorul v si returnez true daca gasesc macar o valoare de 1 si 0 in caz contrar.