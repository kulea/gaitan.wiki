*Le répertoire src contient toutes les sources
*Le répertoire include/libgaitan contient tous les headers
*Tous les binaires destinés à l'applicatif se trouvent dans le répertoire test/Application


#ACQUISITION DES DONEES
1. Créer un répertoire de stockage des données : ~/Documents/data/kinect/essai1
2. Brancher la kinect et les encoder sur les ports usb du pc
3. Acquisition 
   1.Dans un terminal lancer l'acquisition kinect ./bin/kinectAcquire ~/Documents/data/kinect/essai1/ 
   2.Dans un autre terminal lancer l'aquisition encoder simultanément à celle de la kinect ./bin/encoderAcquire ~/Documents/data/encoder/essai1/

#TRAITEMENT DES DONNEES

1.Initialiser la conf iguration des vues kinect pour détecter le déambulateur sur les premieres images sans les pieds ./bin/kinectInitConfig ~/Documents/data/kinect/essai1/ (si tout se passe bien, on doit voir deux boites autour des roues et le sol en rouge

2. Visualisation des données
   1. voir tous les points acquis entre les images 40 et 200: ./bin/kinectVisualizePointCloud ~/Documents/data/kinect/essai1/ 40 200 
   2. voir la segmentation des pieds pour les images 40 à 200 ./bin/kinectVisualizeFeet ~/Documents/data/kinect/essai1/ 40 200
   3. voir les boites englobantes pour les images 40 à 200  ./bin/kinectVisualizeBoxes ~/Documents/data/kinect/essai1/ 40 200
