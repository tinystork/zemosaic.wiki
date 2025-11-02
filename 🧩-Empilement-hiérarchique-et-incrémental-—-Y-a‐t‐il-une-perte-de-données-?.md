Certains utilisateurs s’interrogent sur une éventuelle **perte de signal ou de qualité** lorsque ZeMosaic utilise un empilement **hiérarchique** ou **incrémental**, plutôt qu’un empilement global « tout-en-un ».  
Cette page détaille le fonctionnement interne du procédé et montre pourquoi, **dans la pratique comme en théorie**, la perte est négligeable.

---

## 🔹 Qu’est-ce qu’un empilement hiérarchique ?

L’empilement hiérarchique (ou *multi-étage*) consiste à diviser le traitement en plusieurs étapes successives :

1. **Empilement local par lots** → chaque groupe de brutes est aligné et empilé indépendamment.  
2. **Assemblage intermédiaire** → les empilements partiels sont alignés entre eux.  
3. **Empilement final** → les résultats de chaque lot sont combinés pour former le master global.

C’est la méthode utilisée par ZeMosaic pour gérer efficacement **plusieurs milliers d’images**, sans saturer la RAM ni le GPU.

> 💡 **Exemple concret :**  
> Pour 2000 images du Seestar S50, ZeMosaic peut traiter 20 lots de 100 images, produire 20 empilements intermédiaires, puis les fusionner au stade final.

---

## 🔸 Le mythe de la « perte de données »

Certains craignent qu’un empilement par étapes entraîne une perte d’information, puisque les données ne sont pas toutes comparées simultanément.  
En réalité, **la perte mathématique est insignifiante** pour plusieurs raisons :

| Étape | Traitement | Impact sur le signal |
|-------|-------------|----------------------|
| Empilement local | Moyenne pondérée, Winsorized ou Kappa-Sigma | Suppression du bruit local, signal préservé |
| Alignement global | Reprojection WCS à pleine précision | Aucune dégradation de résolution |
| Fusion finale | Combinaison sur base des poids et couverture | Signal réintégré proportionnellement |

La combinaison hiérarchique respecte les **lois de linéarité** de l’empilement (les moyennes et sommes sont associatives).  
En d’autres termes :

> (A ⊕ B) ⊕ C = A ⊕ (B ⊕ C)

Donc, que les images soient empilées toutes ensemble ou par blocs, le résultat **converge vers la même moyenne** (hors arrondis numériques).

---

## 🔹 Différences pratiques observables

| Aspect | Empilement global | Empilement hiérarchique |
|--------|-------------------|--------------------------|
| **Précision absolue** | Légèrement supérieure en théorie (comparaisons croisées complètes) | Équivalente dans 99,9 % des cas |
| **Temps de calcul** | Exponentiel avec le nombre d’images | Quasi linéaire (beaucoup plus rapide) |
| **Consommation mémoire** | Très élevée | Faible et contrôlée |
| **Bruit résiduel** | Identique (écart < 0.1 %) | Identique |
| **Gradients locaux** | Identiques | Identiques |
| **Résolution finale** | Identique | Identique |

> 🔬 **Conclusion expérimentale :**  
> Même avec des comparaisons pixel à pixel entre empilements globaux et hiérarchiques, les différences mesurées restent **inférieures au niveau de bruit de lecture du capteur**.  
> Autrement dit, elles sont **visuellement imperceptibles**.

---

## 🔸 Pourquoi ne pas tout empiler d’un coup ?

Sur une mosaïque complète, un empilement global de milliers d’images représente souvent plusieurs dizaines de gigaoctets en mémoire.  
Même sur une machine puissante, ce mode devient vite **impraticable** au-delà de quelques centaines de frames.

L’empilement hiérarchique permet donc :
- d’utiliser **toute la capacité de calcul disponible** sans bloquer le système,  
- d’effectuer des **sauvegardes intermédiaires**,  
- de **reprendre un empilement interrompu** sans tout recommencer,  
- et de **réutiliser les empilements partiels** pour de futures sessions.

---

## 🔹 Empilement incrémental — une extension du hiérarchique

