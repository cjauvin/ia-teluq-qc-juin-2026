---
marp: true
theme: histoire-ml
paginate: true
header: 'Une brève histoire des modèles de langage'
footer: 'TÉLUQ — Québec, juin 2026'
math: katex
---

<!--
Présentation Marp — Une brève histoire des modèles de langage
Des tables de fréquence à l'agentique pour le développement logiciel.

Pour générer :
  npx @marp-team/marp-cli@latest presentation.md -o presentation.html
  npx @marp-team/marp-cli@latest presentation.md --pdf
  npx @marp-team/marp-cli@latest presentation.md --pptx
-->

<style>
/* @theme histoire-ml */
@import 'default';

:root {
  --couleur-primaire: #1a3a5c;
  --couleur-accent: #e07a3f;
  --couleur-secondaire: #2d6a8c;
  --couleur-fond: #fbfaf7;
  --couleur-texte: #1d2330;
  --couleur-douce: #6b7585;
}

section {
  background: var(--couleur-fond);
  color: var(--couleur-texte);
  font-family: -apple-system, 'Segoe UI', 'Helvetica Neue', sans-serif;
  font-size: 26px;
  padding: 60px 70px;
  line-height: 1.45;
}

h1 {
  color: var(--couleur-primaire);
  font-size: 1.7em;
  border-bottom: 4px solid var(--couleur-accent);
  padding-bottom: 0.2em;
}

h2 { color: var(--couleur-secondaire); font-size: 1.25em; }
h3 { color: var(--couleur-accent); font-size: 1.05em; }

strong { color: var(--couleur-accent); }
a { color: var(--couleur-secondaire); }

code {
  background: #eef1f5;
  color: var(--couleur-primaire);
  border-radius: 4px;
  padding: 0.1em 0.3em;
}

