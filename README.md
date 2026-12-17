<p align="center">
  <img src="assets/banner.svg" alt="Panoptrum · Every metric. Every perspective." width="960">
</p>

<p align="center">
  <img alt="Status: Work in Progress" src="https://img.shields.io/badge/Status-Work%20in%20Progress-895d1b">
  <img alt="Desktop: Windows and Rust" src="https://img.shields.io/badge/Desktop-Windows%20%2F%20Rust-2262a8">
  <img alt="Plugin: Stream Deck" src="https://img.shields.io/badge/Plugin-Stream%20Deck-1d7666">
</p>

**English** · [Deutsch](README.de.md)

[Website](https://panoptrum.github.io/) · [Documentation](https://panoptrum.github.io/#docs) · [Compatibility](https://panoptrum.github.io/#compatibility) · [Roadmap](https://panoptrum.github.io/#roadmap)

# Panoptrum

How long until the first token? How much context fits in VRAM? Panoptrum is a toolkit in development for monitoring, analyzing, benchmarking and tuning local LLM inference on your own hardware.

## Two perspectives on local AI

| [Panoptrum Desktop](https://panoptrum.github.io/#desktop) | [Panoptrum Deck](https://panoptrum.github.io/#deck) |
| --- | --- |
| <img src="assets/desktop.svg" width="510" alt="Desktop dashboard concept with simulated data"> | <img src="assets/deck.svg" width="510" alt="Stream Deck monitoring concept with simulated data"> |
| A native Windows application built in Rust. Follow prefill, decode and hardware metrics over time, compare model configurations and estimate VRAM requirements for longer contexts. | A standalone Elgato Stream Deck plugin. Put token rates, GPU load, memory and alerts on physical keys. Pair readings such as prefill and decode, and tailor profiles and themes to your setup. |

*SVG design concepts with simulated data. Features and layouts may change.*

## Ten backends tested with live inference

llama.cpp · Ollama · LM Studio · Unsloth Studio · llama-swap · Strata Desktop · Jan · KoboldCpp · Lemonade · AnythingLLM Desktop

The live tests used Panoptrum Deck **0.2.24.0**. Available readings vary by backend and settings. The [compatibility guide](https://panoptrum.github.io/#compatibility) lists the separate Desktop test status.

## Development status

Desktop and Deck work independently and have separate release schedules. Public installers are still in preparation. Follow the [roadmap](https://panoptrum.github.io/#roadmap) for the next milestones.
