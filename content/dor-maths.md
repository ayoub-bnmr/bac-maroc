---
title: "Limites et continuité : cours et exercice corrigé"
description: "Cours de maths 2e bac sur les limites et la continuité, avec un exercice corrigé pas à pas : continuité en un point, théorème des valeurs intermédiaires."
slug: dorous/maths-limites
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
<p class="lead">Les limites et la continuité ouvrent presque toujours le sujet national de maths. Ce sont des points faciles à sécuriser : les questions sont courtes et la méthode est répétitive.</p>

<h2>1. Limite finie en un point</h2>
<p>On dit que f admet la limite L en a si, pour tout intervalle ouvert contenant L, il existe un intervalle ouvert contenant a dont l'image par f est incluse dans le premier. En pratique, on calcule :</p>
<ul>
<li>par substitution directe quand la fonction est définie en a ;</li>
<li>par factorisation quand on obtient la forme indéterminée 0/0 ;</li>
<li>par le taux d'accroissement quand la limite est celle de (f(x) − f(a))/(x − a), qui vaut alors f′(a) si f est dérivable en a.</li>
</ul>

<h2>2. Formes indéterminées à connaître</h2>
<div class="table-wrap"><table><thead><tr><th>Forme</th><th>Méthode</th></tr></thead><tbody>
<tr><td>0/0</td><td>Factoriser par (x − a), ou multiplier par la quantité conjuguée s'il y a une racine</td></tr>
<tr><td>∞/∞</td><td>Mettre le terme de plus haut degré en facteur au numérateur et au dénominateur</td></tr>
<tr><td>∞ − ∞</td><td>Factoriser, ou multiplier par la quantité conjuguée</td></tr>
<tr><td>0 × ∞</td><td>Transformer en quotient</td></tr>
</tbody></table></div>

<h2>3. Continuité en un point</h2>
<p>f est continue en a si f est définie en a, si la limite en a existe, et si cette limite vaut f(a). Pour une fonction définie par morceaux, on calcule la limite à gauche, la limite à droite, et on les compare à la valeur en a.</p>

<h2>4. Théorème des valeurs intermédiaires (TVI)</h2>
<p>Si f est continue sur [a, b] et si f(a) et f(b) sont de signes contraires, alors l'équation f(x) = 0 admet au moins une solution dans ]a, b[. Si, de plus, f est strictement monotone sur [a, b], cette solution est unique.</p>
<p>La rédaction attendue en trois temps : continuité, signes opposés, monotonie. Sauter le premier ou le troisième coûte la moitié des points.</p>

<h2>Exercice corrigé</h2>
<p><strong>Énoncé.</strong> Soit f définie sur ℝ par f(x) = (x² − 3x + 2)/(x − 1) pour x ≠ 1. Peut-on choisir f(1) pour que f soit continue en 1 ?</p>
<p><strong>Étape 1 — forme indéterminée.</strong> En x = 1, le numérateur vaut 1 − 3 + 2 = 0 et le dénominateur vaut 0. On est devant 0/0.</p>
<p><strong>Étape 2 — factorisation.</strong> Le trinôme x² − 3x + 2 a pour racines 1 et 2, donc x² − 3x + 2 = (x − 1)(x − 2).</p>
<p><strong>Étape 3 — simplification.</strong> Pour x ≠ 1, f(x) = (x − 1)(x − 2)/(x − 1) = x − 2.</p>
<p><strong>Étape 4 — limite.</strong> lim (x→1) f(x) = 1 − 2 = −1.</p>
<p><strong>Étape 5 — conclusion.</strong> La limite existe et vaut −1. En posant f(1) = −1, on a lim (x→1) f(x) = f(1) : f est continue en 1. Aucune autre valeur ne convient.</p>
<p><strong>Ce que le correcteur attend.</strong> La mention de la forme indéterminée, la factorisation écrite, la simplification valable seulement pour x ≠ 1, puis la conclusion avec les trois conditions de continuité. Une réponse qui donne seulement « f(1) = −1 » sans les étapes obtient un tiers des points.</p>

<h2>Exercice 2 : TVI</h2>
<p><strong>Énoncé.</strong> Montrer que l'équation x³ + 3x − 1 = 0 admet une solution unique dans ]0, 1[.</p>
<p><strong>Corrigé.</strong> Soit g(x) = x³ + 3x − 1, continue et dérivable sur ℝ. g′(x) = 3x² + 3 &gt; 0 pour tout x, donc g est strictement croissante sur ℝ, donc sur [0, 1]. g(0) = −1 &lt; 0 et g(1) = 1 + 3 − 1 = 3 &gt; 0. Les deux valeurs sont de signes contraires et g est continue et strictement monotone : d'après le TVI, l'équation g(x) = 0 admet une unique solution dans ]0, 1[.</p>
