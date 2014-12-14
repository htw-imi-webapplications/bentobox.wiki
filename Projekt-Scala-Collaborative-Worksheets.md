Sprint 1:
========
1. Sample Projekt erstellen und in Repository packen (2 SP) (completed) - Als Entwickler möchte ich ein IntelliJ Play Framework Projekt haben, welches auf GitHub gehostet und versioniert wird.

2. Codecoveraege reporten (3 SP) (completed) - Als Entwickler möchte ich die Codecoverage (Testabdeckung) reported bekommen, wenn ich eine neue Version in GitHub pushe

3. Projekt auf den Server deployen (13 SP) (completed) - Als Entwickler möchte ich, dass Codeänderungen die in GitHub gepushed werden über Travis direkt gebaut werden und nach erfolgreicher Durchführung der Tests auf Digital Ocean deployed werden. Die Code coverage soll über das Scoverage SBT Plugin dokumentiert und historisiert werden.

Sprint 2:
========
1. Texteditor einbinden (8 SP) (completed) - As a user I would like to have a proper texteditor for codeediting with
  Syntax highlighting.

2. Scala Text im Backend compilen (5 SP) (completed) - Ich als Entwickler möchte einen Überblick darüber gewinnen wie Scala im Backend kompiliert werden könnte.

3. Synchronität und Reihenfolge der Messages gewährleisten (8 SP) (not completed)
  Ich als User möchte, dass meine Eingaben an alle anderen User gesendet werden,
  die mit mir an einem Dokument arbeiten. Umgekehrt möchte ich auch ihre
  Eingaben erhalten und der Texteditor soll unseren Text automatisch
  synchronisieren.

Sprint 3:
========
1. Synchronität und Reihenfolge der Messages gewährleisten (8 SP) (progress) - Ich als User möchte, dass meine Eingaben an alle anderen User gesendet werden, die mit mir an einem Dokument arbeiten. Umgekehrt möchte ich auch ihre Eingaben erhalten und der Texteditor soll unseren Text automatisch synchronisieren.
2. Collaborative Texteditor (13 SP) (progress) - Ich als User möchte einen Texteditor auf einer Webseite mit Syntaxhighlighting für Scala, Errorhighlighting und mehreren Cursorn (gekennzeichnet) für andere Nutzer, die mit mir an dem Dokument arbeiten. Wünschenswert wären zusätzliche Texteditorfeatures wie "Redo"

Backlog:
=======
1. Synced Cursors in Editor (8 SP) - As a user I want to see the cursor of everyone else who is in the same worksheet. The cursors should be synced near realtime.
2. Persistenz (8 SP) - As a user I want to store and retrieve worksheets that I have created.
3. Doodle like auth system (8 SP) - As a user I want to be able to use the plattform without registering. Each worksheet shall have a secret generated link for inviting other collaborators and one link for admin actions.
4. Landing Page (5 SP) - As a user I want a nice landing page, that tells me what this page offers and how I can use it.
5. GitHub OAuth (5 SP) - As a user i want to sign up with my github account credentials. (5 SP)
6. Smart Renaming (20 SP) - As a user I want to be able to rename variables by tracking down and correcting the affected code references automatically
7. Smart Autocomplete (20 SP) - As a user I want to have an advanced completion with suggestions considering expected types and variables in current scope (like in IntelliJ)