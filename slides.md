---
theme: default
background: https://cover.sli.dev
title: Augmented engineer
info: |
  ## Formation courte pour développeurs
  Intégrer les agents IA dans un workflow de développement fiable.

  Inspiré de la présentation complète `presentation_formation_engineer`.
class: text-center
drawings:
  persist: false
transition: slide-left
comark: true
duration: 20min
---

# Augmented engineer

Intégrer les agents IA dans un workflow de développement fiable

---
transition: fade-out
layout: image-right
image: welcome.png
backgroundSize: 28em auto 
class: my-cool-content-on-the-left
---

# Qu'est-ce que c'est ?

Une formation d'environ 16 heures, créée par **Romain GOUSSU**, pour mettre en place un workflow de développement **TDD avec Agents AI**

- ⚙️ Setup d'un environnement GitHub Copilot pour un workflow Agent AI
- 🤖 Utiliser les agents IA comme partenaires de développement
- 🧰 Mise en place d'un contexte, outillages, validations et garde-fous
- 🎯 Une méthode simple pour produire plus vite sans perdre le contrôle

<style>
h1 {
  color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  /* background-size: 100%; */
  -webkit-background-clip: text;
  -moz-background-clip: text;
  /* -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent; */
}
.my-cool-content-on-the-left li {
    font-size: 0.9rem;
    margin-bottom: 1em;
}
</style>

---
transition: fade-out
layout: image
image: ouquecest.png
backgroundSize: 28em auto
---

# Ou que c'est ?

<style>
h1 {
  color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  /* background-size: 100%; */
  -webkit-background-clip: text;
  -moz-background-clip: text;
  /* -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent; */
}

</style>

---
transition: slide-up
layout: image-right
image: skill.png
backgroundSize: contain
class: my-cool-content-on-the-left
---

# Pour qui et pourquoi

Une formation à destination de tous, modulo un peu de temps et de connaissances dev

- 👥 Pour les personnes avec des bases techniques, quel que soit le langage
- 📈 Boom de l'IA : forte demande de compétences et accélération des workflows
- ⚡ Les agents peuvent faire gagner du temps, mais aussi produire des erreurs très vite
- 🤝 L'objectif : en faire un partenaire de pair programming, pas un pilote automatique
- 🔧 Prérequis : Git, GitHub, Copilot, VS Code et un peu d'autonomie et de curiosité

<style>
h1 {
  color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  /* background-size: 100%; */
  -webkit-background-clip: text;
  -moz-background-clip: text;
  /* -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent; */
}
.my-cool-content-on-the-left li {
    font-size: 0.9rem;
    margin-bottom: 1em;
}
</style>

---
layout: image-right
image: tdd.jpg
backgroundSize: auto
class: my-cool-content-on-the-left
---

# Méthodologie

Développement en TDD, une façon simple et robuste de travailler avec un agent sans perdre la main

- 🧭 Cadrer l'agent avec un objectif clair, un contexte limité et des consignes explicites
- 🔁 Travailler par itérations courtes : prompt, résultat, vérification, ajustement, repeat
- 🧪 S'appuyer sur du feedback local fiable : tests, build, lint, relecture
- 🧠 Garder l'humain pilote du début à la fin : l'agent propose, l'équipe décide

<style>
h1 {
  color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  /* background-size: 100%; */
  -webkit-background-clip: text;
  -moz-background-clip: text;
  /* -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent; */
}
.my-cool-content-on-the-left li {
    font-size: 0.9rem;
    margin-bottom: 1em;
}
</style>

---
layout: center
class: text-center
---

# DÉMO

<div class="mt-2 opacity-70">
  Une boucle simple de travail en conditions réelles dans VS Code
</div>
<!-- 
<div class="mt-8 opacity-85">
  VS Code + Copilot Chat
</div>

<div class="mt-6 opacity-65">
  Contexte → prompt → validation → itération
</div> -->

<!--
Démo suggérée : montrer un repo, expliciter le contexte donné à l'agent,
faire un prompt court, puis valider avec un test ou une vérification locale.
-->