<a id="haut"></a>

<a href="https://ko-fi.com/ondeaweb" title="Ouvrir ma boutique Ko-fi (nouvel onglet)"><img src="img/formateur-jean-claude-lugo.webp" alt="Portrait de Jean-Claude Lugo, formateur DWWM, TSSR et MNUM" width="170" align="right"></a>

<sub>GUIDE DE CONSTRUCTION · PAS À PAS</sub>

# Ondea Budget Plus

**Construire l’application dans l’ordre, fichier par fichier. À chaque étape, la page s’ouvre dans le navigateur et vous montre un résultat qui fonctionne, avec la capture d’écran à obtenir.**

| | |
|---|---|
| **Dans l’ordre** | 30 étapes, un fichier à la fois, de la page vide à l’application complète. |
| **Toujours fonctionnel** | À chaque étape, la page s’ouvre sans erreur bloquante. |
| **Vérifiable** | Une capture d’écran du résultat attendu pour chaque fichier. |
| **Sans serveur** | Un double-clic sur index.html suffit : aucune installation. |

**Ondea Web Studio** · Fait sur mesure, avec soin · Édition décembre 2026

> 🛒 [Ma boutique Ko-fi](https://ko-fi.com/ondeaweb)

---

<a id="bienvenue"></a>

## Bienvenue !

*Ce guide vous fait construire Ondea Budget Plus, un fichier après l’autre.*

Ondea Budget Plus est une application qui s’ouvre dans le navigateur, **sans serveur et sans installation**. Elle est faite de **29 fichiers de code** (1 page HTML, 16 feuilles de style CSS, 12 fichiers JavaScript), plus quelques fichiers pour la lancer comme un logiciel sous Windows.

Ce guide vous les fait ajouter **dans un ordre précis** : à chaque étape, vous ouvrez la page et vous comparez avec la capture d’écran. Si c’est identique, vous passez à l’étape suivante.

### Sommaire

1. [Préparer le dossier](#ch-1)
2. [La page et ses fondations](#ch-2)
3. [Le moteur de l’application](#ch-3)
4. [Les couches de design](#ch-4)
5. [Les modules du budget](#ch-5)
6. [Le confort](#ch-6)
7. [Lancer comme un logiciel](#ch-7)
8. [Le test de bout en bout](#ch-8)
9. [Que faire si… ?](#ch-9)

### Comment lire ce guide

> **📝 À faire**
>
> Les gestes à réaliser, dans l’ordre.

> **✅ Vérifier**
>
> Ce que vous devez voir avant de passer à la suite.

> **💡 Exemple**
>
> Ce qu’il faut taper pour obtenir la même capture.

> **⚠️ Attention**
>
> Un point important à ne pas oublier.

---

<a id="ch-1"></a>

## 1. Préparer le dossier

*Créer les dossiers vides et comprendre la méthode.*

Vous avez besoin de l’archive de l’application (elle contient tous les fichiers terminés), d’un navigateur récent (**Chrome** ou **Edge**) et, si vous voulez lire le code, d’un éditeur comme **Visual Studio Code**.

#### À faire

1. Extrayez l’archive dans un dossier à part, par exemple **Documents\archive-budget-plus** : c’est votre **réserve** de fichiers.
2. Créez un nouveau dossier vide nommé **budget-plus** : c’est là que vous allez construire l’application.
3. Dans **budget-plus**, créez quatre dossiers vides : **css**, **js**, **ressources** et **sauvegarde-json**. Dans **ressources**, créez un dossier **icone**.

```text
budget-plus/
├── css/
├── js/
├── ressources/
│     └── icone/
└── sauvegarde-json/
```

#### La méthode : pourquoi cet ordre ?

La page **index.html** (étape 1) contient déjà les 28 lignes qui chargent tous les autres fichiers. Tant qu’un fichier n’existe pas encore, le navigateur **l’ignore simplement** et affiche le reste. Chaque fichier ajouté se « branche » donc tout seul, sans rien modifier d’autre.

| Règle | Pourquoi |
|---|---|
| **Le style de base avant le reste** | Sans lui, la page est un texte brut. Avec lui, tout le reste a déjà un aspect correct. |
| **Le moteur (JavaScript) tôt** | Dès l’étape 6, l’application fonctionne de bout en bout : compte, dépenses, calculs. |
| **Les couches de design ensuite** | Chaque feuille de style ajoute des finitions que l’on voit immédiatement sur le tableau de bord. |
| **Chaque module : son JavaScript, puis son style** | On voit d’abord la fonction apparaître, puis prendre sa forme définitive. |

> **⚠️ Attention**
>
> - Copiez chaque fichier **tel quel**, sans le modifier, et respectez exactement son nom (accents, tirets, minuscules).
> - Jusqu’à la dernière étape, la console du navigateur (touche <kbd>F12</kbd>) affiche des lignes rouges **ERR_FILE_NOT_FOUND** pour les fichiers pas encore copiés : c’est normal.
> - Les captures ont été prises le 29 novembre 2026 (le 1er décembre 2026 pour les étapes 20 et 21, le 2 décembre 2026 pour les étapes 22, 23, 28 et 29) avec le compte d’exemple de Sophie : vos dates et vos montants peuvent être différents.

<a id="ch-2"></a>

## 2. La page et ses fondations

*La page HTML, le style de base et les polices.*

<a id="etape-1"></a>

### Étape 1 · `budget-plus/index.html`

<sub>239 lignes · 16 Ko · Chargé par : c’est la page elle-même</sub>

*La page de l’application : la structure de l’écran de connexion, du menu, de la barre du haut et des fenêtres. Elle charge ensuite tous les autres fichiers.*

**Ce qu’il contient :** l’écran de connexion, le menu latéral vide, la barre du haut (recherche, A− / A+, contraste, thème, alertes), la zone principale et, tout en bas, les 28 lignes qui chargent les styles et les scripts.

#### À faire

1. Copiez le fichier **index.html** de l’archive dans le dossier **budget-plus**.
2. Faites un double-clic sur **index.html** : la page s’ouvre dans votre navigateur.

#### Résultat attendu

[![Page brute de l’étape 1 : texte noir sur fond blanc et grand cercle noir](img/g00.webp)](img/g00.webp)

<sub>*Étape 1 : la page brute, sans aucun style. Le grand cercle noir est l’icône de déconnexion, pas encore dimensionnée.*</sub>

> **✅ Vérifier**
>
> - Le titre « Ondea Budget Plus » et le mot « Chargement… » sont visibles.
> - La page est blanche, le texte est en noir : c’est normal, aucun style n’est encore chargé.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-2"></a>

### Étape 2 · `budget-plus/css/ondea-core.css`

<sub>1685 lignes · 210 Ko · Chargé par : index.html, ligne 46</sub>

*Le système de design « Obsidienne & Or » : couleurs, thème sombre et clair, boutons, champs, panneaux, menu, tableaux et fenêtres.*

**Ce qu’il contient :** les variables de couleurs et de tailles, la mise en page générale et les styles de tous les éléments communs.

#### À faire

1. Copiez le fichier **ondea-core.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 2 : fond sombre et boîte de chargement bordée d’or au centre](img/g01.webp)](img/g01.webp)

<sub>*Étape 2 : le fond sombre et la boîte de connexion dorée apparaissent.*</sub>

> **✅ Vérifier**
>
> - Le fond est sombre et la boîte de connexion est centrée, avec une bordure dorée.
> - Le texte utilise encore une police de remplacement : les vraies polices arrivent à l’étape suivante.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-3"></a>

### Étape 3 · `budget-plus/css/fonts.css`

<sub>35 lignes · 315 Ko · Chargé par : index.html, ligne 44</sub>

*Les polices de caractères, intégrées dans le fichier : Playfair Display (titres), Atkinson Hyperlegible (textes) et JetBrains Mono (chiffres).*

**Ce qu’il contient :** les polices elles-mêmes, écrites sous forme de texte codé. C’est pour cela que le fichier est lourd. Il ne faut jamais l’ouvrir pour le modifier.

#### À faire

1. Copiez le fichier **fonts.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 3 : la boîte de chargement avec le titre en police à empattements](img/g02.webp)](img/g02.webp)

<sub>*Étape 3 : le titre prend la police Playfair Display, les textes la police Atkinson Hyperlegible.*</sub>

> **✅ Vérifier**
>
> - Le titre « Ondea Budget Plus » est écrit dans une police à empattements élégante.
> - L’application fonctionne même sans Internet : les polices sont dans le dossier.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="ch-3"></a>

## 3. Le moteur de l’application

*Les trois fichiers JavaScript qui font tout fonctionner.*

<a id="etape-4"></a>

### Étape 4 · `budget-plus/js/utils.js`

<sub>420 lignes · 29 Ko · Chargé par : index.html, ligne 213</sub>

*Une boîte à outils de petites fonctions utilisées partout : trouver un élément de la page, écrire un montant en euros, une date, créer un identifiant, dessiner les icônes.*

**Ce qu’il contient :** les fonctions de formatage (`fmtMoney`, `fmtDate`…), les icônes SVG et les fonctions de téléchargement. Il doit être chargé en premier.

#### À faire

1. Copiez le fichier **utils.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Ouvrez la console avec <kbd>F12</kbd>, onglet **Console**, tapez `fmtMoney(1234.5)` et validez avec <kbd>Entrée</kbd>.

#### Résultat attendu

[![Étape 4 : écran identique à l’étape 3](img/g03.webp)](img/g03.webp)

<sub>*Étape 4 : l’écran ne change pas, c’est normal. Le fichier prépare des outils pour la suite.*</sub>

> **✅ Vérifier**
>
> - L’écran est identique à l’étape 3.
> - Dans la console, `fmtMoney(1234.5)` répond `"1 234,50 €"`.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-5"></a>

### Étape 5 · `budget-plus/js/charts.js`

<sub>420 lignes · 28 Ko · Chargé par : index.html, ligne 215</sub>

*Les graphiques, dessinés « à la main » sans aucune bibliothèque externe : courbes, barres et anneau de répartition.*

**Ce qu’il contient :** les fonctions `lineChart`, `barChart` et l’anneau, qui suivent automatiquement le thème clair ou sombre.

#### À faire

1. Copiez le fichier **charts.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Dans la console, tapez `typeof barChart` et validez.

#### Résultat attendu

[![Étape 5 : écran identique à l’étape 3](img/g04.webp)](img/g04.webp)

<sub>*Étape 5 : l’écran ne change toujours pas. Les graphiques serviront au tableau de bord.*</sub>

> **✅ Vérifier**
>
> - L’écran est identique à l’étape 3.
> - Dans la console, `typeof barChart` répond `"function"`.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-6"></a>

### Étape 6 · `budget-plus/js/budget-plus.js`

<sub>1437 lignes · 124 Ko · Chargé par : index.html, ligne 217</sub>

*Le cœur de l’application : création du compte et connexion, menu, tableau de bord, dépenses, catégories, budget de départ, bilan, compte, sauvegarde, calculs et alertes.*

**Ce qu’il contient :** toutes les pages, l’enregistrement des données dans le navigateur, le mot de passe protégé, les boutons A− / A+, le thème et le contraste.

#### À faire

1. Copiez le fichier **budget-plus.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Le formulaire de création de compte apparaît. Remplissez-le (voir l’exemple ci-dessous) et cliquez sur **Créer mon compte**.
4. Allez dans **Ajouter une dépense** et notez trois dépenses : **800** en Loyer habitation, **126,40** en Alimentation, **60** en Transports.

#### Résultat attendu

[![Étape 6 : formulaire de création du compte](img/g05.webp)](img/g05.webp)

<sub>*Étape 6, première capture : le formulaire de création du compte.*</sub>

[![Étape 6 : tableau de bord avec les cartes chiffres calculées](img/g06.webp)](img/g06.webp)

<sub>*Étape 6, seconde capture : le tableau de bord fonctionne déjà, avec les calculs à jour.*</sub>

> **✅ Vérifier**
>
> - Le compte se crée, le tableau de bord s’affiche, et le reste du mois se calcule tout seul.
> - Les menus mènent bien à chaque page.
> - Le design n’est pas encore fini : la cloche « À surveiller » est trop grande, les cartes manquent de finition. Les étapes 7 à 12 s’en chargent.

> **💡 Exemple**
>
> Pour obtenir les mêmes captures : foyer **Foyer Martin**, prénom **Sophie**, identifiant **sophie.martin**, un mot de passe de 6 caractères minimum, et un budget de départ de **2500**.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="ch-4"></a>

## 4. Les couches de design

*Six feuilles de style, du plus général au plus précis.*

À partir d’ici, l’application fonctionne. Chaque feuille de style ajoute une couche de finition. Pour comparer, ouvrez à chaque fois le **Tableau de bord**.

<a id="etape-7"></a>

### Étape 7 · `budget-plus/css/ondea-premium.css`

<sub>671 lignes · 73 Ko · Chargé par : index.html, ligne 48</sub>

*Les couches visuelles premium : fond d’icônes animées discrètes, reflets et effets au survol.*

**Ce qu’il contient :** les animations douces du fond, les effets lumineux des cartes et des boutons.

#### À faire

1. Copiez le fichier **ondea-premium.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 7 : tableau de bord avec les reflets premium](img/g07.webp)](img/g07.webp)

<sub>*Étape 7 : le changement est discret, surtout dans le menu latéral et les reflets des cartes.*</sub>

> **✅ Vérifier**
>
> - L’écran ressemble beaucoup à l’étape 6 : c’est normal, cette couche ajoute surtout des effets au survol et un fond animé très discret.
> - Passez la souris sur une carte : elle réagit avec un léger effet lumineux.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-8"></a>

### Étape 8 · `budget-plus/css/ondea-crm.css`

<sub>1271 lignes · 170 Ko · Chargé par : index.html, ligne 50</sub>

*Les composants hérités d’Ondea CRM : cartes chiffres, listes, étiquettes, encadrés de message, graphiques et version mobile.*

**Ce qu’il contient :** les styles des alertes, des légendes, des étiquettes, des graphiques, et les règles pour les petits écrans.

#### À faire

1. Copiez le fichier **ondea-crm.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 8 : cartes chiffres affinées du tableau de bord](img/g08.webp)](img/g08.webp)

<sub>*Étape 8 : les montants des cartes s’affinent et leurs petits textes passent en police à chiffres.*</sub>

> **✅ Vérifier**
>
> - Les sous-textes des cartes (« novembre 2026 », « 3 dépense(s) ») sont écrits en police à chiffres.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-9"></a>

### Étape 9 · `budget-plus/css/etiquettes-lisibles.css`

<sub>203 lignes · 17 Ko · Chargé par : index.html, ligne 52</sub>

*Des étiquettes très lisibles : couleurs contrastées pour les états, horloge de l’écran de connexion.*

**Ce qu’il contient :** les couleurs des étiquettes en thème sombre, clair et en contraste élevé, et le style de la grande horloge.

#### À faire

1. Copiez le fichier **etiquettes-lisibles.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 9 : tableau de bord presque identique à l’étape 8](img/g09.webp)](img/g09.webp)

