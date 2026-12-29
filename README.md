# hailo-kali-llm

*🇫🇷 Version française plus bas / French version below.*

**LLM inference layer for the Hailo-10H NPU on Kali Linux.**

An addendum to Gnosisone's guide
[Raspeberry-Pi-AI-Hat-on-Kali](https://github.com/Gnosisone/Raspeberry-Pi-AI-Hat-on-Kali):
once the Hailo AI HAT+ works on Kali (driver, firmware, HailoRT), this adds how
to **run LLMs on the chip** with hailo-ollama, plus a safe query helper.

## Contents
- `addendum-llm-hailo-ollama.md` — the guide (install hailo-ollama, pull models, query).
- `scripts/ask-llm-hailo.sh` — query a model safely (jq-built JSON; handles apostrophes/accents).

## Quick start
1. Complete Gnosisone's base guide first.
2. Follow `addendum-llm-hailo-ollama.md`.
3. Query: `./scripts/ask-llm-hailo.sh <model> "<question>"`

## Tested on
Raspberry Pi 5 · Kali 2026.4 · kernel 6.12.119 · HailoRT 5.1.1

## Credits
- Base: **Gnosisone** — Raspeberry-Pi-AI-Hat-on-Kali (keeps credit for the base).
- Addendum: **JF Raymond** — jf-ia-lab.com
- Knowledge partner: **Claude Opus 4.8**

## License
MIT — see [LICENSE](LICENSE).

---

# hailo-kali-llm (français)

**Couche d'inférence LLM pour le NPU Hailo-10H sur Kali Linux.**

Addendum au guide de Gnosisone
[Raspeberry-Pi-AI-Hat-on-Kali](https://github.com/Gnosisone/Raspeberry-Pi-AI-Hat-on-Kali) :
une fois le Hailo AI HAT+ fonctionnel sur Kali (pilote, firmware, HailoRT),
ça ajoute comment **rouler des LLM sur la puce** avec hailo-ollama, plus un
utilitaire de requête sûr.

## Contenu
- `addendum-llm-hailo-ollama.md` — le guide (installer hailo-ollama, télécharger, interroger).
- `scripts/ask-llm-hailo.sh` — interroger un modèle de façon sûre (JSON bâti avec jq ; gère apostrophes/accents).

## Démarrage rapide
1. Complète d'abord le guide de base de Gnosisone.
2. Suis `addendum-llm-hailo-ollama.md`.
3. Interroge : `./scripts/ask-llm-hailo.sh <modèle> "<question>"`

## Testé sur
Raspberry Pi 5 · Kali 2026.4 · noyau 6.12.119 · HailoRT 5.1.1

## Crédits
- Base : **Gnosisone** — Raspeberry-Pi-AI-Hat-on-Kali (garde le mérite de la base).
- Addendum : **JF Raymond** — jf-ia-lab.com
- Partenaire de connaissance : **Claude Opus 4.8**

## Licence
MIT — voir [LICENSE](LICENSE).
