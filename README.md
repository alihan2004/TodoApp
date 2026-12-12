# TodoApp – Einfache Aufgabenverwaltung im Überblick

Eine einfache Aufgabenverwaltung (Übung 4, Software Engineering WS 2026/27, JKU Linz).
Die Aufgaben werden in der Datei `todo.txt` gespeichert.

## Prioritäten
Jede Aufgabe hat eine Priorität: `[hoch]`, `[mittel]` oder `[niedrig]`.
Die Liste ist nach Priorität sortiert.

---

# Übung 4 – Antworten auf die Fragen

## Szenario 1: Ein neues Projekt erstellen
**Unterschied Working Directory, Staging Area und Repository?**
Das *Working Directory* ist der Projektordner mit den Dateien, die ich gerade bearbeite. Die *Staging Area* (Index) ist ein Zwischenbereich, in dem ich mit `git add` festlege, welche Änderungen in den nächsten Commit kommen. Das *Repository* (Ordner `.git`) speichert alle Commits, also die gesamte Versionsgeschichte, dauerhaft.

**Warum müssen Dateien vor einem Commit mit `git add` vorgemerkt werden?**
So kann ich genau auswählen, was in einen Commit kommt. Ich muss nicht alle Änderungen auf einmal committen, sondern kann zusammengehörige Änderungen zu einem sauberen, logischen Commit bündeln und unfertige oder unpassende Änderungen weglassen.

**Welche Informationen werden in einem Commit gespeichert?**
Ein Snapshot aller versionierten Dateien (als Tree), die Commit-Nachricht, Autor und Committer mit Name, E-Mail und Zeitstempel, ein Verweis auf den oder die Eltern-Commits und eine eindeutige SHA-1-Prüfsumme (Hash), die den Commit identifiziert.

## Szenario 2: Änderungen nachvollziehen
**Was zeigt `git diff` an?**
Die zeilenweisen Unterschiede zwischen Working Directory und Staging Area, also Änderungen, die noch nicht mit `git add` vorgemerkt sind (`+` = hinzugefügt, `-` = entfernt).

**Worin unterscheiden sich `git diff` und `git diff --staged`?**
`git diff` vergleicht Working Directory mit der Staging Area (ungestagte Änderungen). `git diff --staged` vergleicht die Staging Area mit dem letzten Commit, zeigt also genau das, was beim nächsten `git commit` gespeichert wird.

**Warum sind aussagekräftige Commit-Nachrichten wichtig?**
Sie machen die Historie verständlich: Man sieht später schnell, was und warum etwas geändert wurde. Das hilft beim Suchen von Fehlern, bei Reviews, beim gezielten Rückgängigmachen (z. B. mit `git revert`) und wenn andere im Team mitarbeiten.

## Szenario 3: Einen Fehler rückgängig machen
**Unterschied zwischen `git restore` und `git restore --staged`?**
`git restore <datei>` setzt die Datei im Working Directory auf den Stand der Staging Area bzw. des letzten Commits zurück, die lokalen Änderungen werden verworfen. `git restore --staged <datei>` nimmt die Datei nur aus der Staging Area heraus, die Änderungen in der Datei selbst bleiben erhalten.

**Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?**
Alle noch nicht committeten (und nicht gestagten) Änderungen an dieser Datei im Working Directory. Sie sind nicht in Git gespeichert und lassen sich daher nicht wiederherstellen. Committete Stände gehen nicht verloren.

## Szenario 4: Ein neues Feature entwickeln (Branching)
**Warum verwendet man Branches?**
Um parallel an verschiedenen Dingen (Features, Bugfixes, Experimente) zu arbeiten, ohne die stabile Hauptversion zu verändern. Ein Branch ist nur ein beweglicher Zeiger auf einen Commit und daher sehr leichtgewichtig.

**Was passiert mit den Dateien beim Wechsel zwischen Branches?**
Git ersetzt den Inhalt des Working Directory durch den Stand des letzten Commits des Ziel-Branches. Dateien werden also geändert, hinzugefügt oder entfernt. Nicht committete Änderungen werden mitgenommen, solange sie nicht mit dem Ziel-Branch kollidieren, sonst verweigert Git den Wechsel.

**Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?**
Der Hauptbranch bleibt stabil und lauffähig, Features können isoliert entwickelt und getestet werden, mehrere Personen arbeiten parallel ohne sich zu stören, Änderungen lassen sich vor dem Merge reviewen und ein misslungenes Feature kann man einfach verwerfen.

## Szenario 5: Das neue Feature integrieren (Merge)
**Was passiert bei einem Merge?**
Git führt die Änderungen eines Branches in den aktuellen Branch zusammen. Dazu sucht es den gemeinsamen Vorfahren (Merge-Base) und kombiniert die Änderungen beider Seiten. Haben sich beide Branches weiterentwickelt, entsteht ein Merge-Commit mit zwei Eltern.

**Was versteht man unter einem Fast-Forward-Merge?**
Wenn der Ziel-Branch (hier `main`) seit der Abzweigung keine neuen Commits hat, muss nichts kombiniert werden. Git schiebt den Zeiger von `main` einfach auf den letzten Commit des Feature-Branches vor. Es entsteht kein Merge-Commit, die Historie bleibt linear. (In Szenario 5 war das so.)

**Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**
Alle seine Commits sind jetzt im Ziel-Branch enthalten, es geht also nichts verloren. Gelöscht wird nur der Zeiger (Name). Das hält die Branch-Liste übersichtlich. `git branch -d` verweigert das Löschen, wenn der Branch noch nicht gemergt ist.

