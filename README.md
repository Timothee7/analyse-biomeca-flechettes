# Analyse biomécanique du lancer de fléchettes

Projet réalisé dans le cadre du Master 1 Sciences du Numérique et Sport (EUR Digisport, Rennes), UE Modélisation biomécanique.

**[Lire le rapport complet](Rapport_Final.pdf)**

## Objectif
Est-ce que la qualité d'une fléchette modifie le geste du lanceur ?
Nous avons comparé des lancers avec une fléchette de compétition (Target Hydro, 23 g, tungstène) et une fléchette premier prix (Canaveral T100, 14 g, acier).

## Protocole
- Capture de mouvement au **laboratoire M2S** (plateforme Immermove, **27 caméras Qualisys**)
- 16 marqueurs placés sur le haut du corps
- Cible et distance aux normes officielles (PDC)
- 10 lancers (5 par fléchette, en alternance), avec mesure de la précision à l'impact

## Méthode
1. Labellisation des marqueurs sur Qualisys Track Manager, export en `.c3d`
2. Traitement sous Python : interpolation des données manquantes, filtrage Savitzky-Golay
3. Calcul de l'angle du coude par deux méthodes :
   - une méthode directe (angle entre deux vecteurs) ;
   - des repères locaux selon les recommandations ISB (séquence de Cardan, 3 degrés de liberté)
4. Détection automatique du lâcher à partir de l'ouverture des doigts (pouce-index)
5. Indicateurs : temps de lancer, vitesses du coude et du poignet, déplacement du coude, de l'épaule et de la hanche, angle tronc-bras, précision

## Principaux résultats
- Le geste est **très reproductible**, quelle que soit la fléchette : temps de lancer d'environ 0,13 s, pic de vitesse du coude d'environ 900 °/s, vitesse du poignet d'environ 3,2 m/s.
- On observe une **légère compensation de la hanche** avec la fléchette premier prix (environ 22 mm contre 12 mm au lâcher).
- La précision est **un peu meilleure** avec la fléchette de compétition (5,8 ± 4,3 cm contre 6,9 ± 3,0 cm du centre).
- Avec seulement 5 essais par condition, ces résultats sont des **tendances** et non des preuves statistiques.

## Outils
Qualisys Track Manager · Python (NumPy, SciPy, Matplotlib) · Jupyter Notebook

## Équipe
Timothée Jamin, Clément Caradec, Noé Gabillaud, Wedrik-Odal Caux
Encadrement : Florian Mateos (M2S)
