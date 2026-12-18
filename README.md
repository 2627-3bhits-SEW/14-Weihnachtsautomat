# 🎄 Drei Geschenke und dann?

Vor der Weihnachtsfeier stehen alle vor dem Automaten. Die ersten drei bekommen Schokolade. Was passiert beim vierten Versuch?

1. **5 min** – Klone dein Repo, starte `python automat.py` mit Python ab 3.10 und drücke viermal 1, jeweils mit Enter. Beende mit 0.
2. **20 min** – Öffne Issue 01, ergänze die Funktion und teste sie. Nutze vor dem Commit `git add automat.py`.
3. **20 min** – Bearbeite für Issue 02 die Mermaid-Blöcke und die Begründungen hier in der README.md. Nutze vor dem Commit `git add README.md`.
4. **5 min** – Verwende für jeden Commit den Befehl aus dem jeweiligen Issue. Prüfe mit `git status`, pushe mit `git push` und kontrolliere das Ergebnis auf GitHub.

## Klasse – welche Daten und Methoden gehören zusammen?

```mermaid
classDiagram
    class Geschenk {
        +str name
    }
    class Weihnachtsautomat {
        +List~Geschenk~ geschenke
        +Zustand zustand
        +ausgeben() Geschenk
        +nachfuellen() bool
    }
    class Zustand {
        <<enumeration>>
        BEREIT
        AUSGABE
        LEER
    }
    Weihnachtsautomat "0..1" --> "0..3" Geschenk : verwaltet
    Weihnachtsautomat --> Zustand : verwendet
```

Bei leerem Vorrat liefert `ausgeben()` den Wert `None`. Die Konsole ist eine Funktion.

**Begründung** – Der Weihnachtsautomat verwaltet die Geschenke, deshalb gehört die Methode `nachfuellen()` zu dieser Klasse. Die Methode `ausgeben()` bleibt gleich.

## Sequenz – wer ruft wen auf?

```mermaid
sequenceDiagram
    actor B as Benutzer
    participant K as Konsole (main)
    participant A as Weihnachtsautomat
    B->>K: Taste 1
    K->>A: ausgeben()
    alt Vorrat leer
        A-->>K: None
        K-->>B: Leider leer!
    else Vorrat vorhanden
        A-->>K: Geschenk
        K-->>B: Name des Geschenks
    end
    B->>K: Taste 2
    K->>A: nachfuellen()
    alt Vorrat leer
        A-->>K: True
        K-->>B: Drei Geschenke nachgefüllt.
    else Vorrat vorhanden
        A-->>K: False
        K-->>B: Nachfüllen abgelehnt. Es sind noch Geschenke da.
    end
```

**Begründung** – Bei Taste 2 erkennt die Konsole anhand von `True` oder `False`, welche Meldung sie anzeigen soll. Die Ausgabe mit Taste 1 bleibt gleich.

## Zustand – wie reagiert der Automat auf ein Ereignis?

```mermaid
stateDiagram-v2
    [*] --> BEREIT
    BEREIT --> AUSGABE : ausgeben()
    AUSGABE --> BEREIT : Entnahme beendet [Vorrat > 0]
    AUSGABE --> LEER : Entnahme beendet [Vorrat == 0]
    LEER --> LEER : ausgeben() / None
    LEER --> BEREIT : nachfuellen() / 3 Geschenke, True
    BEREIT --> BEREIT : nachfuellen() / Vorrat unverändert, False
```

AUSGABE dauert nur während des Methodenaufrufs. Die nächste Eingabe ist erst danach möglich.

**Begründung** – Das Nachfüllen braucht keinen eigenen Zustand, da der Automat direkt von LEER zu BEREIT wechselt. Sind noch Geschenke vorhanden, bleiben Zustand und Vorrat gleich.