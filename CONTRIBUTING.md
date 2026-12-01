# Contribuer à workflow-BTP

Merci de votre intérêt. Ce projet s'adresse d'abord aux économistes de la construction, métreurs,
conducteurs de travaux et étudiants BTP. **Vous n'avez pas besoin d'être développeur pour aider.**

## Contributions sans code (les plus utiles)

- **Signaler un faux positif ou un oubli** : le workflow a relevé une anomalie qui n'en est pas une,
  ou a manqué une erreur évidente ? Ouvrez une issue « Bug / résultat incorrect ».
- **Proposer une règle métier** : un contrôle que vous faites à la main sur chaque DPGF, CCTP ou
  métré et que l'outil devrait faire (cohérence d'unités, postes souvent oubliés, interfaces entre
  lots…). Ouvrez une issue « Idée ».
- **Partager une pièce d'essai anonymisée** : un extrait de DPGF ou de CCTP sans nom de client,
  d'adresse ni de prix confidentiels, avec le piège qu'il contient.
- **Améliorer la documentation** : une phrase peu claire, un exemple manquant, une faute.

> Ne publiez jamais de pièce d'un dossier réel sans l'accord de son propriétaire. En cas de doute,
> décrivez le cas en mots plutôt que de joindre le fichier.

## Contributions de code

1. Forkez le dépôt et créez une branche (`git checkout -b ma-modification`).
2. Les outils Python (`audit-dossier-btp/tools/`) n'utilisent que la bibliothèque standard ;
   les dépendances externes (pdfplumber, openpyxl, python-docx) restent facultatives.
3. Lancez les tests avant d'ouvrir la pull request :

   ```bash
   python3 -m unittest discover -s tests -p "test_*.py"
   npm install --prefix tests
   node tests/valider_workflow.mjs
   node tests/test_e2e_simule.mjs
   ```

4. Ajoutez un test pour tout nouveau contrôle déterministe.
5. Décrivez dans la pull request ce qui change et pourquoi, en français ou en anglais.

## Style

- Code, messages et documentation en français (noms de variables compris), comme le reste du dépôt.
- Un constat produit par l'outil doit toujours être tracé jusqu'à sa pièce source.
- Pas de résultat présenté comme vérifié sans preuve : voir les statuts dans le README.