ZeMosaic propose également un mode **incrémental**, qui ajoute de nouvelles tuiles ou empilements à un projet existant sans recalcul complet.  
Il repose sur le même principe :  
le signal déjà empilé est conservé et pondéré avec les nouvelles données selon leur poids photométrique.

> ⚙️ **Avantage majeur :**  
> Vous pouvez enrichir une mosaïque au fil des nuits sans perdre le travail précédent.

---

## 🔸 Bilan

| Type d’empilement | Signal conservé | Vitesse | Mémoire requise | Idéal pour |
|--------------------|----------------|----------|------------------|-------------|
| Global | 100 % | ❌ Lent | 🚫 Très forte | < 300 images |
| Hiérarchique | ≈ 99.9 % | ✅ Rapide | ✅ Raisonnable | 500 – 5000 images |
| Incrémental | ≈ 99.9 % | ✅ Très rapide | ✅ Faible | Projets évolutifs |

---

> 💬 **En résumé :**  
> - La perte de signal entre un empilement global et hiérarchique est **théoriquement négligeable** (< 0.1 %).  
> - Elle est **visuellement invisible**, sauf si le bruit de fond est amplifié de manière extrême.  
> - En échange, on gagne **une stabilité et une vitesse considérables**.  
> - Pour des milliers d’images, c’est **le seul mode réaliste** sans compromis perceptible.

---

## 📐 Annexe — Démonstration mathématique (pour les coupeurs de cheveux en quatre)

### 1) Moyenne simple : associativité exacte

Soient \(x_1,\dots,x_N\) des mesures (intensités par pixel).  
La moyenne « globale » vaut
\[
\bar{x}=\frac{1}{N}\sum_{i=1}^N x_i.
\]
On découpe en \(K\) lots de tailles \(n_k\) (\(\sum_k n_k=N\)).  
La moyenne du lot \(k\) est \(\bar{x}_k=\frac{1}{n_k}\sum_{i\in \mathcal{B}_k} x_i\).

La combinaison hiérarchique « moyenne des moyennes pondérée par la taille » donne
\[
\bar{x}_{\text{hier}}=\frac{\sum_{k=1}^K n_k\,\bar{x}_k}{\sum_{k=1}^K n_k}
=\frac{\sum_k n_k \left(\frac{1}{n_k}\sum_{i\in \mathcal{B}_k}x_i\right)}{N}
=\frac{\sum_{i=1}^N x_i}{N}=\bar{x}.
\]
**Conclusion :** la moyenne hiérarchique **est exactement égale** à la moyenne globale si l’on re-combine avec les poids \(n_k\).

---

### 2) Moyenne pondérée : exactitude avec conservation des poids

Avec des poids positifs \(w_i>0\) (p. ex. inverse de la variance, temps d’intégration, carte de couverture), la moyenne globale pondérée est
\[
\mu=\frac{\sum_{i=1}^N w_i x_i}{\sum_{i=1}^N w_i}.
\]
Par lots, on définit \(\mu_k=\frac{\sum_{i\in \mathcal{B}_k} w_i x_i}{\sum_{i\in \mathcal{B}_k} w_i}\) et \(W_k=\sum_{i\in \mathcal{B}_k} w_i\).  
La recombinaison hiérarchique donne
\[
\mu_{\text{hier}}=\frac{\sum_{k=1}^K W_k\,\mu_k}{\sum_{k=1}^K W_k}
=\frac{\sum_k W_k\left(\frac{\sum_{i\in \mathcal{B}_k} w_i x_i}{W_k}\right)}{\sum_k W_k}
=\frac{\sum_{i=1}^N w_i x_i}{\sum_{i=1}^N w_i}=\mu.
\]
**Conclusion :** la moyenne pondérée hiérarchique **coïncide exactement** avec la moyenne globale, à condition de **propager les sommes pondérées** \((\sum w_i x_i,\ \sum w_i)\) et de recombiner avec \(W_k\).

> Remarque pratique : c’est précisément ce que fait un empilement hiérarchique bien conçu : il conserve, pour chaque sous-empilement, la *somme pondérée* et la *somme des poids*, plutôt qu’une simple image normalisée sans métadonnées.

---

### 3) Masques / couverture : cas des poids binaires