<sub>*Étape 9 : sur le tableau de bord, le changement est presque invisible.*</sub>

> **✅ Vérifier**
>
> - L’écran est presque identique à l’étape 8 : ce fichier règle surtout les étiquettes d’état et la grande horloge de l’écran de connexion, que vous verrez à l’étape 30.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-10"></a>

### Étape 10 · `budget-plus/css/ondea-prestige-2026.css`

<sub>734 lignes · 76 Ko · Chargé par : index.html, ligne 54</sub>

*La couche « Prestige 2026 » : la touche finale élégante sur les titres, les panneaux et le menu.*

**Ce qu’il contient :** les dégradés des titres, les ombres et les bordures des panneaux, les finitions du menu latéral.

#### À faire

1. Copiez le fichier **ondea-prestige-2026.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 10 : panneaux et menu avec ombres et bordures soignées](img/g10.webp)](img/g10.webp)

<sub>*Étape 10 : les titres, les panneaux et le menu reçoivent leurs finitions (ombres, bordures, dégradés).*</sub>

> **✅ Vérifier**
>
> - Les panneaux et les cartes ont des bordures et des ombres plus soignées.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-11"></a>

### Étape 11 · `budget-plus/css/espace-budget.css`

<sub>297 lignes · 42 Ko · Chargé par : index.html, ligne 56</sub>

