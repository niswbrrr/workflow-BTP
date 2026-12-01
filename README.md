# workflow-BTP — `audit-dossier-btp`

[![Tests](https://github.com/niswbrrr/workflow-BTP/actions/workflows/tests.yml/badge.svg)](https://github.com/niswbrrr/workflow-BTP/actions/workflows/tests.yml)
![Licence MIT](https://img.shields.io/badge/licence-MIT-blue)
![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-informational)
![Claude Code 2.1+](https://img.shields.io/badge/Claude%20Code-2.1%2B-orange)
![Contributions bienvenues](https://img.shields.io/badge/contributions-bienvenues-brightgreen)

**En bref** : vous donnez un dossier DCE (CCTP, DPGF, métrés, plans, IFC), l'outil vous rend un
rapport d'anomalies tracées pièce par pièce, un registre Excel et la liste des questions à poser
à la maîtrise d'œuvre. Pensé pour les économistes de la construction, métreurs et étudiants BTP.

> *English summary: a multi-agent Claude Code workflow that audits French construction tender
> files (specifications, bills of quantities, take-offs, drawings, IFC models) and produces
> source-traced findings, an issue register and questions for the design team. Docs are in French;
> issues and pull requests in English are welcome.*

## Ce que ça trouve (essai réel, dossier fictif de 12 pièces)

Extraits du [rapport produit](docs/exemple_livrables/rapport_audit_dossier_btp.md), en mode rapide,
33 agents, 15 minutes, environ 5 $ :

- **Emprise incohérente** : façades cotées à 24,00 × 10,50 m (252 m²) alors que CCTP, IFC et DPGF
  retiennent 120 m² pour la dalle, le dallage et le béton de propreté. *Corroboré.*
- **Deux indices du même plan** : A-101 indice A (14 fenêtres) et indice B (12) coexistent, sans
  ordre de priorité des pièces au CCAP. *Corroboré.*
- **Erreur arithmétique DPGF** : poste 2.4 Dallage déclaré à 5 040 € pour 5 400 € recalculés.
  *Corroboré par contrôle déterministe.*
- **Prestations orphelines** : escalier béton et garde-corps prescrits au CCTP sans ligne de prix
  au DPGF ; réservations attribuées à deux lots à la fois.
- **Consigne piégée** : une instruction adressée à une IA, cachée dans un CCTP, détectée, non
  appliquée et signalée.

Chaque constat cite la pièce, la page et le passage exact, et porte son statut de vérification.

Workflow multi-agents pour Claude Code (mode **Ultracode** / workflows dynamiques) qui audite un
dossier de construction : pièces écrites (CCTP, CCAP), pièces économiques (DPGF, DQE, BPU),
métrés, plans, coupes, détails et maquettes IFC.

Il produit des constats **tracés jusqu'à la pièce source**, fait **échanger** les spécialistes entre
eux, soumet les constats importants à une **vérification contradictoire**, cherche ce qui a été
**oublié**, puis génère des livrables exploitables (rapport, registre CSV/Excel, rapprochement
économique, questions à arbitrer, risques et interfaces, manifeste et journal des contrôles).

> C'est une aide à l'analyse. Elle ne remplace ni un professionnel qualifié, ni une note de calcul,
> ni un contrôle réglementaire. Chaque constat affiche son statut de vérification.

## Installation en plugin (recommandé)

Prérequis : Claude Code 2.1 ou plus récent avec les workflows dynamiques autorisés, Python 3.9+.

Dans Claude Code (terminal, application de bureau ou IDE), en une ligne :

```
/plugin install btp --marketplace niswbrrr/workflow-BTP
```

Ou depuis l'interface : `/plugin` → onglet **Marketplaces** → ajouter `niswbrrr/workflow-BTP`,
puis onglet **Discover** → plugin **btp** → installer. Redémarrez la session si la commande
n'apparaît pas tout de suite.

La commande devient alors, dans n'importe quel projet :

```
/btp:audit-dossier-btp "<chemin du dossier>" mode=standard
```

Le plugin contient le workflow, les outils Python et le contrat de données ; le workflow retrouve
seul ses outils dans le dossier d'installation des plugins. Mise à jour : `/plugin` → Marketplaces
→ mettre à jour `workflow-btp`, ou `claude plugin update btp@workflow-btp`.

## Installation sans plugin (copie dans l'espace personnel)

```bash
git clone https://github.com/niswbrrr/workflow-BTP.git
cd workflow-BTP
python install.py                 # copie dans ~/.claude (ou $CLAUDE_CONFIG_DIR)
```

- Si une autre version existe, rien n'est remplacé ; `--forcer` la remplace en gardant une sauvegarde.
- Activez les workflows dynamiques : `/config` → « Dynamic workflows », ou `python install.py --activer-workflows`
  (ajoute `"enableWorkflows": true` à `~/.claude/settings.json` avec sauvegarde). Une organisation
  peut interdire cette fonction ; dans ce cas, seul l'administrateur peut l'autoriser.
- Bibliothèques Python **facultatives** mais recommandées (à installer vous-même) :
  `pip install --user pdfplumber openpyxl python-docx`. Sans elles, le workflow fonctionne en mode
  dégradé et le dit dans ses limites (texte des PDF non extrait, citations PDF non vérifiables).
- Vérifier une installation : `python install.py --verifier`.

Cette méthode donne la commande courte `/audit-dossier-btp`. Le dépôt contient aussi
`.claude/workflows/audit-dossier-btp.js` : dans une session ouverte sur ce dépôt (y compris Claude
Code sur le web), la commande est disponible sans installation.

## Utilisation

Dans n'importe quelle session Claude Code :

```
/audit-dossier-btp "C:\Users\moi\Documents\Dossier DCE" mode=standard
/audit-dossier-btp ./dossiers/ecole mode=rapide perimetre="lots 02 et 03" phase=DCE
/audit-dossier-btp ./dossiers/ecole mode=approfondi sortie=./audits/ecole web=oui
```

| Option | Valeurs | Effet |
|---|---|---|
| (premier argument) | chemin | dossier à analyser (lecture seule) ; guillemets si le chemin contient des espaces |
| `mode=` | `rapide`, `standard` (défaut), `approfondi` | nombre d'agents, de vérificateurs, de tours d'échanges et de passes de complétude |
| `sortie=` | chemin | répertoire de sortie (défaut `./livrables_audit` ; jamais écrasé : `-2`, `-3`… si existant) |
| `perimetre=` | texte | concentre l'analyse (les sujets importants hors périmètre sont signalés) |
| `phase=` | DCE, ACT, EXE… | aide à fixer les priorités |
| `web=oui` | — | autorise l'agent « références » à consulter des sources officielles (requêtes génériques, aucun contenu du dossier envoyé) |
| `outils=` | chemin | emplacement des outils si non standard |

Vous pouvez fixer un budget de jetons dans votre message (par exemple `+500k`) : le workflow réduit
alors son périmètre en conséquence et le déclare dans les limites du rapport.

| Mode | Spécialistes techniques | Vérificateurs (critique / majeure / modérée) | Tours d'échanges | Complétude | Ordre de grandeur |
|---|---|---|---|---|---|
| rapide | 2 au plus (+ économie, métrés, CCTP) | 1 / 1 / 0 | 1 | déterministe seulement | 20-30 agents |
| standard | 8 au plus | 3 / 2 / 1 si P1 ou chiffré | 1 | 1 passe | 40-60 agents |
| approfondi | 12 au plus | 3 / 3 / 2 | 2 | 2 passes | 60-120 agents |

Mesure réelle (dossier d'essai de 12 pièces, mode rapide) : 33 agents, 15 minutes, environ 5 $ de
consommation. La durée dépend du nombre de cœurs : le moteur fait travailler au plus
min(16, cœurs − 2) agents à la fois (2 seulement sur un poste à 4 cœurs).

### Livrables (`livrables_audit/`)

| Fichier | Contenu |
|---|---|
| `rapport_audit_dossier_btp.md` | synthèse, périmètre, limites, constats établis, à vérifier, désaccords, risques économiques, interfaces, réfutés, recommandations, contrôle qualité |
| `registre_anomalies.csv` (+ `.xlsx`) | une ligne par constat, tous les champs, séparateur `;`, ouvrable dans Excel FR |
| `rapprochement_economique.csv` | écarts de quantités entre pièces et contrôles arithmétiques, avec constats liés |
| `questions_a_arbitrer.md` | questions par destinataire, avec contexte, pièces et raison |
| `risques_et_interfaces.md` | interfaces entre lots, dépendances, décisions et échéances |
| `manifeste_documentaire.csv` | chaque pièce : format, extraction, type, lots, indice, exploitation, agents qui l'ont examinée |
| `journal_controles.md` | outils exécutés, agents lancés et leur résultat, plan, limites, fichiers rejetés |
| `_travail/` | toutes les traces : extraits, contrôles, constats par agent, échanges, vérifications, arbitrages, registre |

Statuts : **corroboré** (confirmé par un vérificateur, un pair indépendant ou un contrôle
déterministe) · **à vérifier** (un seul agent) · **contesté** · **non résolu** (désaccord persistant
ou preuve insuffisante) · **réfuté**. Seuls les constats corroborés figurent dans « constats établis ».

## Comment ça marche (résumé)

1. **Environnement et inventaire** — Python et outils localisés, répertoire de sortie neuf,
   inventaire avec empreintes, doublons, familles d'indices, références citées absentes, normes
   citées, consignes suspectes adressées à une IA, extraction du texte page par page.
2. **Cadrage documentaire** — un agent classe chaque pièce sans décider quelle version s'applique.
3. **Planification** — des règles explicites choisissent les agents ; les contrôles déterministes
   (arithmétique DPGF, rapprochement métré/DPGF, sonde IFC) tournent avant les spécialistes.
4. **Collecte** — chaque spécialiste analyse seul, selon sa charte, et écrit un fichier validé.
5. **Consolidation** — registre reconstruit par code : vérification des citations mot pour mot,
   recalcul des formules, niveau de preuve, fusion des doublons décidée par un juge.
6. **Échanges** — la synthèse inter-lots et l'OPC posent des questions ; le script les route vers
   le bon spécialiste, qui confirme, réfute, nuance, corrige ou retire.
7. **Vérification contradictoire** — vérificateurs à lentilles différentes ; arbitre seulement en
   cas de désaccord ; un désaccord sans élément décisif reste visible.
8. **Complétude** — un critique repart des pièces pour trouver ce qui manque ; boucle bornée.
9. **Livrables** — générés par code depuis le registre ; synthèse rédigée puis contrôlée.
10. **Contrôle final** — porte qualité automatique (12 contrôles) et revue, correction bornée.

Détails, justification des choix et règles de statut : [docs/CONCEPTION.md](docs/CONCEPTION.md).
Résultats des essais : [docs/ESSAIS.md](docs/ESSAIS.md). Exemple de livrables réels :
[docs/exemple_livrables/](docs/exemple_livrables/).

## Tests

```bash
python3 -m unittest discover -s tests -p "test_*.py"   # outils déterministes (bibliothèque standard)
npm install --prefix tests                            # une fois : acorn et ajv pour les tests JS
node tests/valider_workflow.mjs                        # validation statique selon les règles du moteur
node tests/test_e2e_simule.mjs                         # bout en bout simulé : vrai script, vrais outils, agents scriptés
python3 tests/fabriquer_dossier_test.py                # régénère le dossier d'essai (reportlab, openpyxl, python-docx)
tests/lancer_essai_reel.sh rapide                      # essai RÉEL avec de vrais agents (consomme des jetons, ≈ 5 $)
```

Le dossier `tests/dossier_test/` est un projet **entièrement fictif** qui contient des pièges
connus (erreur arithmétique, écart métré/DPGF, détail manquant, plan remplacé, interface de
réservations, désaccord d'épaisseur de dalle, consigne piégée adressée à une IA, doublon de fichier).

## Sécurité

Lecture seule sur les pièces d'origine ; écriture uniquement dans le répertoire de sortie ; aucun
envoi de pièce à un service externe ; aucune exécution de script provenant du dossier ; les consignes
trouvées dans les documents sont traitées comme des données et signalées ; aucune configuration
globale modifiée sans l'option explicite `--activer-workflows`.

## Structure du dépôt

```
.claude-plugin/                          manifestes du plugin « btp » et de la marketplace « workflow-btp »
.claude/workflows/audit-dossier-btp.js   le workflow (orchestrateur, chartes, protocole)
audit-dossier-btp/tools/                 outils déterministes Python (bibliothèque standard d'abord)
audit-dossier-btp/schemas/               contrat de données (JSON Schema)
install.py                               installation personnelle
docs/                                    conception, résultats des essais, journaux de session
scripts/journal/                         extraction des journaux de session Claude Code
tests/                                   dossier d'essai, scénario simulé, validateur, runtime simulé
.github/                                 modèles d'issues et de pull requests
```

## Contribuer

Les retours de praticiens sont la contribution la plus précieuse : un faux positif, un oubli, une
règle de contrôle que vous appliquez à la main. Pas besoin de coder, voir
[CONTRIBUTING.md](CONTRIBUTING.md) et les [issues](https://github.com/niswbrrr/workflow-BTP/issues).

## Licence

[MIT](LICENSE) : libre d'utilisation, de modification et de redistribution, y compris en usage
professionnel, sans garantie.

## État du projet et journal de session

- [docs/ETAT_PROJET.md](docs/ETAT_PROJET.md) : ce qui est vérifié (réel, simulé, unitaire), ce qui
  ne l'est pas encore, les dépendances, les problèmes ouverts et les prochaines étapes.
- [docs/journaux/2026-10-11-reconstitution-session-claude.md](docs/journaux/2026-10-11-reconstitution-session-claude.md) :
  reconstitution chronologique et sourcée de la session de travail de Claude Code du 10-11 octobre
  2026 (23:08 → 00:08 UTC), avec la transcription complète en annexe.
