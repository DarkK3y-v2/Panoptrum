<p align="center">
  <img src="assets/banner.svg" alt="Panoptrum · Every metric. Every perspective." width="960">
</p>

<p align="center">
  <img alt="Status: Work in Progress" src="https://img.shields.io/badge/Status-Work%20in%20Progress-895d1b">
  <img alt="Desktop: Windows and Rust" src="https://img.shields.io/badge/Desktop-Windows%20%2F%20Rust-2262a8">
  <img alt="Plugin: Stream Deck" src="https://img.shields.io/badge/Plugin-Stream%20Deck-1d7666">
</p>

[English](README.md) · **Deutsch**

[Website](https://panoptrum.github.io/?lang=de) · [Dokumentation](https://panoptrum.github.io/?lang=de#docs) · [Kompatibilität](https://panoptrum.github.io/?lang=de#compatibility) · [Roadmap](https://panoptrum.github.io/?lang=de#roadmap)

# Panoptrum

Wie lange dauert es bis zum ersten Token? Wie viel Kontext passt in den VRAM? Panoptrum entsteht als Werkzeugsammlung, um lokale LLMs auf der eigenen Hardware zu beobachten, zu analysieren, zu vergleichen und ihre Inferenz zu optimieren.

## Zwei Perspektiven auf lokale KI

| [Panoptrum Desktop](https://panoptrum.github.io/?lang=de#desktop) | [Panoptrum Deck](https://panoptrum.github.io/?lang=de#deck) |
| --- | --- |
| <img src="assets/desktop.svg" width="510" alt="Desktop-Dashboard als Entwurf mit Demo-Daten"> | <img src="assets/deck.svg" width="510" alt="Stream-Deck-Monitoring als Entwurf mit Demo-Daten"> |
| Native Windows-Anwendung in Rust. Verfolge Prefill, Decode und Hardwarewerte im Zeitverlauf, vergleiche Modellkonfigurationen und schätze den VRAM-Bedarf für längere Kontexte. | Eigenständiges Plugin für Elgato Stream Deck. Zeige Tokenraten, GPU-Last, Speicher und Warnungen auf den Tasten. Kombiniere Werte wie Prefill und Decode und passe Profile und Themes an dein Setup an. |

*SVG-Designentwürfe mit Demo-Daten. Funktionen und Layouts können sich ändern.*

## Zehn Backends mit echter Inferenz getestet

llama.cpp · Ollama · LM Studio · Unsloth Studio · llama-swap · Strata Desktop · Jan · KoboldCpp · Lemonade · AnythingLLM Desktop

Die Inferenztests liefen mit Panoptrum Deck **0.2.24.0**. Die verfügbaren Messwerte hängen vom Backend und seiner Konfiguration ab. Der [Kompatibilitätsleitfaden](https://panoptrum.github.io/?lang=de#compatibility) führt den Prüfstand für Desktop separat auf.

## Entwicklungsstand

Desktop und Deck laufen unabhängig und werden separat veröffentlicht. Öffentliche Installationspakete sind noch in Vorbereitung. Die [Roadmap](https://panoptrum.github.io/?lang=de#roadmap) zeigt die nächsten Meilensteine.
