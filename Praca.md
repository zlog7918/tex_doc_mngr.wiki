## Konwencja pracy:
- Zabieramy się za zadania z issues, jeżeli nie ma danego zadania, to dodajemy
- Tworzymy nowy branch o nazwie `tdm_i<id danego issue>`, przykładowo gdyby był stworzony branch dla "Stworzenie wiki" zostałby nazwany `tdm_i26` ponieważ jego id to `#26`
- Można dopisać krótką nazwę do nazwy branch'a tak by był łatwiej rozpoznawalny bez patrzenia na id np. `tdm_i26_wiki`
- Po wybraniu *issue* nad którym będziemy pracować (bierzemy z kolumny "Ready") przenosimy go do "In progress" oraz podłączamy *issue* do uprzednio stworzonego *branch*a
- Gdy wykonamy i sprawdzimy, że dany *issue* został rozwiązany, przenosimy go do "In review"
- By przenieść z "In review" potrzebne jest zaangażowanie innej osoby, która może wprowadzić zmiany, cofnąć do "In progress" lub zaakceptować przenosząc do "To merge"
- W "To merge" osoba, która zajmowała się danym *issue* wykonuje merge i upewnia się, że wszystko działa, po sprawdzeniu przesuwa *issue* do "Done"
- Jeżeli coś nie działa *issue* wraca do "In progress"
- Po przesunięciu do "Done" branch z danym *issue* może po 2 dniach roboczych zostać usunięty

## Priorytety:
- Wybieramy najpierw te *issue*s z największym priorytetem: P0>P1>P2>x
- W "Backlog"u są nadawane priorytety i przypisywane osoby, więc w nim poniższe zasady priorytetów nie obowiązują
- Znaczenie:
  - P0 - ukończenie tego *issue* jest niezbędne, aby pracować nad innymi *issue*s (musi być wykonany jak najszybciej, aby nie opóźniać pracy zespołu)
  - P1 - wysoki priorytet
  - P2 - niski priorytet
  - x - brak ustawionego priorytetu, *issue* jest opcjonalne

## Wersja dokumentu
ver: 1.1