<img width="1515" height="460" alt="image" src="https://github.com/user-attachments/assets/25ad6b4c-92d6-470f-bb99-0a3f8b1f196d" />

Lorsqu’une mosaïque est composée de nombreuses tuiles, chaque image présente de légères différences de luminosité, de fond de ciel ou de transparence atmosphérique.  
Ces écarts provoquent souvent des **coutures visibles** une fois les tuiles assemblées.  
ZeMosaic propose plusieurs mécanismes pour homogénéiser l’éclairement et la couleur entre les tuiles avant la composition finale.

---

## 🔹 Ajustement photométrique inter-tuiles

Active la **correction de luminosité et de fond de ciel entre les tuiles**.  
ZeMosaic compare les zones de recouvrement entre les images pour calculer, pour chaque tuile, un **gain (multiplicatif)** et un **offset (additif)** afin d’harmoniser leur niveau photométrique.

| Paramètre | Description | Valeur conseillée |
|------------|--------------|-------------------|
| **Taille de prévisualisation (px)** | Taille (en pixels) des vignettes réduites utilisées pour mesurer les différences de fond entre les tuiles. Une valeur plus élevée améliore la stabilité mais augmente légèrement le temps de calcul. | 512 (entre 256 et 1024) |
| **Chevauchement minimal** | Fraction minimale de recouvrement entre deux tuiles pour qu’elles soient prises en compte. | 0.05 |
| **Plage de percentiles ciel** | Intervalle statistique utilisé pour estimer la valeur du fond de ciel (les étoiles et nébulosités sont ignorées). | 30.0 à 70.0 |
| **Sigma de clipping robuste** | Seuil de rejet des valeurs extrêmes (en σ). Plus la valeur est basse, plus le filtrage est strict. | 2.5 |

> 💡 **Astuce :**  
> Si votre mosaïque contient de larges zones de nébulosités, augmentez la taille de prévisualisation (par ex. 768 ou 1024 px) pour obtenir un fond de ciel plus représentatif.

---

## 🔸 Auto-ajuster les paramètres inter-tuiles

Lorsque cette case est cochée ✅, ZeMosaic **adapte automatiquement** les paramètres précédents (chevauchement, percentiles, sigma…) selon le nombre total de tuiles et la dispersion photométrique observée.

- Recommandé **au-delà de 20 tuiles**  
- Optimise le compromis entre précision et stabilité  
- Évite les sur-corrections dans les zones peu recouvertes

> 🧠 **En résumé :**  
> Cette option permet à ZeMosaic de choisir intelligemment les paramètres d’égalisation en fonction de votre projet — vous n’avez rien à régler manuellement.

---

## 🔹 Renormalisation en deux passes basée sur la coverage

Cette option améliore encore la cohérence photométrique après la première passe d’égalisation.  
Elle s’appuie sur la **carte de couverture** (*coverage map*) pour lisser les différences résiduelles entre tuiles.

| Paramètre | Description | Valeur conseillée |
|------------|--------------|-------------------|
| **Flou coverage σ (px)** | Rayon du flou gaussien appliqué à la carte de couverture (en pixels). Plus la valeur est grande, plus la correction est douce. | 50 (entre 30 et 100 selon la densité de tuiles) |
| **Borne de gain par tuile [min, max]** | Limite la variation de gain appliquée à chaque tuile pour éviter les amplifications excessives. | 0.85 → 1.18 |

> 🧩 Cette double passe permet d’obtenir une **transition fluide** entre les tuiles, en pondérant leur contribution selon le recouvrement effectif.  
> Idéal lorsque le fond de ciel n’est pas uniforme (gradients, pollution lumineuse variable, etc.).

> ⚠️ **Conseil :**  
> Gardez cette option activée dans la plupart des cas.  
> Vous pouvez la désactiver pour gagner un peu de temps si toutes les tuiles proviennent d’une même session parfaitement homogène.

---

## 🔹 Normalisation centre → bord (Phase 3)

Cette étape indépendante intervient avant l’assemblage final.  
ZeMosaic sélectionne une **tuile centrale de référence** (généralement la plus proche du centre de la mosaïque) et normalise progressivement les autres vers l’extérieur.

| Paramètre | Description | Valeur conseillée |
|------------|--------------|-------------------|
| **Prévisualisation pour recouvrements (px)** | Taille de la vignette utilisée pour mesurer le recouvrement avec la tuile de référence. | 256 |
| **Fraction de recouvrement minimale** | Pourcentage minimal d’intersection pour qu’une tuile soit comparée à la tuile centrale. | 0.03 |
| **Plage de percentiles ciel** | Intervalle des valeurs de ciel prises en compte pour la comparaison photométrique. | 25.0 → 60.0 |
| **Sigma de clip robuste** | Écarte les valeurs extrêmes lors du calcul du gain et de l’offset. | 2.5 |

> 💬 **Principe :**  
> ZeMosaic aligne les tuiles en chaîne depuis le centre vers l’extérieur, garantissant une évolution douce du fond de ciel.  
> Cette approche réduit fortement les sauts de luminosité sur les mosaïques très étendues.

---

## 🧾 Recommandations générales

| Type de mosaïque | Options recommandées |
|------------------|----------------------|
| < 10 tuiles homogènes | Ajustement inter-tuiles ✅ |
| 10 – 30 tuiles | Inter-tuiles + Auto-ajustement ✅✅ |
| > 30 tuiles ou variations fortes du ciel | Inter-tuiles + Auto-ajustement + Renormalisation 2 passes ✅✅✅ |
| Mosaïque multi-sessions | Tous activés (y compris normalisation centre → bord) ✅✅✅✅ |

---

> 💡 **À retenir :**  
> Les valeurs par défaut offrent déjà un excellent équilibre pour la plupart des caméras (Seestar S50, C11, etc.).  
> Inutile de tout modifier : ces réglages sont conçus pour fonctionner automatiquement, tout en laissant la possibilité d’un ajustement fin pour les mosaïques complexes.

---

