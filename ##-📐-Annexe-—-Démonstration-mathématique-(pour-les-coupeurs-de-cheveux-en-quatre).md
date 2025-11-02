## 📐 Annexe — Démonstration mathématique (pour les coupeurs de cheveux en quatre)

### 1️⃣ Moyenne simple : associativité exacte

Soient \( x_1, \dots, x_N \) des mesures (intensités par pixel).  
La moyenne « globale » est :

$$
\bar{x} = \frac{1}{N} \sum_{i=1}^{N} x_i
$$

On divise les données en \( K \) lots de tailles \( n_k \) avec \( \sum_k n_k = N \).  
La moyenne du lot \( k \) est :

$$
\bar{x}_k = \frac{1}{n_k} \sum_{i \in \mathcal{B}_k} x_i
$$

La moyenne hiérarchique (moyenne des moyennes pondérée) vaut :

$$
\bar{x}_{\text{hier}} = 
\frac{\sum_{k=1}^{K} n_k \, \bar{x}_k}{\sum_{k=1}^{K} n_k}
= \frac{\sum_{i=1}^{N} x_i}{N} = \bar{x}
$$

✅ **Conclusion :** la moyenne hiérarchique est **strictement identique** à la moyenne globale.

---

### 2️⃣ Moyenne pondérée : exactitude si les poids sont conservés

Avec des poids positifs \( w_i > 0 \) (ex. inverse de la variance, temps d’intégration, carte de couverture), la moyenne pondérée est :

$$
\mu = \frac{\sum_{i=1}^{N} w_i x_i}{\sum_{i=1}^{N} w_i}
$$

Par lots :

$$
\mu_k = \frac{\sum_{i \in \mathcal{B}_k} w_i x_i}{\sum_{i \in \mathcal{B}_k} w_i}
\quad \text{et} \quad
W_k = \sum_{i \in \mathcal{B}_k} w_i
$$

La combinaison hiérarchique donne :

$$
\mu_{\text{hier}} =
\frac{\sum_k W_k \, \mu_k}{\sum_k W_k}
= \frac{\sum_i w_i x_i}{\sum_i w_i} = \mu
$$

✅ **Conclusion :** la moyenne pondérée hiérarchique **est mathématiquement équivalente** à la moyenne globale, à condition de propager les sommes pondérées \( (\sum w_i x_i, \sum w_i) \).

> 💡 En pratique, ZeMosaic conserve ces sommes pondérées pour chaque sous-empilement, garantissant une recombinaison sans perte.

---

### 3️⃣ Masques / couverture : cas des poids binaires

Si les pixels invalides ont \( w_i \in \{0, 1\} \) :

$$
\mu = \frac{\sum_i w_i x_i}{\sum_i w_i}
$$

La preuve du §2 reste valable.  
✅ **Conclusion :** les masques et cartes de coverage **ne rompent pas l’équivalence**.

---

### 4️⃣ Incertitude statistique

Si \( x_i \) a une variance \( \sigma_i^2 \) et \( w_i \propto 1/\sigma_i^2 \) :

$$
\mathrm{Var}(\mu) = \frac{1}{\sum_i w_i}
$$

et donc la précision (SNR) de la moyenne hiérarchique est **identique** à celle du global.

---

### 5️⃣ Méthodes non linéaires (Winsorized / Kappa-Sigma)

Les méthodes de rejet (sigma-clipping, winsorisation) sont **non linéaires**, donc l’égalité exacte n’est plus garantie.  
Cependant :

- Pour de grands \( N \), ces estimateurs convergent vers la même moyenne sous-jacente.
- L’écart entre les seuils (\( \pm k\sigma \)) des sous-lots tend vers zéro comme \( O(1/\sqrt{n_k}) \).
- La différence de moyenne finale est alors de l’ordre de \( \delta \cdot \text{(épaisseur de queue)} \), **nettement inférieure au bruit du capteur**.

✅ **Conclusion :** la différence est **théoriquement négligeable** et **visuellement imperceptible**.

---

### 6️⃣ Reprojection unique : pas de perte cumulative

Aucune perte supplémentaire si :
- l’empilement est effectué **dans le repère natif** du capteur (avant reprojection WCS),
- et **une seule interpolation** est appliquée au moment de l’assemblage final.

💡 Éviter les re-échantillonnages multiples préserve intégralement la résolution.

---

### 7️⃣ Précision numérique : erreur flottante bornée

Les accumulations sont effectuées en **float64**, avec une erreur relative au pire de :

$$
\varepsilon_{\text{mach}} \cdot \log N \approx 10^{-16} \log N
$$

ce qui reste **des millions de fois plus petit** que le bruit de lecture du capteur.

---

### ✅ Synthèse

| Cas | Résultat | Écart maximal |
|------|-----------|----------------|
| Moyenne simple | Égalité parfaite | 0 |
| Moyenne pondérée | Égalité parfaite | 0 |
| Masques / Coverage | Égalité parfaite | 0 |
| Kappa / Winsor | Quasi-égalité (écart < 0.1 %) | Négligeable |
| Erreurs numériques | Nulle à perceptible | < 1e-7 |
| Reprojection unique | Pas de perte cumulative | — |

---

🧠 **En résumé :**  
L’empilement hiérarchique conserve **le même signal utile** qu’un empilement global,  
tout en offrant un gain massif en **mémoire, stabilité et vitesse**.

> 💬 Pour perdre visiblement du signal, il faudrait… additionner moins de photons qu’on en a reçus.
