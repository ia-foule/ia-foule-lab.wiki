
Plusieurs datasets de foule plus ou moins dense: 
GCC (2019) dataset synthétique 15,212 images annotées
UCF-QNRF (2018): Extrêmement dense (~1K personnes), 1535 images annotées.
ShanghaiTech A (2017): 2000 images avec 100 personnes en moyenne annotés
WorldExpo’10 (2015) : 3980 images, 50 personnes en moyenne. Pas disponible?
UCF CC 50 (2013): Extrêmement dense (~1K personnes), 50 images annotés.


Plusieurs complexité de modèle
CNN en régression qui renvoie un scalaire, le nombre de personne estimé
Segmentation avec bounding box
Tracking des individus dans une vidéo
obtention d’image de densité de nombre de personnes 

approche:
régression: image vs nombre d’individus 
détection bounding box par individu + comptage de bounding box
classification en:
low density
medium density
high density
Ensuite une méthode différente pour chaque approche 
Fusion de plusieurs approches (manuscrit thèse)

Modèles deep learning:
CSRNet (2016). Congested Scene Recognition Network
PCC Net (2019). Perspective Crowd Counting Network.
MCNN (2016). Multi-Column Convolutional Neural Network. Introduction de la carte de densité et le data set Shanghaitech.
SCAR (2019). Spatial-/Channel-wise Attention Regression Networks.
CANNet (2019)
FPN architecture (2019)
SASNET (2021) le meilleur mais manque le train
DM count (2020) (code avec processing/train/test/web app)
Mobile count  (2020) Rapide et précis. Code 


Références:
https://medium.com/@appstud/lab-appstud-comment-estimer-le-nombre-de-personnes-dans-une-foule-par-machine-learning-38b65bf75f1f

https://paperswithcode.com/task/crowd-counting

https://github.com/gjy3035/Awesome-Crowd-Counting

https://github.com/gjy3035/C-3-Framework

https://arxiv.org/pdf/2003.12783.pdf (Un bon survey)



