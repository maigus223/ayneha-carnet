# AYNEHA Carnet

Petit carnet de notes **hors-ligne**, 100 % interface AYNEHA (zéro caractère latin dans l'interface, sauf l'écran Confidentialité).
Version 1.2.0 - développé par MAIGUS, avec l'aide d'outils d'IA (Claude, Anthropic).

## Licences

- Code : GPL v3 ou ultérieure (fichier `LICENSE`, en-têtes SPDX dans chaque fichier source).
- Police AYNEHA (`ayneha_pro.ttf`) : SIL Open Font License 1.1 (fichier `OFL.txt`). Nom et logo AYNEHA réservés.
- Logos et textes : CC BY-SA 4.0.
- Code source : github.com/maigus223/ayneha-carnet

## Stack

- **Kotlin** + **Jetpack Compose**
- **Room** (SQLite local)
- Police `ayneha_pro.ttf` (v4.0 : plage U+10FF7C-U+10FFDD ; les anciennes notes en U+E000-E061 sont converties au lancement)
- Mots AYNEHA (menus, boutons, messages, jours, mois) repris du lexique 04 de l'auteur (« LEXIQUE-GLOBAL-LATIN-SONGHAY-04-AYNEHA »), v1.2.0
- Partage = **JPG uniquement** (les autres applications ne lisent pas les glyphes AYNEHA)

## Clavier

Le Carnet n'embarque plus de clavier à l'écran : il utilise le **clavier AYNEHA officiel** (le même que AYNEHA Keyboard 2.5.0, dont le code est inclus ici sous `com.ayneha.keyboard` pour éviter d'avoir deux claviers). Activer "AYNEHA Carnet" dans les réglages Android, puis le choisir comme clavier.

Chaque glyphe est inséré sous la forme RLO + glyphe + PDF (pur RTL). Pour que l'effacement reste toujours lettre par lettre, de droite à gauche, les champs du Carnet répartissent la saisie à travers `AynehaRtlTransformation` (`util/AynehaRtl.kt`) : après chaque modification, toute enveloppe abîmée (RLO ou PDF orphelin, moitié de glyphe) est réparée ou retirée.

## Version 1.3.0 - aide à la saisie (22 déc. 2026)

1. **Aide à la saisie** : pendant la frappe en AYNEHA, la barre au-dessus des touches propose jusqu'à 3 mots AYNEHA qui commencent par le mot en cours (le meilleur au milieu, en orange ; le 2e à droite, le 3e à gauche). Seulement en AYNEHA, sans traduction : on apprend et on retient les mots en AYNEHA. On touche un mot : il remplace le mot en cours, suivi d'une espace. Dès qu'on ne tape plus, la barre montre de nouveau les réglages et les claviers.
2. **Mots** : 1 184 mots AYNEHA, les mêmes que AYNEHA Dico (ayneha.org), dans `app/src/main/assets/ayneha_mots.tsv`. Pour mettre la liste à jour après un changement du dictionnaire : `node outils/gen_mots.js <dossier du site> app/src/main/assets/ayneha_mots.tsv`.
3. **Dictionnaire personnel** : chaque mot AYNEHA tapé (2 lettres ou plus) s'ajoute tout seul au dictionnaire personnel, et les mots les plus utilisés sont proposés en premier. Appui long sur un mot appris proposé : il est retiré. Réglages, « Mon dictionnaire » : nombre de mots appris et bouton « Effacer mon dictionnaire » (avec confirmation). Gardé dans un fichier privé du téléphone (`mots_perso.tsv`), 5 000 mots au plus.
4. **Vie privée** : tout se fait dans le téléphone, rien de ce qui est tapé n'est envoyé. Dans les champs de mot de passe, rien n'est proposé ni appris.
5. Code : `AynehaSuggestions.kt` (mot en cours, propositions, dictionnaire personnel), `AynehaToolbarView.kt` (barre), `AynehaInputMethodService.kt` (branchement), `SettingsActivity.kt` (Mon dictionnaire). Tests : `AynehaSuggestionsTest` (7 tests).
6. Version : `versionName` 1.3.0, `versionCode` 4.
7. **Raccourcis retirés de la barre** : la roue des réglages et les raccourcis symboles, chiffres et lettres sont retirés ; la barre au-dessus des touches sert seulement à l'aide à la saisie (vide quand aucun mot n'est en cours, sans changer la hauteur du clavier). Chaque page reste accessible par les touches du clavier (`؟321`, `=\<`, `IEA`, emoji). Les réglages du clavier s'ouvrent depuis les réglages de Carnet (bouton ⌨️ ⚙️ en bas).
8. **Correction** : le mot en cours est calculé à partir du texte lu avant chaque frappe, plus ce que le clavier écrit. Dans les champs Jetpack Compose (comme AYNEHA Carnet), la lettre tout juste écrite n'apparaît qu'un peu plus tard dans le champ : l'aide à la saisie ne s'affichait pas.

## Plage Unicode

Les glyphes AYNEHA sont dans le plan 16 (U+10FF7C-U+10FFDD) : chaque glyphe occupe **deux** unités UTF-16 (paire de substitution). Le code ne doit donc jamais utiliser `length`, `[i]`, `substring`, `reversed()` ou `takeLast` sur du texte AYNEHA (utiliser les points de code). Les notes enregistrées avec l'ancienne plage sont converties automatiquement au premier lancement (`PlaneMigration`), ainsi que les sauvegardes importées.

## Règles respectées

| Règle | Implémentation |
|-------|----------------|
| Zéro latin UI | `AynehaStrings.kt` |
| Pas de Gras | `FontWeight.Normal` partout |
| RTL + ancrage droite | `TextDirection.Rtl` + `TextAlign.Right` |
| Titre obligatoire | `NoteEditorViewModel.save()` refuse titre vide |
| Partage | `NoteImageExporter` -> JPG -> `ACTION_SEND` |

## Ouvrir dans Android Studio

1. File -> Open -> dossier `ayneha_carnet`
2. Sync Gradle
3. Lancer sur émulateur / appareil (API 26+)