*Les styles de l’espace budget : accueil, cartes du mois, sélecteur de mois, cases de chiffres et couleurs vert / orange / rouge.*

**Ce qu’il contient :** le bloc d’accueil, le sélecteur de mois, les cases « Déjà dépensé / Il me reste », les barres de progression colorées.

#### À faire

1. Copiez le fichier **espace-budget.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 11 : bloc d’accueil « Bonjour Sophie » et barre du mois verte](img/g11.webp)](img/g11.webp)

<sub>*Étape 11 : le bloc « Bonjour Sophie », le nom du mois et la barre verte prennent leur forme finale.*</sub>

> **✅ Vérifier**
>
> - « Bonjour Sophie, » est écrit en grand, dans un cadre, à côté de l’initiale dorée.
> - « Novembre 2026 » s’affiche en grand entre les flèches, et la barre du mois devient verte.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-12"></a>

### Étape 12 · `budget-plus/css/budget-plus.css`

<sub>136 lignes · 19 Ko · Chargé par : index.html, ligne 58</sub>

*Les compléments propres à Budget Plus : formulaire d’ajout de dépense, étiquettes de catégories, page des catégories, boutons A− / A+. Ce fichier a le dernier mot sur le design.*

**Ce qu’il contient :** le champ du montant en gros chiffres, les pastilles de catégories à choisir, les cartes de la page « Catégories ».

