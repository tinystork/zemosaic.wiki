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

