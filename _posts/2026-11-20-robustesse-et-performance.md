---
layout: post
title: "Robustesse et Performance : une vision d'optimisation"
date: 2026-11-20 10:00:00+0100
description: Les notions de performance et de robustesse d'Olivier Hamant, vues à travers le prisme de l'optimisation.
tags: reflexion optimisation
related_posts: false
---

J'ai récemment lu un livre d'Olivier Hamant qui discute de deux phénomènes majeurs qui marqueront la société dans les années à venir, à savoir les fluctuations climatiques et la diminution des stocks énergétiques. Sa thèse est la suivante: dans un monde sans fluctuation, et où les ressources énergétiques sont abondantes, il est possible d'optimiser les processus nécessaires à la création de la richesse, et à la "vie moderne" en général, dans une optique de performance pure: par exemple, pour la production d'eau potable en France, on délocalise la production de matériaux nécessaires dans des pays comme la Chine, car les coûts sont moindres. Cette délocalisation peut se dérouler sans accrocs dans un monde stable. Dans un monde instable où des phénomènes soit politiques et humains (guerre, pressions diplomatiques et économiques, interdépendances), soit liées au climat/météorologiques (sécheresse..) peuvent intervenir, ce processus peut mener à une série de coupures, voire devenir impossible. La deuxième partie de sa thèse concerne la manière avec laquelle procéder pour pouvoir vivre dans un monde qui deviendra instable, au point de vue climatique et énergétique: il parle de "robustesse", qui accepte la perte de performance dans le meilleur scénario mais qui est plus résistant à des fluctuations externes et imprévisibles. Avec ce postulat, il donne une série d'exemples tirés de la biologie, du monde naturel, de l'humain, et donne des propositions d'approche pour arriver à un monde plus robuste, qui deviendrait par ailleurs, plus connecté humainement et vis-à-vis du monde naturel.
Sa conclusion est plutôt optimiste: si aujourd'hui, le monde est divisé, c'est en partie dû à l'énergie infinie et la stabilité climatique. La transition entre le monde actuel et le "monde d'après" ne sera pas sans conséquences graves pour la planète et la biodiversité actuelle. Il prédit cependant un monde de collaboration, sans hyperconcentration des richesses et de pouvoirs technocratiques.

## Formalisation

J'ai voulu formuler ces concepts de performance et robustesse à travers le prisme de l'optimisation. La performance correspond à un problème d'optimisation, à la fois de temps, d'argent.

Nous avons un objectif $$J$$, qui peut être une somme de plusieurs facteurs, par exemple l'argent, le temps d'éxecution (négatif). Cet objectif dépend de la stratégie $$A$$, on note $$J(A)$$. On ajoute une hypothèse que le monde ne change pas, la distribution des états du système $$S$$ est connue, et ne fluctue pas trop. Le système, ce sont par exemple les ressources énergétiques, les matières premières, les conditions climatiques. Le but est de trouver la stratégie $$S$$ qui maximise $$J$$:

$$
\begin{equation}
  \max_A M_p[J(A)] \quad \text{s.t} \quad p(S) \, \text{known and concentrated around likely events}
\end{equation}
$$

where $$M_p[\cdot]$$ is a statistic calculated on the distribution $$p$$, for instance the expectation $$\mathbb{E}$$, the maximum over the distribution, or another metric.

Le scénario fluctuant fait l'hypothèse que $$p$$ contient plus d'éléments hors de la distribution originale. Par ailleurs, on dénote deux scénarios différents : le scénario où l'on connait la distribution $$p$$, et celui où on ne la connait pas, plus utile en pratique.

Quand on la connait, on peut reformuler le problème comme de l'optimisation:

$$
\begin{equation}
  \max_A J(A) \quad \text{s.t} \quad p(S) \, \text{known and broader}
\end{equation}
$$

Quand on ne la connait pas, il faut partir du principe qu'elle peut évoluer. La question devient:

$$
\begin{equation}
  \max_A M_{p}[J(A)] \quad \text{s.t} \quad p(S) \, \text{unknown}
\end{equation}
$$

En principe, si la distribution est totalement inconnue, on ne peut pas avoir de garanties, et il est possible que des évènements à faibles probabilité fassent exploser la mean.

Plus concrètement: L'objectif $$J$$ dépend du scénario est une fonction qui définit comment les êtres d'un système se portent, en incluant l'écosystème. Il faut y inclure des éléments psychologiques tels que le bien-être, comment la richesse influe sur celui-ci. En réalité, la performance et la robustesse ont deux objectifs différents: la performance cherche à maximiser la richesse, tandis que la robustesse cherche à maximiser un indice de bonne santé, de vie collective d'un système.

On peut cependant placer les deux sous le point de vue de l'horizon de temps de la maximisation de la performance, un système performant ne voit pas le temps "long". Par ailleurs, un système robuste

En réalité, les objectifs sont différents:
la performance cherche à maximiser la performance, tandis que la robustesse cherche à mamximiser l'espérance de vie d'un système, ce qui passe

La question que nous posons ici est: l'IA peut-elle être utile dans un monde fluctuant ? Quelle est la quantité d'énergie nécessaire à la réduction