## Szenario 6: Einen Merge-Konflikt lösen
**Wann entsteht ein Merge-Konflikt?**
Wenn beide Branches seit dem gemeinsamen Vorfahren dieselbe Stelle (dieselben Zeilen) einer Datei unterschiedlich geändert haben, oder eine Seite eine Datei löscht und die andere sie ändert. Git kann dann nicht automatisch entscheiden, welche Version richtig ist.

**Wie kennzeichnet Git widersprüchliche Änderungen?**
Mit Konfliktmarkern direkt in der Datei:
```
<<<<<<< HEAD
Version des aktuellen Branches (main)
=======
Version des zu mergenden Branches (feature-layout)
>>>>>>> feature-layout
```
`git status` listet die Datei außerdem als „both modified“ (Unmerged paths).

**Wie kann ein Merge-Konflikt aufgelöst werden?**
Datei öffnen, die gewünschte Endversion herstellen (eine Seite wählen oder beide kombinieren), Konfliktmarker entfernen, Datei mit `git add` als gelöst markieren und den Merge mit `git commit` abschließen. Alternativ kann man mit `git merge --abort` abbrechen oder ein Merge-Tool/die IDE verwenden.

## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren
**Wie funktioniert `git revert`?**
`git revert <commit>` berechnet die umgekehrten Änderungen des angegebenen Commits (hinzugefügte Zeilen werden entfernt und umgekehrt) und speichert sie als neuen Commit.

**Warum wird beim Revert ein neuer Commit erzeugt?**
Damit die bestehende Historie nicht verändert wird. Der fehlerhafte Commit bleibt nachvollziehbar sichtbar, und die Korrektur ist selbst dokumentiert. Das ist wichtig, wenn Commits schon geteilt (gepusht) wurden, weil andere sonst eine abweichende Historie hätten.

**Unterschied zwischen `git revert` und `git reset`?**
`git revert` fügt einen neuen, rückgängig machenden Commit hinzu, die Historie bleibt erhalten (sicher bei geteilten Branches). `git reset` setzt den Branch-Zeiger auf einen früheren Commit zurück, spätere Commits verschwinden aus der Historie (mit `--hard` auch die Änderungen im Working Directory). Das schreibt die Historie um und sollte nur bei lokalen, noch nicht gepushten Commits verwendet werden.

## Szenario 8: Änderungen vorübergehend sichern (Stashing)
**Wozu dient `git stash`?**
Es speichert unfertige Änderungen (Working Directory und Staging Area) in einem Zwischenspeicher (Stack) und stellt einen sauberen Arbeitsstand her, ohne dass ein Commit nötig ist.

**Wann ist Stashing sinnvoll?**
Wenn man kurzfristig den Branch wechseln muss (z. B. für einen dringenden Bugfix), aktuelle Änderungen aber noch nicht committen will, oder bevor man `git pull` ausführt und lokale Änderungen im Weg sind.

**Unterschied zwischen `git stash apply` und `git stash pop`?**
Beide spielen die gesicherten Änderungen wieder ein. `apply` lässt den Eintrag im Stash bestehen (kann z. B. auf mehrere Branches angewendet werden). `pop` entfernt den Eintrag nach erfolgreichem Anwenden aus dem Stash (bei einem Konflikt bleibt er erhalten).

## Szenario 9: Mit einem Remote-Repository arbeiten
**Unterschied zwischen lokalem und Remote-Repository?**
Das lokale Repository liegt auf dem eigenen Rechner, dort wird gearbeitet und committet, auch offline. Ein Remote-Repository liegt auf einem Server (z. B. GitHub/GitLab) und dient zum Teilen, Sichern und Synchronisieren mit anderen. Abgeglichen wird nur explizit mit push/fetch/pull.

**Worin unterscheiden sich `git fetch` und `git pull`?**
`git fetch` lädt neue Commits vom Remote nur herunter und aktualisiert die Remote-Tracking-Branches (z. B. `origin/main`), der eigene Branch und die Dateien bleiben unverändert. `git pull` = `git fetch` + anschließendes `git merge` (bzw. rebase) in den aktuellen Branch.

**Was passiert bei `git push`?**
Die lokalen Commits, die am Remote noch fehlen, werden hochgeladen und der Branch am Server auf den neuen Stand gesetzt. Hat der Remote Commits, die lokal fehlen, wird der Push abgelehnt; man muss zuerst pullen.

## Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)
**Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
Jeder hat einen eigenen Klon des Repositories und arbeitet auf eigenen Feature-Branches. Über ein gemeinsames Remote werden Branches gepusht, per Pull Request integriert und regelmäßig mit `git pull` synchronisiert. Git führt Änderungen an verschiedenen Stellen automatisch zusammen, nur Konflikte müssen manuell gelöst werden.

**Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
Sie sind eine Anfrage, einen Branch in einen anderen (meist `main`) zu integrieren. Sie ermöglichen Code-Review, Diskussion und Kommentare, automatische Tests (CI) vor dem Merge und dokumentieren, warum eine Änderung übernommen wurde.

**Warum sollte der Hauptbranch möglichst stabil bleiben?**
`main` ist die Basis für alle neuen Branches und meist die Version, die ausgeliefert wird. Ist er kaputt, sind alle Entwickler und das Release betroffen. Deshalb kommen nur getestete und reviewte Änderungen über Pull Requests hinein.
- [niedrig] Pflanzen gießen
## Hinweise zur Commit-Historie
- Szenario 3 hat keinen eigenen Commit, da `git restore` nur das Working Directory bzw. die Staging Area zurücksetzt.
- Szenario 5 war ein Fast-Forward-Merge, daher gibt es keinen Merge-Commit (die S4-Commits liegen direkt auf main).
- Die zwei Commits "Update README.md" sind die Änderungen über die Weboberfläche aus Szenario 9.
- Szenario 10 wurde mit zwei lokalen Klonen (Entwickler A und B) und zwei Pull Requests (#1, #2) durchgeführt.
