# Branching
Das Branching-Modell ist eine modifizierte Form vom [Git-Flow-Workflow](https://www.atlassian.com/de/git/tutorials/comparing-workflows/gitflow-workflow). Dieses Modell verzichtet auf `release`. Die Releases werden im `master` und nicht im `release` getaggt und gebuilded.
Nur `hotfix`-Branches werden vom `master` abgezweigt und wieder in diesen gemerged (und später auch in den `dev`).   
Folgende Abbildung veranschaulicht den Workflow:

<img src="https://wac-cdn.atlassian.com/dam/jcr:34c86360-8dea-4be4-92f7-6597d4d5bfae/02%20Feature%20branches.svg?cdnVersion=1746" alt="branching-graph" width="500"/>

Für den Entwickler sind vorrangig seine Feature-Branches (hier grün) relevant. Diese werden **immer** vom `dev` abgezweigt.

# Merge-Requests
## Workflow
1. **Assignee** zuweisen: *Wer ist zuständig?/Wer merged?*
   - selber zuweisen -> selber mergen
   - Git-Admin zuweisen -> dieser merged
2. **Reviewer**: *Wer überprüft den Code?* (mindestens 1 Person)
   - Reviewer ist aus einer anderen Gruppe
   - Bestätigung des Reviewers ist **zwingend notwendig**
5. **Titel**: Kurzer verständlicher Titel (zb: *UI: Speichern-Button gefixt*)
4. **Beschreibung**: *Was wurde geändert?*
5. **Label**: *Welche Gruppe?* und *Welche Art der Änderungen? (Bug, Doku, ...)* 

**Ein MR wird gemerged wenn, ...**
1. Target-Branch `dev` ist
3. obige Bedinungen erfüllt sind
2. Review OK ist


# Netbeans Git-Integration
Eine offizielle und detaillierte Anleitung für die Git-Integration ist [hier (netbeans.apache.org)](https://netbeans.apache.org/tutorial/main/kb/docs/ide/git/) zu finden 