pre code { background: #1d2330; color: #e6e9ef; }

blockquote {
  border-left: 5px solid var(--couleur-accent);
  color: var(--couleur-douce);
  font-style: italic;
  padding-left: 1em;
}

table { font-size: 0.85em; }
th { background: var(--couleur-primaire); color: white; }

header { color: var(--couleur-douce); font-size: 0.55em; }
footer { color: var(--couleur-douce); font-size: 0.55em; }
section::after { color: var(--couleur-douce); font-weight: 600; }

/* Diapositive de titre */
section.titre {
  background: linear-gradient(135deg, #1a3a5c 0%, #2d6a8c 100%);
  color: white;
  text-align: center;
  justify-content: center;
}
section.titre h1 { color: white; border-bottom: none; font-size: 2.3em; }
section.titre h2 { color: #f4c9a8; }
section.titre p { color: #cdd9e3; }

/* Diapositives de section */
section.section {
  background: var(--couleur-primaire);
  color: white;
  justify-content: center;
}
section.section h1 { color: white; border-bottom: none; }
section.section h2 { color: #f4c9a8; }
section.section .numero { font-size: 5em; color: var(--couleur-accent); opacity: 0.55; }

/* Deux colonnes */
.colonnes { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5em; }
.petit { font-size: 0.85em; }
.note { color: var(--couleur-douce); font-size: 0.8em; }
.centre { text-align: center; }

/* Reconstitution d'un échange de clavardage */
.chat { font-size: 0.82em; }
.msg-user {
  background: #ececec; border-radius: 16px;
  padding: 0.5em 0.95em; margin: 0.35em 0 0.35em 22%;
}
.msg-ai { padding: 0.25em 0.4em; margin: 0.35em 18% 0.7em 0; }
.msg-ai::before { content: '◍  '; color: var(--couleur-douce); }
.dots {
  font-family: 'SF Mono', Menlo, monospace; color: #555;
  word-break: break-all; line-height: 1.05; font-size: 0.95em; display: block;
}
.faux { color: #c0392b; font-weight: 700; }
.vrai { color: #1e7e34; font-weight: 700; }
.bloc-code {
  background: #1d2330; color: #e6e9ef; border-radius: 8px 8px 0 0;
  padding: 0.5em 0.9em; font-family: Menlo, monospace; font-size: 0.8em;
}
.bloc-res {
  background: #3a3f47; color: #fff; border-radius: 0 0 8px 8px;
  padding: 0.4em 0.9em; font-family: Menlo, monospace; font-size: 0.82em;
}
</style>

<!-- _class: titre -->
<!-- _paginate: false -->
<!-- _header: '' -->
<!-- _footer: '' -->

# Une brève histoire des modèles de langage

## Des tables de fréquence à l'agentique

Du comptage de mots à l'assistant qui écrit, teste et corrige du code

<br>

TÉLUQ — Québec · juin 2026

---

## De quoi allons-nous parler ?

Un **modèle de langage** répond à une question étonnamment simple :

> Étant donné un début de phrase, quel est le **mot suivant** le plus probable ?

$$P(\text{mot} \mid \text{contexte})$$

Toute l'histoire que nous allons parcourir est celle de réponses de plus en plus
riches à cette même question.

**Trois grandes époques :**

1. 🧮 Les modèles **statistiques** — on compte
2. 🧠 Les modèles **neuronaux** — on apprend des représentations
3. 🤖 Les modèles **agentiques** — on agit sur le monde

---

<!-- _class: section -->

<div class="numero">1</div>

# Compter les mots

## L'ère statistique (≈ 1948 – 2000)

---

## L'intuition fondatrice : Claude Shannon (1948)

Dans *A Mathematical Theory of Communication*, Shannon propose de **prédire**
le prochain caractère ou mot d'un texte anglais.

- Le langage a une **structure statistique** : après « il était une », on attend
  fortement « fois ».
- Il mesure l'**entropie** de l'anglais : combien d'information « surprenante »
  porte chaque lettre.

> Plus on prédit bien, mieux on « comprend » la structure de la langue.

C'est l'idée-mère : **modéliser le langage = estimer des probabilités**.

---

## Les modèles n-grammes

On approxime la probabilité d'une phrase par une **chaîne de Markov** :
le prochain mot ne dépend que des $n-1$ mots précédents.

$$P(w_t \mid w_1, \dots, w_{t-1}) \approx P(w_t \mid w_{t-n+1}, \dots, w_{t-1})$$

| Modèle | Contexte | Exemple |
|--------|----------|---------|
| Unigramme | aucun | $P(\text{chat})$ |
| Bigramme | 1 mot | $P(\text{chat} \mid \text{le})$ |
| Trigramme | 2 mots | $P(\text{chat} \mid \text{le, petit})$ |

---

## Comment on « entraîne » un n-gramme

Pas d'apprentissage sophistiqué : on **compte** dans un grand corpus.

$$P(w_t \mid w_{t-1}) = \frac{\text{count}(w_{t-1}, w_t)}{\text{count}(w_{t-1})}$$

C'est littéralement une **table de fréquence** :

| Contexte | Mot suivant | Compte | Probabilité |
|----------|-------------|--------|-------------|
| « le petit » | chat | 42 | 0.21 |
| « le petit » | garçon | 38 | 0.19 |
| « le petit » | déjeuner | 15 | 0.07 |

Générer du texte = **tirer au sort** dans ces tables, mot après mot.

---

## À quoi servaient-ils, au départ ?

Surprise : **pas à générer du texte**, mais à **juger sa plausibilité**.

Le modèle de langage était une **brique** dans un système plus grand : un autre
module proposait des phrases candidates, le modèle de langage choisissait la
**plus naturelle**. C'est le modèle du **canal bruité** :

$$\hat{T} = \arg\max_{T}\; \underbrace{P(\text{signal} \mid T)}_{\text{module spécialisé}} \;\cdot\; \underbrace{P(T)}_{\text{modèle de langage}}$$

> Le module spécialisé dit *« qu'est-ce qui a pu produire ce signal ? »*,
> le modèle de langage dit *« quelle phrase est la plus plausible en français ? »*

---

## Le cas d'école : la reconnaissance vocale

Le signal audio est **ambigu** — plusieurs phrases « sonnent » pareil :

<div class="centre">

🔊 *[la-mɛʁ]* → « la **mer** » · « la **mère** » · « le **maire** » ?

</div>

Le modèle acoustique ne peut pas trancher seul. Le **modèle de langage** départage
selon le contexte :

- « Nous allons nager dans la **mer** » ✅
- « J'ai téléphoné à ma **mère** » ✅
- « Le **maire** a inauguré le pont » ✅

> C'était LA grande application des années 1970-1990 (IBM, Bell Labs).

---

## Les autres usages historiques

Le même principe — *le modèle de langage comme juge de fluidité* — se retrouvait
partout :

<div class="colonnes">
<div>

- 🎙️ **Reconnaissance vocale**
- 🌐 **Traduction automatique** statistique
- 🔡 **OCR** (reconnaissance de caractères)

</div>
<div>

- ✏️ **Correction orthographique**
- 📱 **Saisie prédictive** (T9 des téléphones)
- 🔎 **Recherche d'information**

</div>
</div>

> Dans tous ces cas, le modèle ne **crée** rien : il **classe** des candidats et
> retient le plus vraisemblable. La génération autonome viendra bien plus tard.

---

## Ça marche… un peu

<div class="colonnes">
<div>

**Ce que ça réussit**

- Rapide, simple, **interprétable**
- Entraînement par simple comptage
- Excellent comme **juge de fluidité**
- A fait tourner la voix et la traduction pendant 30 ans

</div>
<div>

**Ce qui coince**

- **Explosion combinatoire** : un vocabulaire de 50 000 mots → $50000^3$ trigrammes
- **Données creuses** : la plupart des combinaisons ne sont jamais vues
- **Aucune généralisation** : « chien » et « chat » sont des symboles sans lien
- Contexte **très court** (2-4 mots)

</div>
</div>

> On ne peut pas mémoriser tout le langage dans une table.

---

<!-- _class: section -->

<div class="numero">2</div>

# Apprendre des représentations

## L'ère neuronale (≈ 2003 – 2017)

---

## L'idée clé : représenter les mots par des vecteurs

Plutôt que des symboles isolés, on donne à chaque mot un **vecteur** dans un
espace continu — un *plongement* (*embedding*).

- Des mots **proches de sens** → vecteurs **proches** dans l'espace.
- Le modèle peut **généraliser** : ce qu'il apprend sur « chat » aide pour « chien ».

<div class="centre petit">

`roi − homme + femme ≈ reine`

</div>

C'est la rupture conceptuelle : on ne compte plus, on **apprend** une géométrie
du sens.

---

## Bengio et al. (2003) — le modèle neuronal probabiliste

Yoshua Bengio (Montréal !) propose le premier **modèle de langage neuronal**.

- Chaque mot devient un vecteur appris.
- Un réseau de neurones prédit le mot suivant à partir des vecteurs du contexte.
- Combat la **malédiction de la dimension** des n-grammes.

> Première fois qu'un réseau « apprend le langage » plutôt que de le tabuler.

<span class="note">Une racine québécoise importante de la révolution actuelle.</span>

---

## Word2Vec (2013) — les plongements pour tous

Mikolov et al. rendent les *embeddings* **rapides et populaires**.

- On entraîne sur d'énormes corpus : « prédire le contexte d'un mot ».
- Résultat : une **carte sémantique** où la géométrie code le sens.
- Analogies vectorielles : `Paris − France + Italie ≈ Rome`.

Les plongements deviennent la **brique de base** de tout le traitement du
langage.

---

## Les réseaux récurrents (RNN, LSTM)

Comment traiter une **séquence** de longueur variable ? On lit mot à mot en
gardant une **mémoire** (un état caché).

<div class="colonnes">
<div>

**Apports**

- Contexte théoriquement **illimité**
- LSTM / GRU : mémoire à plus long terme
- Traduction, génération de texte

</div>
<div>

**Limites**

- Traitement **séquentiel** → lent, difficile à paralléliser
- **Oubli** du début des longues phrases
- Gradients qui s'évanouissent

</div>
</div>

---

## L'attention (2014-2015)

Idée : au lieu de tout compresser dans un seul état de mémoire, laisser le
modèle **regarder directement** les mots pertinents du contexte.

> « Pour traduire ce mot-ci, sur quels mots de la source dois-je me concentrer ? »

- Chaque mot produit peut **pondérer** tous les mots d'entrée.
- Révolutionne d'abord la traduction automatique.

C'est la pièce qui manquait — et bientôt, l'attention va tout remplacer.

---

<!-- _class: section -->

<div class="numero">3</div>

# Tout change : le Transformer

## L'ère des grands modèles (2017 → )

---

## « Attention Is All You Need » (2017)

Vaswani et al. proposent le **Transformer** : on **abandonne la récurrence**,
il ne reste que l'attention.

- Traitement **parallèle** de toute la séquence → entraînement massivement
  accéléré sur GPU.
- L'**auto-attention** relie chaque mot à tous les autres, quelle que soit la
  distance.
- Architecture qui **passe à l'échelle** : plus de données + plus de paramètres
  = meilleurs résultats.

> L'architecture qui sous-tend GPT, BERT, Claude, Gemini… tout ce qui suit.

---

## Le pré-entraînement : BERT & GPT (2018-2019)

On entraîne d'abord sur **tout le web**, sans étiquettes, puis on spécialise.

<div class="colonnes">
<div>

**BERT** (Google)

- Lit dans les deux sens
- « Remplir les trous »
- Excellent pour **comprendre** / classer

</div>
<div>

**GPT** (OpenAI)

- Lit de gauche à droite
- Prédit le mot suivant
- Excellent pour **générer**

</div>
</div>

Même recette qu'en 1948 — *prédire le mot suivant* — mais à une échelle
inimaginable.

---

## Les lois d'échelle et l'émergence (2020)

GPT-3 (175 milliards de paramètres) révèle un phénomène frappant :

- **Lois d'échelle** : la performance s'améliore de façon prévisible avec la
  taille du modèle, des données et du calcul.
- **Apprentissage en contexte** (*in-context learning*) : le modèle accomplit
  une tâche **juste à partir d'exemples dans la consigne**, sans réentraînement.
- Des capacités **émergent** à l'échelle : raisonnement, traduction, code…

> Un même modèle, généraliste, sans être programmé pour une tâche précise.

---

## De « compléter » à « assister » : l'alignement

Un modèle brut complète du texte — il ne **suit pas des instructions**.

- **Réglage par instructions** : on l'entraîne à répondre à des consignes.
- **RLHF** (apprentissage par renforcement avec retour humain) : on l'aligne sur
  des réponses **utiles, honnêtes et inoffensives**.

➡️ Novembre 2022 : **ChatGPT**. Le grand public découvre qu'on peut
*dialoguer* avec un modèle de langage.

<span class="note">La technologie existait ; l'alignement l'a rendue utilisable par tous.</span>

---

## Mais comment « apprend-on à dialoguer » ?

La question reste : prédire le mot suivant, d'accord… mais d'où vient la
**conversation** ?

La réponse est étonnamment simple — et c'est toujours la **même** mécanique :

> Le modèle n'apprend pas à « parler ».
> Il apprend à **compléter un script de théâtre à deux personnages.**

On lui donne des milliers de transcriptions bien écrites où dialoguent un
**Utilisateur** et un **Assistant** serviable… et on l'entraîne à prédire la
suite, comme toujours.

---

## Dialoguer = compléter un script à deux voix

Au moment de répondre, le modèle reçoit en réalité ce **texte** :

```text
Utilisateur : Quelle est la capitale du Canada ?
Assistant : La capitale du Canada est Ottawa.
Utilisateur : Et sa population ?
Assistant : ▮
```

Sa seule tâche : **prédire ce qui vient après `Assistant :`**.

- Il ne « répond » pas — il **joue le rôle** de l'Assistant dans le script.
- *Vous* écrivez les répliques de l'Utilisateur ; *lui* complète celles de
  l'Assistant.
- Exactement la prédiction du mot suivant de **1948** — sur un texte mis en
  forme comme un **scénario**.

---

## Premier vertige : est-ce de la « triche » ?

Si tout se réduit à **compléter un script** et à **imiter** des dialogues…
n'est-ce pas une illusion ? Une coquille vide, sans véritable compréhension ?

**Un renversement possible :**

> Et si le cerveau **humain** fonctionnait, au fond, de la même manière ?

Ce que nous appelons *« comprendre une question et y répondre »* est peut-être
un **enrobage presque poétique** autour de ce qui se passe vraiment,
mécaniquement : une forme de **prédiction statistique**.

<span class="note">La frontière entre « imiter » et « comprendre » est alors bien moins nette qu'on l'imagine.</span>

---

## Second vertige : comprendre le monde… à partir de texte ?

Peut-on raisonnablement croire qu'un modèle saisisse le monde réel, dans toute
sa complexité, **uniquement à partir de texte** — et via une tâche aussi
brutalement simple que **« prédire le prochain mot »** ?

**La réponse d'Ilya Sutskever :**

> Pour prédire le mot suivant de façon vraiment performante et convaincante, le
> modèle **n'a pas le choix** : il doit résoudre le problème sous-jacent, bien
> plus profond — se **construire une représentation efficace du monde**.

On ignore **comment** il s'y prend. Mais la qualité **soutenue et prévisible**
de ses réponses suggère qu'il **doit nécessairement** le faire.

---

<!-- _class: section -->

<div class="numero">4</div>

# De la conversation à l'action

## L'ère agentique

---

## Un problème concret : « combien de points ? »

<div class="chat">

<div class="msg-user">

How many dots are below?
<span class="dots">............................................................................................................................................................................</span>

</div>

<div class="msg-ai">There are <span class="faux">161</span> dots in your message.  ❌</div>

<div class="msg-user" style="margin-left:55%">Use code.</div>

<div class="msg-ai">

<div class="bloc-code">dots_string = "......................................"<br>dot_count = dots_string.count(".")</div>
<div class="bloc-res">Result&nbsp;&nbsp;→&nbsp;&nbsp;<span class="vrai">177</span> ✅</div>

</div>

</div>

<span class="note">Exemple tiré de « Deep Dive into LLMs » d'Andrej Karpathy.</span>

---

## Pourquoi le modèle seul échoue

<div class="colonnes">
<div>

**Il ne voit pas des caractères, mais des *tokens***
Le texte est découpé en **blocs**. Une longue suite de points devient une poignée
de tokens opaques — jamais « 177 points distincts ». Compter ce qu'on ne voit
pas, c'est **deviner** (161 « sonne » juste).

</div>
<div>

**Une seule passe de calcul**
Prédire le prochain token = une **quantité fixe** de calcul. Aucune boucle interne
pour itérer *« 1, 2, 3… »*. Pas de décompte exact, juste une **estimation
plausible**.

</div>
</div>

> La solution : **déléguer à un outil fiable**. Le modèle *écrit* le code,
> l'outil l'*exécute*, le résultat lui *revient* — exactement
> « *tools in a loop* ». **C'est la motivation même de l'agentique.**

---

## Le saut conceptuel : agir, pas seulement répondre

Un modèle conversationnel **produit du texte**. Un **agent** :

1. **Perçoit** un objectif et un environnement
2. **Planifie** une suite d'étapes
3. **Agit** via des **outils** (recherche, code, API, fichiers…)
4. **Observe** le résultat et **recommence** jusqu'à atteindre le but

> Le modèle de langage devient le *moteur de raisonnement* d'une boucle
> autonome.

---

## « Agent » : un mot piégé

Le terme est devenu un **mot-valise** marketing. Simon Willison a recueilli
**211 définitions** différentes sur les réseaux sociaux — sans consensus.

> Un jargon n'est utile que si vos interlocuteurs partagent la **même
> définition**. Sinon, la communication devient *moins* efficace.

Déjà en **1994**, un article académique constatait que le mot « agent »
*« résiste à toute définition universellement acceptée »*.

<span class="note">D'où l'intérêt d'une définition simple, surtout pour les ingénieurs.</span>

---

## La définition qui tient en une phrase

Celle que retient Willison, pensée pour ceux qui **construisent** ces systèmes :

<div class="centre">

> ### « An LLM agent runs tools in a loop to achieve a goal. »
> #### *Un agent LLM exécute des outils en boucle pour atteindre un but.*

</div>

<div class="colonnes">
<div>

**« des outils en boucle »**
Le modèle demande des actions, le *harnais* les exécute, le résultat **revient**
au modèle, qui continue à raisonner.

</div>
<div>

**« pour atteindre un but »**
Ce n'est **pas une boucle infinie** : il y a une **condition d'arrêt** —
le but est atteint (ou abandonné).

</div>
</div>

<span class="note">Source : Simon Willison, *« I think "agent" may finally have a definition worth using »* (sept. 2025) — simonwillison.net/2025/Sep/18/agents/</span>

---

## La brique technique : l'usage d'outils

On donne au modèle la capacité d'**appeler des fonctions** et de lire leurs
résultats.

```text
Utilisateur : « Quel temps fait-il à Québec ? »
   Modèle  → appelle  meteo(ville="Québec")
   Outil   → retourne { temp: 14°C, ciel: "nuageux" }
   Modèle  → « Il fait 14°C et nuageux à Québec. »
```

- Le modèle ne **devine** plus : il **agit** et **observe**.
- Boucle **perception → action → observation**, répétée.

C'est ce qui transforme un *bavard* en *acteur*.

---

## L'agentique appliquée au développement logiciel

Le code est un terrain **idéal** pour les agents :

- L'environnement est **structuré** (fichiers, tests, compilateur).
- Le retour est **vérifiable** : ça compile ? les tests passent ?
- L'agent peut **itérer** seul jusqu'à ce que ça marche.

<div class="colonnes">
<div>

**2021 — GitHub Copilot**
Autocomplétion intelligente, ligne par ligne.

</div>
<div>

**2024-2025 — Agents de code**
Claude Code, Cursor… qui *exécutent* des tâches entières.

</div>
</div>

---

## Ce que fait concrètement un agent de développement

À partir d'une demande en langage naturel, l'agent :

- 🔍 **Explore** le dépôt — lit les fichiers, comprend l'architecture
- ✍️ **Modifie** plusieurs fichiers de façon cohérente
- ▶️ **Exécute** des commandes — compile, lance les tests
- 🐞 **Lit les erreurs** et **se corrige** tout seul
- 🔁 **Itère** jusqu'à ce que la tâche soit accomplie

```text
« Ajoute l'authentification à deux facteurs »
  → lit le code d'auth existant
  → écrit le nouveau module + les tests
  → lance les tests → 2 échouent → corrige → tout passe ✅
```

<span class="note">C'est exactement « <em>tools in a loop to achieve a goal</em> » : l'agent boucle jusqu'à ce que les tests passent.</span>

---

## Le fil rouge de toute cette histoire

```text
1948  Shannon          prédire le mot suivant en comptant
1990s n-grammes        tables de fréquence
2003  Bengio           réseaux de neurones + vecteurs de mots
2013  Word2Vec         plongements sémantiques
2014  RNN / attention  mémoire et focalisation
2017  Transformer      l'attention à grande échelle
2020  GPT-3            émergence, apprentissage en contexte
2022  ChatGPT          alignement, dialogue grand public
2024+ Agents           le modèle agit : outils, code, autonomie
```

> **La même question depuis 1948** — « quel est le mot suivant ? » —
> à des échelles et avec des usages radicalement nouveaux.

---

## Pour aller plus loin

**Sur la définition d'« agent » (la source de cette section) :**

- Simon Willison — *« I think "agent" may finally have a definition worth using »*
  (18 sept. 2025) · **simonwillison.net/2025/Sep/18/agents/**
  → *« An LLM agent runs tools in a loop to achieve a goal. »*

**Jalons historiques évoqués :**

- C. Shannon (1948) — *A Mathematical Theory of Communication*
- Y. Bengio et al. (2003) — *A Neural Probabilistic Language Model*
- T. Mikolov et al. (2013) — *Word2Vec*
- A. Vaswani et al. (2017) — *Attention Is All You Need*

---

<!-- _class: titre -->
<!-- _paginate: false -->
<!-- _header: '' -->
<!-- _footer: '' -->

# Merci !

## Questions & discussion

<br>

D'une **table de fréquence** à un **collègue qui code**,
en passant par la même intuition fondatrice.

<br>

TÉLUQ — Québec · juin 2026
