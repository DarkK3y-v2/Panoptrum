<p align="center">
  <img src="assets/banner.svg" alt="Panoptrum · Every metric. Every perspective." width="960">
</p>

<p align="center">
  <img alt="Status: Work in Progress" src="https://img.shields.io/badge/Status-Work%20in%20Progress-895d1b">
  <img alt="Desktop: Windows and Rust" src="https://img.shields.io/badge/Desktop-Windows%20%2F%20Rust-2262a8">
  <img alt="Plugin: Stream Deck" src="https://img.shields.io/badge/Plugin-Stream%20Deck-1d7666">
</p>

**English** · [Deutsch](README.de.md)

[Website](https://panoptrum.github.io/) · [Documentation](https://panoptrum.github.io/#docs) · [Compatibility](https://panoptrum.github.io/#compatibility) · [Measurements](https://panoptrum.github.io/#measurements) · [Roadmap](https://panoptrum.github.io/#roadmap)

# Panoptrum

Why does the first token take so long when the rest of the answer streams smoothly? How much VRAM is left for a longer context? Panoptrum brings local LLM and hardware metrics together so you can see what changes when you switch quantization or adjust batch size.

## Two perspectives on local AI

| [Panoptrum Desktop](https://panoptrum.github.io/#desktop) | [Panoptrum Deck](https://panoptrum.github.io/#deck) |
| --- | --- |
| [![Desktop dashboard with prefill, decode and GPU load](assets/desktop.svg)](https://panoptrum.github.io/#desktop) | [![Performance profile with 15 keys for inference, statistics and alerts](assets/deck.svg)](https://panoptrum.github.io/#deck) |
| **Early development · 0.1.4-dev** | **0.2.24.0 live-tested · 0.2.25.0 in testing** |
| Track token rates, context and hardware load in a native Windows app built with Rust. Compare runs and export time series. The gallery also previews planned optimization and quality tools. | Keep your editor in focus. One Elgato Stream Deck key switches between prefill and decode as the request progresses. A second can show both readings together. Alerts flag drops in performance. |
| [Explore all eight Desktop views →](https://panoptrum.github.io/#desktop) | [Try five profiles and eight color palettes →](https://panoptrum.github.io/#deck) |

*SVG concepts with sample data. The products have independent release schedules. The first [public installers](https://panoptrum.github.io/#downloads) are in preparation.*

## How much does monitoring use?

In a two-hour test with **Deck 0.2.24.0** and real local inference on llama.cpp, token counts matched the server after **120 of 120 requests**. The plugin process peaked at **80 MiB of resident memory** and used **29.58 seconds of CPU time**. The test used a simulated Stream Deck host.

[Explore the memory trace, test setup and early Desktop measurements →](https://panoptrum.github.io/#measurements)

## How Panoptrum works

Your AI client talks directly to your inference server. Desktop and Deck each read available server metrics and sample local hardware independently. You can use either product on its own.

<p align="center">
  <img src="assets/architecture.svg" width="510" alt="The client exchanges requests and replies with the inference server. The server API and hardware sensors supply metrics to both Desktop and Deck.">
</p>

## Ten backends tested with live inference

llama.cpp · Ollama · LM Studio · Unsloth Studio · llama-swap · Strata Desktop · Jan · KoboldCpp · Lemonade · AnythingLLM Desktop

These tests used **Deck 0.2.24.0**. Some backends report live token rates. Others expose only model or memory information. The [compatibility guide](https://panoptrum.github.io/#compatibility) lists Desktop results separately.
