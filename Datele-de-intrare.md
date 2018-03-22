# Exemplu

11 0 a 0 0 b 0 0 c 1 1 a 1 1 b 2 0 a 2 2 a 3 2 b 3 1 a 3 3 c 4 2 b 2
* prima cifra reprezinta numarul total de muchii ale automatului
* celelalte caractere sunt nodul din stanga, muchia dintre noduri, nodul din dreapta
* exemplu de cuvant: aaab
* Pasul 1: apelez "verificareautomat" care apeleaza "automat". In automat cuvantul este aaab, iar starea curenta este 0. Cuvantul nu este NULL, deci parcurg vectorul de muchii v. Gasesc v[0] care contine 0 a 0 si apelez din nou "automat" cu parametrii 0 si aab.
