# Pas à pas d'un logiciel

Apprend **une manipulation à l'écran** (Planimed, MySamsic, Guardtek, Excel…) à quelqu'un qui ne
l'a jamais faite ou la fait une fois par mois : saisir une prime, poser un repos compensateur,
activer une notification. Le lecteur a la fiche à côté de l'écran et refait **geste par geste** ce
qu'il voit sur les captures.
Modèle : `modeles/pas-a-pas.html` (type `pas-a-pas`).

À distinguer :
- **consigne agents** : une règle (« posez vos RCR avant le 31 mai ») et le pourquoi. Le pas à pas
  dit **où cliquer** pour l'appliquer. Les deux peuvent exister sur un même sujet : la consigne
  renvoie au pas à pas, et inversement.
- **fiche réflexe** : une situation sur le terrain, une page, sans capture.

## Structure (toujours dans cet ordre)

1. **Vue d'ensemble**, une feuille :
   - en-tête : titre = le geste, court (« Prime de remplacement inopiné ») ; sous-titre
     « Planimed · 4 étapes · 2 minutes » ; résumé : pour qui, quand ;
   - **« La seule chose à retenir »** (`pa-retenir`) : ce qu'on doit encore savoir faire sans la
     fiche, en une phrase (« Un @ sur la ligne de l'agent, le jour du remplacement »). Si deux cas
     se confondent (semaine / week-end, nuit / remplacement) : `pa-choix`, un bloc par cas ;
   - **le plan** (`pa-plan`) : une ligne par étape, même numéro et même intitulé que sa feuille,
     avec le résumé du geste en une ligne. 7 étapes et plus : `pa-plan serre` ;
   - **repères** (`pa-reperes`) : codes et valeurs à garder sous les yeux (client 888888,
     mission 1, niveau 99). Jamais un mot de passe.
2. **Une feuille par étape** (`fr-page pa-etape-page`, `id="etape-N"`), de 3 à 8 étapes :
   - bandeau d'étape (`pa-etape-tete`) : numéro, « Étape N sur X », intitulé (verbe + objet).
     Le lien cliquable « Sommaire », qui ramène à la feuille 1, y est posé **automatiquement**
     (`procedure.js`), et sous l'en-tête de la feuille de vérification : rien à écrire ;
   - **raccourci** facultatif (`pa-saut`) : le cas où l'on saute l'étape ;
   - **capture annotée** (`pa-capture`, voir plus bas), ou `pa-capture-vide` si elle manque ;
   - **gestes** (`pa-gestes`) : un geste par ligne, **numéros identiques aux repères** de la
     capture (`<li data-n="2">`). 2 à 5 gestes ;
   - **encarts**, 1 ou 2 : `ok` « C'est bon si : » (ce qu'on voit quand c'est réussi),
     `erreur` « Erreur fréquente : », `attention` (le piège qui échoue sans message d'erreur),
     `question` (« L'agent n'est pas dans la liste ? » et sa réponse).
   - Une étape trop longue pour une feuille se coupe en **2A, 2B** : même « Étape 2 sur X »,
     la numérotation des gestes continue (2B peut commencer au geste 2).
3. **Vérification finale**, une feuille : sous-titre « Avant de fermer : cochez les N cases » ;
   **3 à 6 grandes cases** (`pa-verif`), chacune un point **vérifiable à l'écran** ; message fort
   « Un doute ? On ne devine pas » avec le contact (`pa-contact`, deux `pr-champ`) ; bandeau.

## Famille et nommage

- `data-famille="consigne"` (marine + bleu), toujours. `data-libelle="Pas à pas · Planimed"`.
- Nom du PDF : `Pas a pas - <Logiciel> - <Sujet>.pdf`, ex.
  `Pas a pas - Planimed - Prime de remplacement inopine.pdf`. À Lyon, rangés dans
  `SAMSIC/Documents/Pas a Pas/`.
- Destiné à un **client** (MySamsic) : aucun nom d'agent sur les captures, on parle de fonctions.

## Capture annotée

**On part toujours d'une capture BRUTE** (sans encadré ni numéro), rangée dans `img/` sous un nom
parlant (`etape-1-ouvrir.png`). Les annotations sont posées en HTML, par-dessus : elles restent
nettes à l'impression, aux couleurs de la charte, et se corrigent sans retoucher l'image.
Si l'utilisateur ne fournit que des captures déjà annotées, les utiliser telles quelles, sans
ajouter de repères par-dessus, et le signaler.

```html
<div class="pa-capture">
  <div class="pa-ecran" style="--larg:80%">            <!-- largeur facultative, 100 % par défaut -->
    <img src="img/etape-1-ouvrir.png" alt="">
    <span class="pa-cadre"  style="--x:3%;--y:6.5%;--l:20%;--h:60%"></span>   <!-- coin haut-gauche + taille -->
    <span class="pa-repere" style="--x:1.7%;--y:7%">1</span>                  <!-- CENTRE de la pastille -->
    <span class="pa-masque" style="--x:68%;--y:88%;--l:30%;--h:10%"></span>  <!-- cache une zone -->
  </div>
  <div class="pa-legende">Les numéros rouges sur l’image sont ceux des gestes ci-dessous.</div>
</div>
```

Toutes les valeurs sont en **pour cent de l'image** : elles ne bougent pas si l'on change `--larg`.

**Placer les annotations :**
1. Lire la capture avec l'outil de lecture d'image et noter ses dimensions en pixels (affichées
   par l'outil, ou `py -c "import pymupdf; p=pymupdf.Pixmap('img/x.png'); print(p.width, p.height)"`).
2. Repérer chaque zone en pixels, diviser par la largeur ou la hauteur : `x = 355 / 1278 = 27,8 %`.
3. Repère : posé sur le **coin haut-gauche** du cadre qu'il numérote (même `--x`/`--y` que le
   cadre, à un point près), ou à côté de l'élément s'il n'y a pas de cadre.
4. Au premier PDF, ajouter la classe `grille` à `pa-ecran` (quadrillage tous les 10 %), lire la
   feuille, ajuster, puis **retirer `grille`** : `pdf.js` signale une grille oubliée.

**Règles :**
- Un cadre par élément à toucher, **pas plus de 5 repères** par capture. Au-delà, couper l'étape.
- La capture sert le geste : recadrer sur la zone utile (pas l'écran entier, sauf pour situer).
- Capture haute (fenêtre, menu déroulant) : réduire `--larg` (60 à 75 %) pour garder la feuille
  sur une page. Ne jamais imposer une hauteur : les annotations se décaleraient.
- **Données personnelles** : `pa-masque` ne fait que **cacher** la zone, l'image complète reste
  dans le PDF et peut en être extraite. Pour un document remis à un client ou affiché, effacer les
  noms et numéros **dans le fichier image lui-même** avant de l'utiliser (le demander à
  l'utilisateur, ou le faire avec PyMuPDF). Pour un pas à pas interne aux planificateurs, des noms
  d'agents visibles dans une liste sont tolérés, mais jamais un numéro de téléphone personnel,
  une adresse ou une donnée de santé.
- Mot de passe, code d'accès : jamais visible sur une capture.

## Rédaction

- Gestes à l'**infinitif** (comme sur les écrans) : « Cliquer sur la coche verte », « Taper 888888 ».
  Le libellé exact de l'écran entre guillemets : « Ajouter une ligne à l'affectation ».
- Le mot qui compte en gras : **clic droit**, **mois**, le **bon jour**.
- Une touche ou une valeur à taper telle quelle : `<span class="pa-touche">@</span>` ; indiquer
  la combinaison de touches si elle n'est pas évidente (« AltGr + à »).
- « Erreur fréquente » = une erreur **réellement constatée**, avec sa conséquence si elle n'est
  pas évidente. Ne pas en inventer : sans information, laisser l'encart en `[[…]]` à confirmer.
- Vérification finale : des points qu'on voit à l'écran (« Le @ est sur le bon jour »), pas des
  intentions (« J'ai fait attention »).

## Ce qu'il faut demander à l'utilisateur

- Les **captures brutes** de chaque écran, dans l'ordre (ou leur dossier).
- La **procédure** : quoi ouvrir (menu, code client, mission, niveau), où cliquer, quoi taper.
- Les **erreurs fréquentes** vues en agence.
- Le **contact** en cas de doute (ou laisser les deux champs vides, remplissables).

Sans capture, le document se monte quand même avec des `pa-capture-vide`, et la liste « à
confirmer » nomme les captures manquantes.

## Word

L'export Word ne restitue pas les annotations posées sur les captures : un pas à pas se diffuse
en PDF. Si un Word est exigé, utiliser des captures déjà annotées (images seules).