#### À faire

1. Copiez le fichier **budget-plus.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 12 : tableau de bord au design de base terminé](img/g12.webp)](img/g12.webp)

<sub>*Étape 12 : les derniers réglages (boutons A− / A+, espacements) ; le design de base est terminé.*</sub>

> **✅ Vérifier**
>
> - Ouvrez **Ajouter une dépense** : le montant s’écrit en gros chiffres et les catégories sont des pastilles colorées.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="ch-5"></a>

## 5. Les modules du budget

*La période réelle, le découvert, le budget total, les revenus, les montants à prévoir et les retraits d’argent.*

Chaque module ajoute une fonction sans toucher au reste. On ajoute d’abord son **JavaScript** (la fonction apparaît), puis son **style** (elle prend sa forme définitive).

<a id="etape-13"></a>

### Étape 13 · `budget-plus/js/periode-reelle.js`

<sub>221 lignes · 13 Ko · Chargé par : index.html, ligne 219</sub>

*La période réelle : jusqu’au 30 novembre 2026, l’application est en mode test ; à partir du 1er décembre 2026, les dépenses d’essai sont effacées une seule fois et le vrai budget commence.*

**Ce qu’il contient :** le bandeau « Mode test », le nettoyage automatique au 1er décembre 2026 et l’interdiction de saisir une date antérieure ensuite.

#### À faire

1. Copiez le fichier **periode-reelle.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 13 : bandeau doré « Mode test » en haut de la page](img/g13.webp)](img/g13.webp)

<sub>*Étape 13 : avant le 1er décembre 2026, un bandeau rappelle que l’on est en mode test.*</sub>

> **✅ Vérifier**
>
> - Avant le 1er décembre 2026, le bandeau doré « Mode test » s’affiche en haut de chaque page.
> - À partir du 1er décembre 2026, il disparaît et les dépenses d’essai sont effacées.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-14"></a>

### Étape 14 · `budget-plus/js/decouvert.js`

<sub>273 lignes · 18 Ko · Chargé par : index.html, ligne 221</sub>

*Le découvert autorisé : le panneau « Mon budget et mon découvert autorisé », le budget avec et sans découvert, les restes, les alertes et deux colonnes en plus dans le tableau des 12 mois.*

**Ce qu’il contient :** le calcul du découvert du mois, le panneau du tableau de bord, le formulaire de saisie et les alertes orange et rouge.

#### À faire

1. Copiez le fichier **decouvert.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Descendez un peu dans le tableau de bord jusqu’au nouveau panneau.

#### Résultat attendu

[![Étape 14 : panneau du découvert autorisé et son formulaire](img/g14.webp)](img/g14.webp)

<sub>*Étape 14 : le panneau du découvert et son formulaire apparaissent sur le tableau de bord.*</sub>

> **✅ Vérifier**
>
> - Le panneau affiche « Aucun découvert autorisé n’est enregistré ».
> - Le formulaire « Découvert autorisé par ma banque » est visible juste en dessous.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-15"></a>

### Étape 15 · `budget-plus/css/decouvert.css`

<sub>30 lignes · 2 Ko · Chargé par : index.html, ligne 60</sub>

*Le style du panneau du découvert : cases de chiffres, barre du découvert utilisé et message coloré.*

**Ce qu’il contient :** la grille des cinq cases, la légende sous la barre et les couleurs en contraste élevé.

#### À faire

1. Copiez le fichier **decouvert.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Tapez **400** dans « Découvert autorisé par ma banque » et cliquez sur **Enregistrer le découvert**.

#### Résultat attendu

[![Étape 15 : panneau du découvert avec les budgets avec et sans découvert](img/g15.webp)](img/g15.webp)

<sub>*Étape 15 : avec un découvert de 400 €, le panneau affiche les deux budgets totaux et la barre du découvert.*</sub>

> **✅ Vérifier**
>
> - « Budget total avec découvert » vaut **2 900,00 €** (2 500 € + 400 €).
> - L’étiquette verte « Dans mon budget » s’affiche en haut à droite du panneau.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-16"></a>

### Étape 16 · `budget-plus/js/budget-total.js`

<sub>131 lignes · 8 Ko · Chargé par : index.html, ligne 223</sub>

*La modification du budget total : le bloc « Modifier mon budget total sans découvert » de la page « Budget de départ », avec un aperçu immédiat.*

**Ce qu’il contient :** le formulaire, l’aperçu « sans découvert · découvert · total avec découvert », et le choix « seulement pour ce mois ».

#### À faire

1. Copiez le fichier **budget-total.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Ouvrez la page **Budget de départ** et descendez jusqu’au bloc « Modifier mon budget total sans découvert ».

#### Résultat attendu

[![Étape 16 : bloc « Modifier mon budget total sans découvert »](img/g16.webp)](img/g16.webp)

<sub>*Étape 16 : le nouveau bloc apparaît juste au-dessus du réglage du découvert.*</sub>

> **✅ Vérifier**
>
> - La ligne d’aperçu affiche « Sans découvert : 2 500,00 € · découvert : 400,00 € · total avec découvert : 2 900,00 € ».

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-17"></a>

### Étape 17 · `budget-plus/css/budget-total.css`

<sub>20 lignes · 2 Ko · Chargé par : index.html, ligne 62</sub>

*Le style du bloc « Modifier mon budget total » : séparation, petit titre avec icône et ligne d’aperçu.*

**Ce qu’il contient :** quelques règles simples, lisibles en sombre, en clair et en contraste élevé.

