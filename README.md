# Mein Kompass

Digitales Schülercoaching für die Oberstufe in zwei Versionen.

`index.html` ist die Schülerversion: Stärkencheck (40 Aussagen, 10 Bereiche), Stärkenprofil mit persönlicher Mitte und fünf Kompetenzbereichen nach dem BESSI-Modell, optionaler Abgleich mit dem VIA-Stärkentest, siebentägiges Stärkentraining, Fremdblick nach dem Johari-Fenster, Entwicklungsfelder mit lösungsorientierten Fragen, Zielplanung nach WOOP mit Wenn-dann-Plänen, optionaler Interessencheck nach RIASEC, Ergebnisübersicht und Rückblick. Über „Ergebniscode kopieren“ geben Schülerinnen und Schüler ihre Antworten an den Coach weiter.

`coach.html` ist die Coachversion: dieselben Module mit Coachhinweisen in jedem Schritt, erweiterter Auswertung (Antwortmuster, Einzelantworten, uneinheitliche Bereiche), Laden eines Ergebniscodes, Gesprächsleitfaden nach GROW, Auswertungslogik, theoretischer Verankerung der Bereiche und Quellen.

Beide Dateien entstehen aus `quelle/src.html` mit `python3 quelle/build.py .` (im Ordner `quelle` ausführen: `python3 build.py ..`).

Die Apps laufen ohne Server. Antworten werden nicht übertragen. Zwischengespeichert wird nur auf Wunsch im Browser des eigenen Geräts.

Hinweis: Der Bogen ist ein eigenentwickeltes Reflexionsinstrument, kein normierter oder validierter Test.
