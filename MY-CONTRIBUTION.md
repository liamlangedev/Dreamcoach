# Mein Beitrag zu DreamLabHack

Dies ist ein **Fork** von [tureisD/DreamLabHack](https://github.com/tureisD/DreamLabHack).
Das Projekt ist **Team-Arbeit** und wurde von mehreren Personen mit KI-Unterstützung
(Codex) entwickelt.

## Wichtig zur Ehrlichkeit dieses Forks

Die Commits auf `main` stammen **nicht** von mir. Autoren im Original:

| Autor | Commits |
|---|---|
| Codex `<codex@local.invalid>` | 122 |
| tureisD `<dima24kor@gmail.com>` | 31 |
| Dream Labs `<support@dreamlabs.co>` | 10 |
| Codex `<codex@localhost.invalid>` | 3 |
| wolfeiq | 1 |

Ich habe den Code **nicht allein geschrieben**. Mein Beitrag sind die unten
aufgeführten Branches und Commits, die ich mit Codex als Assistent erstellt habe.
Codex-Commits erscheinen als Autor `codex@*.invalid`, da das Tool so committet.

---

## Meine Branches und Commits

### `codex/teach-task-coach-liam`
Onboarding-, Review- und Offline-Validierungs-Workflow für den Coach.
Erstellt auf Basis von `codex/teach-task-coach`.

Commits in diesem Branch: 38 (24× Codex, 10× Dream Labs, 4× tureisD)

**Meine Commits (`codex@localhost.invalid` — von meiner Maschine):**
- `dd0dd2c` feat(coach): add isolated offline review walkthrough
- `5861fd2` Add simulator pickup evidence, task review and offline validation

**Weitere Commits aus meiner Arbeit auf diesem Branch:**
- `7de454d` Collect scripted grasp examples from the model pilot starting pose
- `0d57248` Add a wrist-visible starting pose for simulated apple pilots
- `551dcfe` Refresh idle Dream connections and keep video rendering outside live inference
- `0f78cf9` Record distinct seeded YAM simulation runs for Coach review

### `codex/stat-eval-implementation`
Standalone-Checkpoint-Evaluation und Validierung.

Commits in diesem Branch: 11 (1× Codex, 10× tureisD)

**Commits:**
- `c679621` Implement standalone checkpoint evaluation and validation (Codex, meine Maschine)
- `c08056c` Sync main integration direction while retaining evaluation assignment
- `a272659` Point project development to standalone statistical evaluation
- `aaf0394` Make statistical evaluation standalone and target main directly
- `c2e2148` Make statistical branch README a focused implementation assignment
- `1cb7501` Merge branch 'codex/local-app' into codex/stat-eval
- `c83c88d` Document statistical evaluation assignment and scaffold engine boundary
- `da16a1a` Allow a custom loopback port for the local development server
- `cad758f` Scaffold local application and shared evaluation contracts
- `46063d6` Establish shared base and staged branch integration workflow
- `37efef3` Set up isolated local evaluation development environment

---

## Nachvollziehbar prüfen

Im Upstream-Repo [tureisD/DreamLabHack](https://github.com/tureisD/DreamLabHack):

```bash
git fetch origin
git log --author="tureisD" --oneline
git log origin/codex/teach-task-coach-liam --oneline
git log origin/codex/stat-eval-implementation --oneline
```

Alle oben genannten Commits sind in `main` des Upstream enthalten.

---

## Warum dieser Fork so aussieht, wie er aussieht

`main` dieses Forks wurde ursprünglich mit umgeschriebenen Autor-Metadaten
angelegt (gleiche Trees, gleiche Commit-Messages, neue SHAs, alle als "Liam Lange").
Das war **kein** Versuch, fremde Arbeit als eigene auszugeben — es sollte nur ein
normaler Fork sein. Es ist aber irreführend, weil es so aussieht, als hätte ich
alle 167 Commits geschrieben.

`main` wird deshalb auf die **unveränderte Upstream-History** zurückgesetzt.
Danach zeigt der Fork wieder die echten Autoren und ist ein normaler Fork.
