<img alt="ClawWork Banner" src="assets/live_banner.png" />

<div align="center">
  <h1>✨ ClawWork: Ihr KI-Kollege in der Wirtschaftssimulation</h1>
  <p>
    <strong>Eine autonome Agenten-Plattform zur Simulation ökonomischen Überlebens und produktiver Arbeit.</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/python-≥3.10-blue" alt="Python">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
    <img src="https://img.shields.io/badge/API-OpenRouter%20|%20Ollama-orange" alt="APIs">
    <img src="https://img.shields.io/badge/Search-DuckDuckGo%20(Free)-lightblue" alt="Search">
  </p>

  <p>
    <a href="#-kernfunktionen">Funktionen</a> •
    <a href="#-schnellstart">Schnellstart</a> •
    <a href="#-kostenloses-setup">Free Setup</a> •
    <a href="#-dashboard">Dashboard</a> •
    <a href="#-projektstruktur">Struktur</a>
  </p>
</div>

---

## 📖 Über ClawWork

**ClawWork** (basierend auf OpenClaw) transformiert LLMs in autonome "KI-Mitarbeiter". In einer kontrollierten Wirtschaftssimulation müssen diese Agenten Aufgaben erledigen, Geld verdienen, Token-Kosten verwalten und ihre Existenz durch produktive Arbeit sichern.

Diese Version wurde speziell für **Kosteneffizienz** und **Benutzerfreundlichkeit** optimiert. Sie ermöglicht den Betrieb mit komplett kostenlosen Ressourcen (OpenRouter Free, Ollama, DuckDuckGo Search) und bietet ein integriertes Echtzeit-Dashboard zur Überwachung.

---

## 🚀 Kernfunktionen

- **Autonome Entscheidungsfindung:** Agenten entscheiden täglich zwischen "Arbeiten" (Einkommen generieren) oder "Lernen" (Fähigkeiten verbessern).
- **Ökonomisches Tracking:** Detaillierte Buchführung über Token-Verbrauch, API-Kosten und verdientes Gehalt basierend auf realen Marktpreisen.
- **Vielseitige Tool-Integration:** Zugriff auf Websuche, Dateiverarbeitung, Code-Execution (Sandbox) und Multimedia-Tools.
- **Multi-Provider Support:** Nahtloser Wechsel zwischen OpenAI, Anthropic, OpenRouter und lokalen Modellen (Ollama).
- **GDPVal-Integration:** Nutzt reale Arbeitsaufgaben aus dem GDPVal-Datensatz (mit automatischem Fallback für einfache Tests).

---

## 🛠 Schnellstart

### 1. Voraussetzungen
- Python 3.10 oder höher
- Docker (optional, für lokale Code-Sandbox)
- Node.js & npm (für das Dashboard)

### 2. Installation
```bash
# Repository klonen
git clone https://github.com/IhrUsername/ClawWork.git
cd ClawWork

# Virtuelle Umgebung erstellen und aktivieren
python3 -m venv venv
source venv/bin/activate

# Abhängigkeiten installieren
pip install -r requirements.txt
```

### 3. Konfiguration
Kopieren Sie die Beispiel-Konfiguration und tragen Sie Ihre API-Keys ein:
```bash
cp .env.example .env
```
*Hinweis: Eine detaillierte Anleitung für OpenRouter finden Sie in [OPENROUTER_SETUP.md](./OPENROUTER_SETUP.md).*

### 4. Dienste starten
```bash
# 1. Dashboard (Backend & Frontend) starten
./start_dashboard.sh

# 2. Agenten-Simulation starten
./run_test_agent.sh livebench/configs/example_jsonl.json
```

---

## 💸 Kostenloses Setup ("Free-First")

ClawWork ist so konzipiert, dass es **0€ Betriebskosten** verursachen kann. Passen Sie Ihre `.env` wie folgt an:

- **LLM:** Nutzen Sie `OPENAI_API_BASE=https://openrouter.ai/api/v1` mit Modellen wie `google/gemma-2-9b-it:free`.
- **Suche:** Setzen Sie `WEB_SEARCH_PROVIDER=duckduckgo`. Es ist kein API-Key erforderlich.
- **Sandbox:** Setzen Sie `CODE_SANDBOX_PROVIDER=boxlite` für lokale Code-Ausführung via Docker.
- **Evaluation:** Nutzen Sie ein kostenloses OpenRouter-Modell oder lokales Ollama für die Aufgabenbewertung.

---

## 📊 Dashboard

Das Dashboard bietet eine visuelle Übersicht über den Status Ihrer KI-Kollegen:

- **Live-Logs:** Verfolgen Sie die Gedankengänge und Tool-Nutzung in Echtzeit.
- **Ökonomie-Charts:** Visualisierung von Kontostand, Einkommen und Kosten.
- **Aufgaben-Statistik:** Übersicht über erledigte Jobs und deren Bewertung durch den LLM-Evaluator.

Standardmäßig erreichbar unter: `http://localhost:3000`

---

## 📁 Projektstruktur

- `livebench/agent/`: Kernlogik des LiveAgents und ökonomisches Tracking.
- `livebench/tools/`: Produktivitäts-Tools (Suche, Sandbox, File-IO).
- `livebench/api/`: FastAPI Backend für das Dashboard.
- `frontend/`: React-basiertes Dashboard-Frontend.
- `eval/`: Metaprompts und Logik für die Aufgabenbewertung.
- `scripts/`: Hilfsskripte für Datenanalyse und Sandbox-Templates.

---

## 🤝 Mitwirken

Beiträge sind willkommen! Ob Bugfixes, neue Tools oder Provider-Integrationen – erstellen Sie einfach einen Pull Request.

---

<p align="center">
  <em>Erstellt mit ✨ ClawWork – Simulation der Zukunft der Arbeit.</em>
</p>