#### À faire

1. Copiez le fichier **budget-total.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 17 : bloc du budget total avec son icône crayon dorée](img/g17.webp)](img/g17.webp)

<sub>*Étape 17 : le bloc est séparé par un trait fin et son titre prend une icône dorée.*</sub>

> **✅ Vérifier**
>
> - Le titre « Modifier mon budget total sans découvert » a une petite icône crayon dorée.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-18"></a>

### Étape 18 · `budget-plus/js/revenus.js`

<sub>413 lignes · 25 Ko · Chargé par : index.html, ligne 225</sub>

*Les revenus du mois : plusieurs revenus rangés dans des catégories créées par l’utilisateur ; leur total devient le budget du mois.*

**Ce qu’il contient :** la gestion des catégories de revenus, les lignes de revenus, les totaux en direct, le choix « seulement pour ce mois » et la sauvegarde.

#### À faire

1. Copiez le fichier **revenus.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. En haut de la page **Budget de départ**, créez les catégories **Salaire** et **Allocations familiales**.
4. Indiquez **2200** en Salaire (précision : Salaire de Sophie), cliquez sur **Ajouter un revenu**, indiquez **300** en Allocations familiales (CAF), puis **Enregistrer mes revenus**.

#### Résultat attendu

[![Étape 18 : panneau « Mes revenus » sans mise en forme](img/g18.webp)](img/g18.webp)

<sub>*Étape 18 : le panneau « Mes revenus » fonctionne, mais sans son style : les boutons s’empilent.*</sub>

> **✅ Vérifier**
>
> - Les deux catégories sont créées et l’enregistrement affiche « Tout est recalculé ».
> - La présentation est encore désordonnée : c’est le rôle de l’étape suivante.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-19"></a>

### Étape 19 · `budget-plus/css/revenus.css`

<sub>47 lignes · 4 Ko · Chargé par : index.html, ligne 64</sub>

*Le style du panneau des revenus : pastilles de catégories, lignes de revenus en grille, totaux et version mobile.*

**Ce qu’il contient :** les pastilles avec leurs boutons Renommer / Supprimer, la grille des lignes et leur passage sur deux colonnes sur téléphone.

#### À faire

1. Copiez le fichier **revenus.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 19 : panneau des revenus avec pastilles et lignes en grille](img/g19.webp)](img/g19.webp)

<sub>*Étape 19 : les catégories deviennent des pastilles et chaque revenu tient sur une ligne.*</sub>

> **✅ Vérifier**
>
> - Le total des revenus vaut **2 500,00 €** et le budget avec découvert **2 900,00 €**.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-20"></a>

### Étape 20 · `budget-plus/js/a-prevoir.js`

<sub>286 lignes · 19 Ko · Chargé par : index.html, ligne 227</sub>

*Les montants à prévoir : les sommes qui restent à payer dans le mois (loyer, facture…), avec le total à prévoir et ce qu’il restera après ces paiements. Ils ne sont déduits du budget qu’une fois payés.*

**Ce qu’il contient :** le bloc « Montants à prévoir » du panneau « À surveiller », la fenêtre d’ajout et de modification, le bouton « C’est payé » qui ouvre l’ajout de la dépense déjà rempli, et la sauvegarde.

#### À faire

1. Copiez le fichier **a-prevoir.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Sur le **Tableau de bord**, dans le panneau **À surveiller**, cliquez sur **Prévoir le montant** à côté de « Loyer garage ».
4. Tapez **120** dans « Montant à prévoir », laissez les autres champs tels qu’ils sont proposés, puis cliquez sur **Enregistrer**.

#### Résultat attendu

[![Étape 20 : alerte du loyer garage avec son montant prévu, et grande icône horloge sans style](img/g25.webp)](img/g25.webp)

<sub>*Étape 20 : l’alerte indique le montant prévu ; le bloc « Montants à prévoir » n’a pas encore son style, son icône horloge est immense.*</sub>

> **✅ Vérifier**
>
> - L’alerte du loyer garage se termine par « Montant prévu : **120,00 €**. » et le bouton s’appelle maintenant **Modifier le montant**.
> - La grande icône horloge est normale : le style du bloc arrive à l’étape suivante.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-21"></a>

### Étape 21 · `budget-plus/css/a-prevoir.css`

<sub>44 lignes · 3 Ko · Chargé par : index.html, ligne 66</sub>

*Le style du bloc « Montants à prévoir » : petit titre avec icône, une ligne par montant, résumé et boutons.*

**Ce qu’il contient :** la taille de l’icône, les lignes avec leurs trois boutons, le résumé « Total à prévoir », la version téléphone et les règles du contraste élevé.

#### À faire

1. Copiez le fichier **a-prevoir.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 21 : bloc « Montants à prévoir » mis en forme, avec le loyer garage et le reste après paiements](img/g26.webp)](img/g26.webp)

<sub>*Étape 21 : le bloc prend sa forme : une ligne par montant, le total à prévoir et ce qu’il restera après ces paiements.*</sub>

> **✅ Vérifier**
>
> - La ligne « Loyer garage » affiche **120,00 €**, l’étiquette « chaque mois » et le bouton doré **C’est payé**.
> - Le résumé indique « Total à prévoir : **120,00 €** » et ce qu’il restera après ces paiements : le reste du mois moins 120 €.

> **⚠️ Attention**
>
> Un montant à prévoir n’est pas une dépense : il n’est déduit du budget qu’après un clic sur **C’est payé** et l’ajout de la dépense.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-22"></a>

### Étape 22 · `budget-plus/js/retraits.js`

<sub>168 lignes · 12 Ko · Chargé par : index.html, ligne 229</sub>

*Les retraits d’argent : chaque retrait d’espèces (distributeur, guichet de la banque…) est noté et déduit tout de suite du budget du mois. Il compte aussi dans « Répartition par catégorie ».*

