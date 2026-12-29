# Addendum — Running LLMs on the Hailo-10H under Kali (hailo-ollama)

*🇫🇷 Version française plus bas / French version below.*

This addendum builds on **Gnosisone's** guide ("Raspeberry-Pi-AI-Hat-on-Kali"),
which gets the Hailo AI HAT+ working on Kali (driver, firmware, HailoRT).
It adds the **LLM inference layer** on top: running language models directly
on the Hailo-10H NPU with **hailo-ollama**.

**Tested on:** Raspberry Pi 5 · Kali 2026.4 · kernel 6.12.119 · HailoRT 5.1.1

## Prerequisites
- Base guide completed — `hailortcli fw-control identify` returns your HAILO
  device and firmware version.
- `jq` installed — `sudo apt install jq` (MIT license, official Debian/Kali repo).

## 1. Install hailo-ollama (generative-AI model zoo)
`hailo-ollama` is provided by the `hailo-gen-ai-model-zoo` package (same Hailo
archive as HailoRT in the base guide):

    sudo dpkg -i hailo_gen_ai_model_zoo_5.1.1_arm64.deb

Confirm it is installed (alongside HailoRT):

    dpkg -l | grep -i hailo
    # ii  h10-hailort             5.1.1  arm64  AI acceleration runtime library for Hailo hardware
    # ii  hailo-gen-ai-model-zoo  5.1.1  arm64  Hailo Model Zoo Gen AI

## 2. Lock the server to localhost (security)
By default hailo-ollama may listen on 0.0.0.0 (reachable from the network).
Lock it to localhost in `~/.config/hailo-ollama/hailo-ollama.json`:

    {
      "server":  { "host": "127.0.0.1", "port": 8000 },
      "library": { "host": "dev-public.hailo.ai", "port": 443 },
      "main_poll_time_ms": 200
    }

## 3. Start the server and pull a model
`hailo-ollama` has no `--help` — running it IS the server (listens on port
8000). Start it in a dedicated terminal (or background it):

    hailo-ollama

Pull a model via the Ollama-compatible API. The field is `model`
(not `name` — `name` returns a 500 null-pointer error):

    curl -s http://localhost:8000/api/pull \
      -H 'Content-Type: application/json' \
      -d '{"model":"qwen2.5-instruct:1.5b"}'
    # -> {"status":"success"}

List the models you have:

    curl -s http://localhost:8000/api/tags | jq

Models tested on the Hailo-10H (HEF format):
`qwen2.5-instruct:1.5b` · `qwen2.5-coder:1.5b` · `qwen2:1.5b` ·
`deepseek_r1_distill_qwen:1.5b` · `llama3.2:3b`

## 4. Query a model — `ask-llm-hailo.sh`
A small helper that **safely builds the JSON request with jq** (handles
apostrophes, quotes and accents — important in French) and prints only the
answer. See `scripts/ask-llm-hailo.sh`.

    ./ask-llm-hailo.sh <model> "<question>"
    # example:
    ./ask-llm-hailo.sh qwen2.5-instruct:1.5b "what is a beam?"

## Verified notes
- **Matched 5.1.1 set** — driver (`hailo1x_pci`), firmware and HailoRT all at
  version 5.1.1. Keep them in sync.
- **`u-boot-tfa.itb` is optional** — boot index 1 is skipped when the file is
  absent, so duplicate u-boot copies are unnecessary (harmless, not needed).
- **`hailo-ollama` has no `--help`** — running the binary starts the server;
  an "Address already in use" error means it is already running.

## Credits
- **Base:** Gnosisone — "Raspeberry-Pi-AI-Hat-on-Kali" (keeps credit for the base).
- **Addendum:** JF Raymond — jf-ia-lab.com
- **Knowledge partner:** Claude Opus 4.8

---

# Addendum — Rouler des LLM sur le Hailo-10H sous Kali (hailo-ollama)