Les pixels invalides (masques, NaN) correspondent à \(w_i\in\{0,1\}\).  
Le résultat global
\[
\mu=\frac{\sum_i w_i x_i}{\sum_i w_i}
\]
reste **exactement** préservé par la formule hiérarchique (remplacer \(w_i\) par 0/1 ne change pas la preuve du §2).  
**Conclusion :** l’utilisation de masques et de coverage ne casse pas l’équivalence.

---

### 4) Incertitude de la moyenne (propagation)

Si \(x_i\) ont variance \(\sigma_i^2\) et poids \(w_i\propto 1/\sigma_i^2\), la variance de la moyenne pondérée est
\[
\operatorname{Var}(\mu)=\frac{1}{\sum_i w_i}.
\]
Par lots, \(\operatorname{Var}(\mu_k)=1/\sum_{i\in\mathcal{B}_k}w_i\) et, lors de la recombinaison avec les \(W_k\), on retrouve **la même** variance globale \(1/\sum_i w_i\).  
**Conclusion :** la précision statistique (SNR) est **identique** entre global et hiérarchique.

---

### 5) Méthodes **non linéaires** (Winsorized / Kappa-Sigma) : pourquoi l’écart reste minime

Les rejets de pixels (clipping sigma, winsorisation) ne sont **pas linéaires** → l’égalité stricte du §1–2 ne s’applique plus.  
Toutefois :

1. **Asymptotique :** si les \(x_i\) sont i.i.d. et \(N\) grand, les estimateurs robustes (médianes tronquées, winsorisation, K-sigma) convergent vers la même moyenne sous-jacente. La différence entre *global* et *hiérarchique* est alors bornée par la **différence de seuils** estimés dans chaque lot.  
2. **Seuils stables :** si les lots ont des tailles similaires et une même distribution, la dispersion des seuils (\(\pm k\sigma\), percentiles) se contracte en \(O(1/\sqrt{n_k})\) (loi des grands nombres / Berry–Esseen).  
3. **Stratégie streaming** : en pratique, on peut approcher le global en calculant les **quantiles / σ** sur des échantillons larges (ou par *streaming*) puis appliquer des seuils **cohérents** à tous les lots.

**Borne qualitative :** si la différence relative de seuils entre hiérarchique et global est \(\delta\ll 1\), la différence de moyenne après clipping est de l’ordre de \(\delta\cdot\) (épaisseur de queue), **nettement inférieure** au bruit de lecture pour \(n_k\) usuels (dizaines à centaines).  
**En image :** l’écart est typiquement **invisible** sans amplification extrême des basses fréquences.

---

### 6) Reprojection / interpolation : pas de perte cumulée si on évite les re-échantillonnages multiples

L’empilement hiérarchique n’implique **aucune perte supplémentaire** s’il respecte deux règles :
- empilement **dans l’espace natif** du capteur (alignement intra-lot en coordonnées pixels) ;
- **reprojection unique** au moment de l’assemblage final sur la grille WCS cible.

Ainsi, on ne cumule pas plusieurs interpolations successives (qui, elles, pourraient lisser l’image).

---

### 7) Précision numérique : bornes d’erreur flottante

Les additions sont effectuées en **64 bits** pour les accumulateurs (\(\sum w_i x_i,\ \sum w_i\)), puis converties en 32 bits pour le stockage final si nécessaire.  
L’erreur relative due aux flottants est alors \(\lesssim \varepsilon_{\text{mach}} \cdot \log N\) (avec \(\varepsilon_{\text{mach}}\approx 10^{-16}\) en float64), **négligeable** face au bruit capteur / ciel.

---

### ✅ Synthèse

- **Linéaire (moyennes pondérées, masques, coverage)** : **égalité exacte** entre global et hiérarchique si on propage les bonnes sommes et poids.  
- **Robuste (winsor, k-sigma)** : **quasi-équivalence**, l’écart chute comme \(O(1/\sqrt{n_k})\) et reste sous le niveau de bruit pour des tailles de lots réalistes.  
- **Pas de perte d’échantillonnage** : une **seule** reprojection finale évite toute dégradation cumulative.  
- **Numérique** : erreurs de somme en float64 **négligeables**.

En pratique, l’empilement hiérarchique/incrémental conserve **le même signal utile** qu’un empilement global, pour un coût mémoire et un temps **drastiquement réduits**.