**Ce qu’il contient :** le panneau « Mes retraits d’argent » du tableau de bord (formulaire, liste des retraits du mois, total retiré et ce qu’il reste), le bouton **Retrait** de la barre du haut, et la catégorie « Retraits d’argent », créée automatiquement au premier retrait.

#### À faire

1. Copiez le fichier **retraits.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Sur le **Tableau de bord**, dans le nouveau panneau **Mes retraits d’argent**, tapez **60** dans « Montant retiré » et **Distributeur** dans « Où ? ». Laissez la date du jour.
4. Cliquez sur **Enregistrer mon retrait**.

#### Résultat attendu

[![Étape 22 : panneau « Mes retraits d’argent » sans style, avec le retrait de 60 € sous le formulaire](img/g27.webp)](img/g27.webp)

<sub>*Étape 22 : le retrait est noté et déduit du budget ; le panneau n’a pas encore son style, la liste est sous le formulaire.*</sub>

> **✅ Vérifier**
>
> - Le résumé indique « Total retiré : **60,00 €** » et ce qu’il me reste : le reste du mois moins 60 €.
> - Le bouton **Retrait** apparaît dans la barre du haut, à côté de **Dépense**.
> - Le formulaire et la liste l’un sous l’autre, c’est normal : le style du panneau arrive à l’étape suivante.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-23"></a>

### Étape 23 · `budget-plus/css/retraits.css`

<sub>37 lignes · 3 Ko · Chargé par : index.html, ligne 68</sub>

*Le style du panneau « Mes retraits d’argent » : le formulaire à gauche, le résumé et la liste à droite, et une seule colonne sur téléphone.*

**Ce qu’il contient :** les deux colonnes, une ligne par retrait avec ses boutons Modifier et Supprimer, le résumé, la version imprimée et les règles du contraste élevé.

#### À faire

1. Copiez le fichier **retraits.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 23 : panneau « Mes retraits d’argent » mis en forme en deux colonnes, avec le total retiré et la liste](img/g28.webp)](img/g28.webp)

<sub>*Étape 23 : le panneau prend sa forme : le formulaire à gauche, le total retiré et la liste à droite. L’anneau « Répartition par catégorie » compte déjà le retrait.*</sub>

> **✅ Vérifier**
>
> - La ligne « Retrait — Distributeur » affiche **60,00 €**, avec les boutons Modifier et Supprimer.
> - Dans « Répartition par catégorie », la catégorie « Retraits d’argent » apparaît avec **60,00 €**.

> **⚠️ Attention**
>
> Un retrait est une dépense de la catégorie « Retraits d’argent ». Pour vous fixer un plafond de retraits chaque mois, donnez un budget mensuel à cette catégorie dans **Catégories de dépenses** : une barre de progression s’affiche alors dans le panneau.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="ch-6"></a>

## 6. Le confort

*La météo, l’œil des mots de passe et le changement de thème sans clignotement.*

<a id="etape-24"></a>

### Étape 24 · `budget-plus/js/meteo.js`

<sub>349 lignes · 17 Ko · Chargé par : index.html, ligne 231</sub>

*La météo géolocalisée en temps réel (service OpenWeather), sous l’horloge de l’écran de connexion et du menu. Actualisation toutes les 10 minutes.*

**Ce qu’il contient :** la demande de position au navigateur, la saisie de la ville à la main si on la refuse, l’appel au service météo et l’affichage.

#### À faire

1. Copiez le fichier **meteo.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Le navigateur demande l’autorisation de connaître votre position : acceptez, ou saisissez votre ville.

#### Résultat attendu

[![Étape 24 : météo de Draguignan sous l’horloge du menu, sans style](img/g20.webp)](img/g20.webp)

<sub>*Étape 24 : la météo apparaît sous l’horloge du menu, sans style. Exemple d’affichage pour Draguignan.*</sub>

> **✅ Vérifier**
>
> - La température et la ville s’affichent dans le menu, encore sans mise en forme.

> **⚠️ Attention**
>
> La météo est la seule partie qui a besoin d’Internet. Sans connexion, l’application fonctionne normalement et la zone météo affiche « Météo indisponible ».

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-25"></a>

### Étape 25 · `budget-plus/css/meteo.css`

<sub>117 lignes · 7 Ko · Chargé par : index.html, ligne 70</sub>

*Le style de la météo : cadre bleu ciel en thème sombre, noir sur blanc en thème clair, version compacte pour le menu.*

**Ce qu’il contient :** le cadre, l’icône, la température en grand et les petits boutons Actualiser, Ma position et Ville.

#### À faire

1. Copiez le fichier **meteo.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 25 : météo encadrée de bleu ciel dans le menu](img/g21.webp)](img/g21.webp)

<sub>*Étape 25 : la météo prend son cadre bleu ciel sous l’horloge du menu.*</sub>

> **✅ Vérifier**
>
> - La météo est encadrée, avec la ville, la description et trois petits boutons.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-26"></a>

### Étape 26 · `budget-plus/js/oeil-mot-de-passe.js`

<sub>97 lignes · 6 Ko · Chargé par : index.html, ligne 233</sub>

*L’œil « afficher / masquer » dans les champs de mot de passe : création du compte et changement de mot de passe.*

**Ce qu’il contient :** un petit script autonome qui surveille la page et ajoute l’œil à chaque champ de mot de passe qui n’en a pas encore.

#### À faire

1. Copiez le fichier **oeil-mot-de-passe.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Ouvrez **Mon compte** et regardez le panneau « Changer de mot de passe ».

#### Résultat attendu

[![Étape 26 : boutons œil placés sous les champs de mot de passe](img/g22.webp)](img/g22.webp)

<sub>*Étape 26 : un œil apparaît sous chaque champ de mot de passe, pas encore à sa place.*</sub>

> **✅ Vérifier**
>
> - Chaque champ de mot de passe a son bouton œil, pour l’instant placé sous le champ.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-27"></a>

