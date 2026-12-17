<p align="center">
  <img src="assets/banner.svg" alt="Panoptrum · Every metric. Every perspective." width="960">
</p>

<p align="center">
  <img alt="Status: Work in Progress" src="https://img.shields.io/badge/Status-Work%20in%20Progress-895d1b">
  <img alt="Desktop: Windows and Rust" src="https://img.shields.io/badge/Desktop-Windows%20%2F%20Rust-2262a8">
  <img alt="Plugin: Stream Deck" src="https://img.shields.io/badge/Plugin-Stream%20Deck-1d7666">
</p>

[English](README.md) · **Deutsch**

[Website](https://panoptrum.github.io/?lang=de) · [Dokumentation](https://panoptrum.github.io/?lang=de#docs) · [Kompatibilität](https://panoptrum.github.io/?lang=de#compatibility) · [Messwerte](https://panoptrum.github.io/?lang=de#measurements) · [Roadmap](https://panoptrum.github.io/?lang=de#roadmap)

# Panoptrum

Warum dauert es so lange bis zum ersten Token, obwohl die Antwort danach flüssig läuft? Wie viel Platz bleibt im Grafikspeicher für mehr Kontext? Panoptrum bringt die Messwerte deines lokalen LLMs und deiner Hardware zusammen. So kannst du vergleichen, wie sich eine andere Quantisierung oder Batch-Größe auf deine Arbeit auswirkt.

## Zwei Perspektiven auf lokale KI

| [Panoptrum Desktop](https://panoptrum.github.io/?lang=de#desktop) | [Panoptrum Deck](https://panoptrum.github.io/?lang=de#deck) |
| --- | --- |
| [![Desktop-Dashboard mit Prefill, Decode und GPU-Last](assets/desktop.svg)](https://panoptrum.github.io/?lang=de#desktop) | [![Performance-Profil mit 15 Tasten für Inferenz, Statistik und Warnungen](assets/deck.svg)](https://panoptrum.github.io/?lang=de#deck) |
| **Frühe Entwicklung · 0.1.4-dev** | **0.2.24.0 live erprobt · 0.2.25.0 im Test** |
| Verfolge Tokenrate, Kontext und Hardwarelast in der nativen Windows-App in Rust. Vergleiche Testläufe und exportiere Messreihen. Die Entwürfe zeigen auch die geplante Optimierung und Qualitätsbewertung. | Dein Editor bleibt im Vordergrund. Auf dem Elgato Stream Deck zeigt eine Taste je nach Phase Prefill oder Decode. Eine zweite kombiniert beide Werte. Warnungen machen dich auf Einbrüche aufmerksam. |
| [Alle acht Desktop-Ansichten ansehen →](https://panoptrum.github.io/?lang=de#desktop) | [Fünf Profile und acht Farbpaletten ausprobieren →](https://panoptrum.github.io/?lang=de#deck) |

*SVG-Entwürfe mit Beispieldaten. Beide Produkte haben eigene Releasezyklen. Die ersten [Installationspakete](https://panoptrum.github.io/?lang=de#downloads) sind in Vorbereitung.*

## Was braucht das Monitoring selbst?

Im Zweistundentest mit **Deck 0.2.24.0** und echter lokaler Inferenz über llama.cpp stimmten die Tokenzähler nach **120 von 120 Anfragen** mit dem Server überein. Der Plugin-Prozess erreichte maximal **80 MiB Arbeitsspeicher** und benötigte **29,58 Sekunden CPU-Zeit**. Der Stream-Deck-Host war simuliert.

[Speicherverlauf, Testaufbau und frühe Desktop-Messungen ansehen →](https://panoptrum.github.io/?lang=de#measurements)

## So funktioniert Panoptrum

Dein KI-Client kommuniziert direkt mit dem Inferenzserver. Desktop und Deck lesen jeweils die verfügbaren Servermesswerte und fragen lokale Hardwaresensoren unabhängig davon ab. Du kannst jedes Produkt einzeln verwenden.

<p align="center">
  <img src="assets/architecture.de.svg" width="510" alt="Client und Inferenzserver tauschen Anfragen und Antworten aus. Server-API und Hardwaresensoren liefern Messwerte an Desktop und Deck.">
</p>

## Zehn Backends mit echter Inferenz getestet

llama.cpp · Ollama · LM Studio · Unsloth Studio · llama-swap · Strata Desktop · Jan · KoboldCpp · Lemonade · AnythingLLM Desktop

Die Tests liefen mit **Deck 0.2.24.0**. Manche Backends melden laufende Tokenraten, andere nur Modell- oder Speicherinformationen. Der [Backend-Vergleich](https://panoptrum.github.io/?lang=de#compatibility) führt die Desktop-Ergebnisse separat auf.