Cet addendum s'appuie sur le guide de **Gnosisone**
(« Raspeberry-Pi-AI-Hat-on-Kali »), qui fait marcher le Hailo AI HAT+ sur Kali
(pilote, firmware, HailoRT). Il ajoute la **couche d'inférence LLM** par-dessus :
rouler des modèles de langage directement sur le NPU Hailo-10H avec **hailo-ollama**.

**Testé sur :** Raspberry Pi 5 · Kali 2026.4 · noyau 6.12.119 · HailoRT 5.1.1

## Prérequis
- Guide de base complété — `hailortcli fw-control identify` retourne ton
  appareil HAILO et sa version de firmware.
- `jq` installé — `sudo apt install jq` (licence MIT, dépôt officiel Debian/Kali).

## 1. Installer hailo-ollama (model zoo génératif)
`hailo-ollama` est fourni par le paquet `hailo-gen-ai-model-zoo` (même archive
Hailo que HailoRT dans le guide de base) :

    sudo dpkg -i hailo_gen_ai_model_zoo_5.1.1_arm64.deb

Confirme qu'il est installé (avec HailoRT) :

    dpkg -l | grep -i hailo
    # ii  h10-hailort             5.1.1  arm64  ...
    # ii  hailo-gen-ai-model-zoo  5.1.1  arm64  ...

## 2. Barrer le serveur à localhost (sécurité)
Par défaut, hailo-ollama peut écouter sur 0.0.0.0 (joignable du réseau).
Barre-le à localhost dans `~/.config/hailo-ollama/hailo-ollama.json` :

    {
      "server":  { "host": "127.0.0.1", "port": 8000 },
      "library": { "host": "dev-public.hailo.ai", "port": 443 },
      "main_poll_time_ms": 200
    }

## 3. Démarrer le serveur et télécharger un modèle
`hailo-ollama` n'a pas de `--help` — le lancer DÉMARRE le serveur (port 8000).
Démarre-le dans un terminal dédié (ou en arrière-plan) :

    hailo-ollama

Télécharge un modèle via l'API compatible Ollama. Le champ est `model`
(pas `name` — `name` donne une erreur 500 null-pointer) :

    curl -s http://localhost:8000/api/pull \
      -H 'Content-Type: application/json' \
      -d '{"model":"qwen2.5-instruct:1.5b"}'
    # -> {"status":"success"}

Liste tes modèles :

    curl -s http://localhost:8000/api/tags | jq

Modèles testés sur le Hailo-10H (format HEF) :
`qwen2.5-instruct:1.5b` · `qwen2.5-coder:1.5b` · `qwen2:1.5b` ·
`deepseek_r1_distill_qwen:1.5b` · `llama3.2:3b`

## 4. Interroger un modèle — `ask-llm-hailo.sh`
Un petit utilitaire qui **construit la requête JSON de façon sûre avec jq**
(gère apostrophes, guillemets et accents — important en français) et affiche
seulement la réponse. Voir `scripts/ask-llm-hailo.sh`.

    ./ask-llm-hailo.sh <modèle> "<question>"
    # exemple :
    ./ask-llm-hailo.sh qwen2.5-instruct:1.5b "qu'est-ce qu'une poutre ?"

## Notes vérifiées
- **Ensemble 5.1.1 cohérent** — pilote (`hailo1x_pci`), firmware et HailoRT
  tous en version 5.1.1. À garder synchronisés.
- **`u-boot-tfa.itb` est optionnel** — l'index de boot 1 est sauté quand le
  fichier est absent, donc les copies u-boot en double sont inutiles.
- **`hailo-ollama` n'a pas de `--help`** — lancer le binaire démarre le serveur ;
  une erreur « Address already in use » veut dire qu'il tourne déjà.

## Crédits
- **Base :** Gnosisone — « Raspeberry-Pi-AI-Hat-on-Kali » (garde le mérite de la base).
- **Addendum :** JF Raymond — jf-ia-lab.com
- **Partenaire de connaissance :** Claude Opus 4.8
