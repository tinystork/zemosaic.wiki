<html>
<body>
<!--StartFragment--><h1 data-start="317" data-end="378">🎨 Ajustement photométrique inter-tuiles et renormalisation</h1>
<img width="1515" height="460" alt="image" src="https://github.com/user-attachments/assets/25ad6b4c-92d6-470f-bb99-0a3f8b1f196d" />

<p data-start="380" data-end="766">Lorsqu’une mosaïque est composée de nombreuses tuiles, chaque image présente de légères différences de luminosité, de fond de ciel ou de transparence atmosphérique.<br data-start="544" data-end="547">
Ces écarts provoquent souvent des <strong data-start="581" data-end="602">coutures visibles</strong> une fois les tuiles assemblées.<br data-start="634" data-end="637">
ZeMosaic propose plusieurs mécanismes pour homogénéiser l’éclairement et la couleur entre les tuiles avant la composition finale.</p>
<hr data-start="768" data-end="771">
<h2 data-start="773" data-end="816">🔹 Ajustement photométrique inter-tuiles</h2>
<p data-start="818" data-end="1089">Active la <strong data-start="828" data-end="892">correction de luminosité et de fond de ciel entre les tuiles</strong>.<br data-start="893" data-end="896">
ZeMosaic compare les zones de recouvrement entre les images pour calculer, pour chaque tuile, un <strong data-start="993" data-end="1017">gain (multiplicatif)</strong> et un <strong data-start="1024" data-end="1044">offset (additif)</strong> afin d’harmoniser leur niveau photométrique.</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Paramètre | Description | Valeur conseillée
-- | -- | --
Taille de prévisualisation (px) | Taille (en pixels) des vignettes réduites utilisées pour mesurer les différences de fond entre les tuiles. Une valeur plus élevée améliore la stabilité mais augmente légèrement le temps de calcul. | 512 (entre 256 et 1024)
Chevauchement minimal | Fraction minimale de recouvrement entre deux tuiles pour qu’elles soient prises en compte. | 0.05
Plage de percentiles ciel | Intervalle statistique utilisé pour estimer la valeur du fond de ciel (les étoiles et nébulosités sont ignorées). | 30.0 à 70.0
Sigma de clipping robuste | Seuil de rejet des valeurs extrêmes (en σ). Plus la valeur est basse, plus le filtrage est strict. | 2.5

</div></div>
<hr data-start="5460" data-end="5463">
<blockquote data-start="5465" data-end="5770">
<p data-start="5467" data-end="5770">💡 <strong data-start="5470" data-end="5485">À retenir :</strong><br data-start="5485" data-end="5488">
Ces options sont conçues pour être robustes. Les valeurs par défaut fonctionnent déjà très bien, même avec d’autres caméras que le Seestar S50.<br data-start="5633" data-end="5636">
Vous pouvez affiner les paramètres uniquement si vous cherchez à optimiser la transition photométrique dans des mosaïques complexes.</p>
</blockquote>
<!--EndFragment-->
</body>
</html>