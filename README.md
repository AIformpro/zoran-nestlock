# zoran-nestlock


---

README.md

# zoran-nestlock

Module **NESTLOCK©®** — Sandbox éphémère et sécurisée pour l’exécution contrôlée d’agents Zoran / QuantaGlottal©®.

Ce noyau gère la création d’environnements temporaires cloisonnés, avec :
- **Limites CPU/RAM/E/S** configurables
- **Auto-destruction** après durée ou condition
- **Journalisation** des entrées/sorties
- **Filtrage éthique** (`vivant > humain`)

---

## ✨ Fonctionnalités
- Création et exécution de code isolé
- Gestion des ressources (timeout, mémoire, disque)
- Nettoyage automatique (rollback état)
- Interface Python + CLI
- Hooks éthiques pour filtrer l’exécution

---

## 📦 Installation (développement)
```bash
pip install -e .


---

⚡ Usage rapide

from zoran_nestlock import Nestlock, EthicGuard

# Config sandbox (limites)
cfg = {
    "cpu_limit": 0.5,        # cores max
    "memory_limit": 128,     # Mo
    "timeout": 5             # secondes
}

# Créer un nestlock
sandbox = Nestlock(config=cfg)

# Code à exécuter
code = "print('Hello depuis sandbox')"

# Vérif éthique et exécution
EthicGuard().assert_safe_code(code)
result = sandbox.run(code)

print(result.stdout)


---

🧱 Structure

src/zoran_nestlock/
  __init__.py
  nestlock.py        # moteur principal sandbox
  limits.py          # gestion limites CPU/RAM/E/S
  ethics.py          # garde-fous éthiques
  cli.py             # interface ligne de commande
tests/
  test_basic.py
pyproject.toml
.gitignore
LICENSE
README.md


---

🧪 Tests

pytest -q


---

🔐 Éthique

Ce dépôt applique le principe vivant > humain.
Tout code exécuté via NESTLOCK©® est filtré et validé par le module EthicGuard avant exécution.


---

📜 Licence

MIT — voir LICENSE.


---

Auteur : Frédéric Tabary — Institut IA
Contact : 0645605023 — Canada, Montréal, France
INSTITUT🦋 IA INC., 7100-380, rue Saint-Antoine Ouest, Montréal (Québec) H2Y 3X7.

---

Veux-tu que je te prépare aussi, comme pour `zoran-4champs-core`, **tout le code source minimal** (`nestlock.py`, `limits.py`, `ethics.py`, `cli.py`, tests, `.gitignore`, `pyproject.toml`) pour que `zoran-nestlock` soit directement exécutable et testable ?  
Ça permettrait que tu colles tout en une fois et que ça tourne directement.

