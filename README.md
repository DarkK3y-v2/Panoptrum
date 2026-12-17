# Panoptrum

![Work in Progress](https://img.shields.io/badge/Status-Work%20in%20Progress-E3B341?style=for-the-badge)

**Every metric. Every perspective.**

[English](#english) · [Deutsch](#deutsch)

## English

**See what your local LLM is doing and what makes it faster.** Panoptrum gives you a native Windows workspace for monitoring and comparing local inference, plus an Elgato Stream Deck plugin for the readings you want to keep in view.

| | Panoptrum Desktop | Panoptrum Deck |
| --- | --- | --- |
| **Where it runs** | Native Windows app | Standalone plugin for Elgato Stream Deck |
| **Live metrics** | Custom dashboards for token rates, time to first token, context usage, GPU load, VRAM and RAM | Configurable keys with live values, mini charts and two readings on one key |
| **Analysis** | Time-series charts, alerts, CSV-based A/B benchmarks and VRAM planning | Minimum, maximum and average over a selectable time window |
| **At a glance** | Inspect how inference phases and hardware load change together | Show prefill, decode or idle status and dedicate keys to alerts or the watchdog |

### Panoptrum Desktop

Build a dashboard around your workflow. Track how quickly a prompt is processed, how long the first token takes to arrive and how fast the model generates the rest. Put inference and hardware charts side by side to see when a throughput drop coincides with rising memory use or GPU load.

Import your own CSV measurements to compare two configurations at matching input and output lengths. Compare throughput, response latency, run time and memory use with the measurements available. The VRAM planner estimates how much memory a model, its context and concurrent requests will need.

### Panoptrum Deck

Give token rate, GPU temperature or VRAM usage a dedicated key. Mini charts reveal trends, and a single key can show a pair of readings or a minimum, maximum and average. A smart key can show the prefill rate during prompt processing, the decode rate during generation and server status while idle. Dedicated alert and watchdog keys flag conditions such as a lost connection or stalled token generation. Deck runs independently of the Windows app.

### Local inference and project status

Available readings depend on the hardware, inference server and telemetry it exposes. Deck can read data from servers such as llama.cpp, Ollama, LM Studio and Unsloth Studio, depending on the backend. Hardware metrics remain available while inference is idle. Both products observe telemetry while your usual client runs the requests.

This repository is a public preview of a **work in progress**. Desktop and Deck can be developed and released independently.

---

## Deutsch

[↑ English](#english)

**Sieh, was dein lokales LLM tut und wodurch es schneller wird.** Panoptrum verbindet eine native Windows-App zum Überwachen und Vergleichen lokaler Inferenz mit einem Plugin für Elgato Stream Deck, das ausgewählte Messwerte im Blick hält.

| | Panoptrum Desktop | Panoptrum Deck |
| --- | --- | --- |
| **Plattform** | Native Windows-App | Eigenständiges Plugin für Elgato Stream Deck |
| **Live-Messwerte** | Anpassbare Dashboards für Tokenraten, Zeit bis zum ersten Token, Kontextbelegung, GPU-Last, VRAM und RAM | Frei belegbare Tasten mit Live-Werten, Mini-Diagrammen und zwei Werten auf einer Taste |
| **Analyse** | Zeitverläufe, Warnungen, A/B-Benchmarks aus CSV-Daten und VRAM-Planung | Minimum, Maximum und Durchschnitt über ein wählbares Zeitfenster |
| **Auf einen Blick** | Inferenzphasen und Hardwarelast im Verlauf gemeinsam betrachten | Prefill, Decode oder Leerlauf anzeigen und Warnungen oder Watchdog auf eigene Tasten legen |

### Panoptrum Desktop unter Windows

Stelle dir ein Dashboard für deinen Arbeitsablauf zusammen. Sieh, wie schnell der Prompt verarbeitet wird, wie lange du auf das erste Token wartest und wie schnell das Modell danach generiert. Lege Inferenz- und Hardwarekurven nebeneinander, um zu erkennen, wann ein Einbruch beim Durchsatz mit steigender Speicherbelegung oder GPU-Last zusammenfällt.

Importiere eigene CSV-Messungen und vergleiche zwei Konfigurationen bei gleichen Ein- und Ausgabelängen. Untersuche Durchsatz, Antwortbeginn, Laufzeit und Speicherverbrauch anhand der verfügbaren Messwerte. Die VRAM-Planung schätzt, wie viel Speicher ein Modell mit der gewünschten Kontextgröße und parallelen Anfragen benötigt.

### Panoptrum Deck auf dem Stream Deck

Gib der Tokenrate, GPU-Temperatur oder VRAM-Belegung eine eigene Taste. Mini-Diagramme zeigen Veränderungen im Verlauf. Eine Taste kann zwei Werte oder Minimum, Maximum und Durchschnitt anzeigen. Eine intelligente Taste kann beim Verarbeiten des Prompts die Prefill-Rate, beim Generieren die Decode-Rate und im Leerlauf den Serverstatus zeigen. Warn- und Watchdog-Tasten machen Verbindungsabbrüche oder ausbleibende Tokens sichtbar. Das Plugin läuft unabhängig von der Windows-App.

### Lokale Inferenz und Entwicklungsstand

Welche Messwerte verfügbar sind, hängt von der Hardware, dem Inferenzserver und dessen Telemetrie ab. Das Plugin kann je nach Backend Daten aus llama.cpp, Ollama, LM Studio oder Unsloth Studio anzeigen. Hardwarewerte sind auch bei pausierter Inferenz nutzbar. Beide Produkte lesen die Telemetrie, während dein gewohnter Client die Anfragen ausführt.

Dieses Repository ist eine öffentliche Vorschau auf ein Projekt in laufender Entwicklung. Desktop und Deck können unabhängig voneinander weiterentwickelt und veröffentlicht werden.
