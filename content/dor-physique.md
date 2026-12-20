---
title: "Dipôle RC : cours et exercice corrigé"
description: "Charge et décharge d'un condensateur : constante de temps, équation différentielle, et un exercice corrigé avec calculs, pour l'épreuve de physique du bac."
slug: dorous/physique-rc
layout: article
section: دروس وتمارين
lang: fr
dir: ltr
date: 2026-12-20
updated: 2026-12-20
checked: 20 décembre 2026
print: yes
priority: 0.8
---
<p class="lead">Le dipôle RC est un classique du national : une question de cours, une équation différentielle, un calcul de constante de temps et une lecture de courbe. C'est aussi l'un des exercices les plus rentables, parce que la méthode ne change jamais.</p>

<h2>1. Le condensateur</h2>
<p>Un condensateur de capacité C stocke une charge q sous une tension u : <strong>q = C · u</strong>, avec q en coulombs, C en farads, u en volts. L'intensité du courant qui le traverse s'écrit <strong>i = dq/dt = C · du/dt</strong>.</p>

<h2>2. Charge à travers une résistance</h2>
<p>Circuit série : générateur de f.é.m. E, résistance R, condensateur C initialement déchargé. La loi des mailles donne E = u_R + u_C, soit E = R·i + u_C. Avec i = C·du_C/dt :</p>
<blockquote><p>R·C·(du_C/dt) + u_C = E</p></blockquote>
<p>La solution, avec u_C(0) = 0, est :</p>
<blockquote><p>u_C(t) = E · (1 − e^(−t/τ)), avec τ = R·C</p></blockquote>
<p>τ est la constante de temps, en secondes. Au bout de τ, la tension atteint 63 % de E ; au bout de 5τ, la charge est pratiquement terminée (99 %).</p>

<h2>3. Décharge</h2>
<p>On débranche le générateur : R·C·(du_C/dt) + u_C = 0, avec u_C(0) = E. La solution est u_C(t) = E · e^(−t/τ). L'intensité change de signe : le condensateur se comporte comme un générateur.</p>

<h2>Exercice corrigé</h2>
<p><strong>Énoncé.</strong> On charge un condensateur C = 4,7 µF à travers R = 10 kΩ sous une tension E = 6,0 V. Calculer τ, la tension aux bornes du condensateur à t = τ, et le temps nécessaire pour que la charge soit considérée comme terminée.</p>
<p><strong>1. Constante de temps.</strong> τ = R·C = 10 000 × 4,7 × 10⁻⁶ = 4,7 × 10⁻² s = 47 ms.</p>
<p><strong>2. Tension à t = τ.</strong> u_C(τ) = E(1 − e⁻¹) = 6,0 × (1 − 0,368) = 6,0 × 0,632 = 3,8 V. C'est la définition de la constante de temps : 63 % de la tension finale.</p>
<p><strong>3. Fin de charge.</strong> On considère la charge terminée à 5τ : 5 × 47 ms = 235 ms, soit environ 0,24 s.</p>
<p><strong>Ce que le correcteur attend.</strong> La formule littérale avant le calcul, l'unité à chaque résultat (ms ou s, V), et la justification du 5τ. Un résultat sans unité perd la moitié de la note de la question, même s'il est juste.</p>

<h2>Les erreurs qui reviennent</h2>
<ul>
<li>Confondre µF et F : 4,7 µF = 4,7 × 10⁻⁶ F, pas 4,7 × 10⁻³ F.</li>
<li>Oublier que l'intensité est négative pendant la décharge.</li>
<li>Écrire u_C = E·e^(−t/τ) pour la charge (c'est la formule de la décharge).</li>
<li>Donner un résultat sans unité.</li>
</ul>
