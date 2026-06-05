# Anleitung: OpenRouter API in LiveBench einrichten

OpenRouter ermöglicht den Zugriff auf eine Vielzahl von LLMs (inklusive vieler kostenloser Modelle) über eine OpenAI-kompatible Schnittstelle.

## Schritt 1: API-Key erhalten
1. Gehen Sie auf [openrouter.ai](https://openrouter.ai/).
2. Erstellen Sie ein Konto oder loggen Sie sich ein.
3. Navigieren Sie zu **Keys** und erstellen Sie einen neuen API-Key.
4. Kopieren Sie diesen Key.

## Schritt 2: LiveBench Konfiguration anpassen
Öffnen Sie die Datei `.env` im Hauptverzeichnis des Projekts und passen Sie die folgenden Zeilen an:

```env
# Den OpenRouter Key hier eintragen
OPENAI_API_KEY=sk-or-v1-ihr-eigener-key-hier...

# Die OpenRouter Basis-URL setzen
OPENAI_API_BASE=https://openrouter.ai/api/v1
```

## Schritt 3: Kostenlose Modelle nutzen
Sie können in den Konfigurationsdateien (unter `livebench/configs/`) definieren, welches Modell der Agent nutzen soll.

Beispiel für ein kostenloses Modell in einer Config-Datei (z.B. `test_gpt4o.json` oder eine eigene):
```json
"agents": [
  {
    "signature": "mein-free-agent",
    "basemodel": "google/gemma-2-9b-it:free",
    "enabled": true
  }
]
```

Einige beliebte kostenlose Modelle auf OpenRouter:
- `google/gemma-2-9b-it:free`
- `mistralai/mistral-7b-instruct:free`
- `microsoft/phi-3-medium-128k-instruct:free`
- `huggingfaceh4/zephyr-7b-beta:free`

## Schritt 4: Evaluation konfigurieren (Optional aber empfohlen)
Standardmäßig versucht das System, für die Bewertung der Aufgaben `gpt-4o` zu nutzen. Wenn Sie hierfür auch OpenRouter (und evtl. ein kostenloses Modell) nutzen möchten, fügen Sie dies in der `.env` hinzu:

```env
EVALUATION_MODEL=google/gemma-2-9b-it:free
# Wenn EVALUATION_API_KEY nicht gesetzt ist, nutzt er automatisch OPENAI_API_KEY von oben
```

## Schritt 5: Agent starten
Starten Sie den Agenten wie gewohnt:
```bash
./run_test_agent.sh livebench/configs/example_jsonl.json
```

---
**Hinweis:** Wenn Sie ein kostenloses Modell nutzen, kann es sein, dass die Qualität der Ergebnisse niedriger ist als bei GPT-4o. Für komplexe GDPVal-Aufgaben empfiehlt es sich, ein leistungsstärkeres Modell (z.B. `anthropic/claude-3.5-sonnet`) zu wählen, falls das Budget es zulässt.
