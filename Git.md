Mit `git status` kann der aktuelle lokale Zustand abgefragt werden. Wie zum Beispiel der aktuelle Branch, ob sich der lokale und remote Branch unterscheiden oder auch modifizerte Dateien. Bei Problemen im Zweifel erstmal diesen Befehl ausführen, da dieser häufig relevante Informationen zur Problemlösung liefert.
```
$ git status
On branch dev
Your branch is up to date with 'origin/dev'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   src/main/java/com/iu/kmi/entities/Adresse.java
```

Mit `git log` kann die lokale Commit-History für den aktuellen Branch angezeigt werden.
```
$ git log

commit 275e7fd9802648a441dcd972e0441cfd5f1303ce (HEAD -> dev, origin/dev)
Merge: 4855d95 fee18b0
Author: Theo <44607336+h0rzn@users.noreply.github.com>
Date:   Fri Jun 7 12:59:07 2024 +0200

    Merge pull request #19 from IU-Softwareengineering/class_Lagerbestand
    
    Class Lagerbestand & LagerbestandTest

commit 4855d958a8c80ea1d660c908cdd126d7968896d5
Merge: c7312aa edd5a67
Author: Theo <44607336+h0rzn@users.noreply.github.com>
Date:   Fri Jun 7 12:58:39 2024 +0200

    Merge pull request #18 from IU-Softwareengineering/Debitor-Klasse
    
    initial Debitor and DebitorTest class

...
```

# Workflow
Wenn ihr einen neuen Feature-Branch anlegt ist es sinnvoll diesen von einem aktuellen `dev` abzuleiten (`git pull` im `dev`).

1. Branch anlegen: `git checkout -b <branch-name>`
2. Änderungen führen: `git add <file>`
3. geführte Änderungen committen: `git commit -m <commit-message>`
4. 2 & 3 je nach Bedarf wiederholen
5. lokale Commits ins Repository pushen: `git push`
	- wenn der Branch noch nicht auf dem Remote ist, schlägt git einen `push`-Befehl vor, welcher dann einfach kopiert und ausgeführt werden kann 
## Feature-Branch mit `dev` synchronisieren
```
git checkout dev
git pull
git checkout <dein-branch>
git merge dev
```
Sollten Merge-Konflikte auftreten, müssen diese gelöst werden und diese Datein dann mit `git add` wieder hinzugefügt werden (`git status` ist hier hilfreich).


# Hilfreiche Resourcen
- [git-scm.com](https://git-scm.com/doc)
- [github.com](https://docs.github.com/en)