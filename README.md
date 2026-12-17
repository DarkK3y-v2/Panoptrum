# Panoptrum

**Work in Progress**

*Every metric. Every perspective.*

Wie schnell antwortet dein lokales Modell? Was passiert, wenn der Kontext wächst? Und welche Konfiguration passt zu deiner Hardware? Panoptrum entsteht, um solche Fragen mit Messwerten zu beantworten. Die native Windows-App zeigt dir Zusammenhänge und hilft beim Vergleichen. Das Stream-Deck-Plugin bringt die wichtigsten Werte direkt auf deine Tasten.

## Panoptrum Desktop

**Ein Dashboard für das, was während der Inferenz passiert.** Stelle deine Ansicht aus Kacheln und Diagrammen zusammen und verfolge, welche Ressourcen dein Modell beansprucht. Sieh, wie schnell der Prompt verarbeitet wird, wie viele Tokens das Modell pro Sekunde erzeugt und wie lange du auf das erste Token wartest. Kontextbelegung, GPU-Auslastung, VRAM und Arbeitsspeicher helfen dir, diese Werte einzuordnen. Zeitverläufe und Warnregeln machen Leistungseinbrüche nachvollziehbar.

**Benchmarks, die eine Entscheidung erleichtern.** Importiere eigene CSV-Messungen und vergleiche zwei Konfigurationen bei gleichen Eingabe- und Ausgabelängen. Untersuche Durchsatz, Antwortbeginn, Laufzeit und Speicherverbrauch anhand der verfügbaren Messwerte. Mit der Speicherplanung kannst du vorab abschätzen, welche Kombination aus Modell, Kontextlänge und parallelen Anfragen in dein VRAM-Budget passt.

## Panoptrum Deck für Elgato Stream Deck

**Live-Telemetrie auf den Tasten.** Belege eine Taste beispielsweise mit Tokens pro Sekunde, eine zweite mit der GPU-Temperatur und eine dritte mit dem VRAM-Verbrauch. Mini-Diagramme zeigen Veränderungen über die Zeit. Auf Wunsch zeigt eine Taste zwei Sensoren oder fasst Minimum, Maximum und Durchschnitt für ein gewähltes Zeitfenster zusammen.

**Die passende Information für jede Phase.** Eine intelligente Anzeige kann beim Verarbeiten des Prompts die Prefill-Rate, beim Generieren die Decode-Rate und im Leerlauf den Serverstatus zeigen. Mit eigenen Tasten für Warnungen und den Watchdog behältst du Verbindungsprobleme und ausbleibenden Tokenfortschritt im Blick. Das Plugin läuft eigenständig und braucht keine gestartete Desktop-App.

## Für lokale Inferenz gebaut

Welche Messwerte verfügbar sind, hängt von der Hardware, dem Inferenzserver und dessen Telemetrie ab. Das Plugin kann je nach Server beispielsweise Daten aus llama.cpp, Ollama, LM Studio oder Unsloth Studio anzeigen. Hardwarewerte sind auch bei pausierter Inferenz nutzbar. Beide Produkte lesen die Telemetrie, während dein gewohnter Client die Anfragen ausführt.

## Entwicklungsstand

Dieses öffentliche Repository dient vorerst als Projektvorschau. Desktop und Stream Deck können unabhängig voneinander weiterentwickelt und veröffentlicht werden.