### Étape 27 · `budget-plus/css/oeil-mot-de-passe.css`

<sub>30 lignes · 2 Ko · Chargé par : index.html, ligne 72</sub>

*Le style de l’œil : il se place à droite, à l’intérieur du champ, comme sur l’écran de connexion.*

**Ce qu’il contient :** la position de l’œil et sa taille, qui suit les boutons A− / A+.

#### À faire

1. Copiez le fichier **oeil-mot-de-passe.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

#### Résultat attendu

[![Étape 27 : bouton œil à droite dans chaque champ de mot de passe](img/g23.webp)](img/g23.webp)

<sub>*Étape 27 : l’œil est à sa place, à droite dans chaque champ.*</sub>

> **✅ Vérifier**
>
> - Un clic sur l’œil affiche le mot de passe en clair ; un second clic le masque.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-28"></a>

### Étape 28 · `budget-plus/js/theme-sans-clignotement.js`

<sub>48 lignes · 3 Ko · Chargé par : index.html, ligne 235</sub>

*Le passage du thème sombre au thème clair, sans clignotement : au clic sur le soleil ou la lune, la page n’est plus redessinée et les cartes ne se rejouent plus.*

**Ce qu’il contient :** la nouvelle action des deux boutons de thème (barre du haut et écran de connexion), la mémorisation du thème, et la mise à jour de l’icône, de la bulle d’aide et du texte lu par les lecteurs d’écran.

#### À faire

1. Copiez le fichier **theme-sans-clignotement.js** de l’archive dans le dossier **budget-plus\js**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Cliquez sur le **soleil** de la barre du haut.

#### Résultat attendu

[![Étape 28 : tableau de bord passé en thème clair, avec la lune dans la barre du haut](img/g29.webp)](img/g29.webp)

<sub>*Étape 28 : la page passe en thème clair d’un coup ; les cartes et les graphiques ne se rejouent pas.*</sub>

> **✅ Vérifier**
>
> - Les cartes des chiffres clés ne réapparaissent plus en fondu : elles restent en place.
> - Le soleil est devenu une lune, et la page n’a pas bougé.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="etape-29"></a>

### Étape 29 · `budget-plus/css/theme-sans-clignotement.css`

<sub>12 lignes · 1 Ko · Chargé par : index.html, ligne 74</sub>

*La règle qui coupe les fondus de couleur pendant le changement de thème, le temps de quelques millisecondes : toutes les couleurs changent en même temps.*

**Ce qu’il contient :** une seule règle, active seulement pendant le changement de thème. Les animations des graphiques, des cartes et des icônes ne sont pas touchées.

#### À faire

1. Copiez le fichier **theme-sans-clignotement.css** de l’archive dans le dossier **budget-plus\css**.
2. Revenez dans le navigateur et rechargez la page avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>.
3. Cliquez sur la **lune**, puis sur le **soleil**, puis de nouveau sur la **lune**.

#### Résultat attendu

[![Étape 29 : tableau de bord revenu en thème sombre, avec le soleil dans la barre du haut](img/g30.webp)](img/g30.webp)

<sub>*Étape 29 : retour au thème sombre ; toutes les couleurs changent en même temps, sans fondu.*</sub>

> **✅ Vérifier**
>
> - Aucun clignotement ni fondu au clic, dans un sens comme dans l’autre.
> - Après <kbd>Ctrl</kbd> + <kbd>F5</kbd>, le thème choisi est toujours là.

> **⚠️ Attention**
>
> Une capture ne peut pas montrer un clignotement : comparez en cliquant, avant et après l’ajout de ces deux fichiers. Ils sont chargés **en dernier** par index.html : gardez cet ordre.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="ch-7"></a>

## 7. Lancer comme un logiciel

*Étape 30 : les fichiers pour Windows et le dossier des sauvegardes.*

<a id="etape-30"></a>

### Étape 30 · `budget-plus/ressources, .bat, README.md`

<sub>Fichiers d’accompagnement · Aucun n’est chargé par index.html</sub>

*Ces fichiers ne changent rien dans le navigateur : ils permettent d’ouvrir l’application comme un logiciel, avec une icône sur le Bureau, et de ranger les sauvegardes.*

| Fichier | À placer dans | Rôle |
|---|---|---|
| **Installer le raccourci Bureau.bat** | budget-plus | Crée l’icône dorée « € » sur le Bureau et dans le menu Démarrer. |
| **Retirer le raccourci Bureau.bat** | budget-plus | Retire ces raccourcis (vos données ne sont pas touchées). |
| **Lancer Ondea Budget Plus.bat** | budget-plus | Ouvre l’application sans raccourci. |
| **creer-raccourci.ps1** | ressources\icone | Le programme utilisé par les deux fichiers .bat ; il fabrique l’icône si besoin. |
| **ondea-budget-plus.ico** et **-256.png** | ressources\icone | L’icône de l’application. |
| **LISEZ-MOI.txt** | sauvegarde-json | Indique où ranger les fichiers de sauvegarde. |
| **README.md** | budget-plus | La présentation technique de l’application. |
| **desktop.ini** | budget-plus | Facultatif : donne une icône au dossier dans l’Explorateur Windows. |
| **Les fichiers .txt de ressources** | ressources | Facultatifs : les notes qui accompagnent les ajouts successifs. |

#### À faire

1. Copiez ces fichiers aux emplacements indiqués dans le tableau.
2. Faites un double-clic sur **Installer le raccourci Bureau.bat**, puis appuyez sur une touche pour fermer la fenêtre noire.
3. Faites un double-clic sur la nouvelle icône du Bureau : l’application s’ouvre dans sa propre fenêtre, sans barre d’adresse.

#### Résultat attendu

[![Étape 30 : écran « Se connecter » avec l’horloge, la météo et l’œil du mot de passe](img/g24.webp)](img/g24.webp)

<sub>*Étape 30 : à l’ouverture suivante, l’écran « Se connecter », avec l’horloge, la météo et l’œil du mot de passe.*</sub>

> **✅ Vérifier**
>
> - L’icône dorée « € » est sur le Bureau.
> - L’application demande votre identifiant et votre mot de passe.

> **⚠️ Attention**
>
> Le fichier **ressources\identifiants.txt** de l’archive contient des identifiants personnels. Ne le copiez pas dans une version que vous donnez ou vendez à quelqu’un d’autre.

<p align="right"><a href="#haut">↑ Haut de page</a></p>

<a id="ch-8"></a>

## 8. Le test de bout en bout

*Vérifier que tout fonctionne ensemble.*

Votre dossier contient maintenant tous les fichiers. Faites ce test complet une fois, du début à la fin :

1. Connectez-vous avec votre identifiant et votre mot de passe.
2. Ajoutez une dépense avec la touche <kbd>+</kbd> : le reste du mois et le reste par jour changent aussitôt.
3. Dans **Budget de départ**, modifiez un revenu, puis enregistrez : le budget et le découvert se recalculent.
4. Sur le **Tableau de bord**, cliquez sur **C’est payé** à côté du loyer garage, puis sur **Ajouter cette dépense** : le montant disparaît des montants à prévoir et le reste du mois diminue de 120 €.
5. Cliquez sur **Retrait** dans la barre du haut, tapez **40**, puis cliquez sur **Enregistrer mon retrait** : le retrait s’ajoute au panneau « Mes retraits d’argent », le reste du mois diminue de 40 € et « Retraits d’argent » grandit dans « Répartition par catégorie ».
6. Cliquez sur **A+** jusqu’à 135 %, puis passez en thème clair avec le soleil : tout reste lisible, sans clignotement.
7. Dans **Sauvegarde et export**, cliquez sur **Sauvegarder maintenant** et rangez le fichier dans **sauvegarde-json**.
8. Appuyez sur <kbd>F12</kbd> : la console ne doit plus afficher aucune ligne rouge.

```text
budget-plus/
├── index.html
├── README.md · desktop.ini
├── Installer le raccourci Bureau.bat
├── Retirer le raccourci Bureau.bat
├── Lancer Ondea Budget Plus.bat
├── css/       fonts · ondea-core · ondea-premium · ondea-crm
│              etiquettes-lisibles · ondea-prestige-2026
│              espace-budget · budget-plus · decouvert
│              budget-total · revenus · a-prevoir · retraits
│              meteo · oeil-mot-de-passe
│              theme-sans-clignotement
├── js/        utils · charts · budget-plus · periode-reelle
│              decouvert · budget-total · revenus · a-prevoir
│              retraits · meteo · oeil-mot-de-passe
│              theme-sans-clignotement
├── ressources/          notes .txt
│     └── icone/         creer-raccourci.ps1 · .ico · .png
└── sauvegarde-json/     LISEZ-MOI.txt
```

> **💡 Exemple**
>
> Sur l’exemple de Sophie : budget de 2 500 €, découvert de 400 €, 986,40 € de dépenses le 29 novembre. Le tableau de bord indique **1 513,60 €** restants, soit **756,80 €** par jour pour les 2 derniers jours du mois.

<a id="ch-9"></a>

## 9. Que faire si… ?

*Les réponses aux problèmes les plus fréquents.*

| Situation | Solution |
|---|---|
| **La page reste sur « Chargement… ».** | Le fichier js/budget-plus.js (étape 6), js/utils.js ou js/charts.js manque, ou son nom est mal écrit. Vérifiez qu’ils sont bien dans le dossier **js**. |
| **La page est blanche avec du texte noir.** | css/ondea-core.css manque ou n’est pas dans le dossier **css**. |
| **Mon écran ne ressemble pas à la capture.** | Rechargez avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>. Vérifiez que vous avez bien copié les fichiers des étapes précédentes. |
| **Je ne vois pas le bandeau « Mode test ».** | C’est normal à partir du 1er décembre 2026 : la période réelle a commencé. |
| **Je ne vois pas le bloc « Montants à prévoir ».** | Le fichier js/a-prevoir.js (étape 20) manque, ou il n’est pas chargé après js/revenus.js. Le bloc se trouve dans le panneau **À surveiller** du tableau de bord. |
| **Je ne vois pas le panneau « Mes retraits d’argent ».** | Le fichier js/retraits.js (étape 22) manque, ou il n’est pas chargé après js/a-prevoir.js. Le panneau se trouve sur le tableau de bord, juste au-dessus de « Ajouter une dépense ». |
| **La page clignote quand je change de thème.** | Le fichier js/theme-sans-clignotement.js (étape 28) manque, ou il n’est pas chargé en dernier, après js/oeil-mot-de-passe.js. Rechargez avec <kbd>Ctrl</kbd> + <kbd>F5</kbd>. |
| **La météo affiche « Météo indisponible ».** | L’ordinateur n’est pas connecté à Internet, ou la position a été refusée : saisissez votre ville. |
| **Mes données ont disparu.** | Elles sont rangées dans le navigateur qui a ouvert la page. Ouvrez l’application avec le même navigateur, ou restaurez une sauvegarde. |
| **Le raccourci ne se crée pas.** | Faites un clic droit sur le fichier .bat, puis « Exécuter en tant qu’administrateur », et vérifiez que le dossier **ressources\icone** contient bien **creer-raccourci.ps1**. |

---

## 🎉 Bravo, l’application est construite !

Une question ou un souhait ? Ondea Web Studio vous accompagne gratuitement pour la mise en place et l’utilisation, du lundi au vendredi, de 9 h 00 à 17 h 30.

---

<p align="center"><sub>Ondea Web Studio · Ondea Budget Plus · Construire l’application pas à pas · Édition décembre 2026</sub></p>
