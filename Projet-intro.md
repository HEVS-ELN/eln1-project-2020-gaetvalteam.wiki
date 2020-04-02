###  1. Ecrivez une équation pour V2/V1 à partir du circuit de mesure
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetIntroP1.jpg)

###  2. Divisez cette expression dans une partie Amplitude et une partie Phase
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetIntroP2.jpg)

###  3. Ecrivez une expression pour Rpr qui utilise la phase de V2, l'amplitude de V2 et R1
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetIntroP3.jpg)

###  4. Ecrivez une expression pour Cpr qui utilise la phase de V2, la fréquence de V2, R1 et Rpr
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetIntroP4.jpg)

###  5. Plotez Rpr et Cpr en ronction de la fréquence avec MATLAB
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetIntroP5.PNG)

###  6. Quels sont les ajustements que vous devez faire à cause de Rscope et Cscope?
Rscope est beaucoup plus grande (environ 1MOhm) que Rpr et les 2 résistances mises en parrallèles sont équivalentes à la valeur de Rpr. Cscope est beaucoup plus petit (24pF) que Cpr qui est lui de l'ordre des nF.
Les valeurs de Cscope et Rscope sont négligeables par rapport à celle de Rpr et Cpr. 

###  7. Choisissez une fréquence de fonctionnement
Nous avons choisis 2 fréquences, une basse est une plus élevée, pour les simulations sur LTSpice. ces deux fréquences sont 1kHz et 10kHz.
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetIntroP7.PNG)

Après simulation sur LTSpice, la fréquence choisie entre ces 2 est celle de 1kHz.

###  8. Implémentez l'impédance de la sonde avec un R et un C dans LTSpice
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetIntroP8.jpg)

###  9. Choisissez une valeur de R1
Nous avons choisis une résistance de 10kOhm.

### 10. Simulez avec un signal carré
terre sèche, Rpr = 548200Ohm et Cpr = 0.106nF
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetintroP10B.PNG)

terre semi-mouillée, Rpr = 14680Ohm et Cpr = 8.852nF
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetintroP10C.PNG)

terre mouillée, Rpr = 1161Ohm et Cpr = 114nF
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetintroP10A.PNG)

### 11. Faites une demande de mesure et comparez les données mesurées avec celles simulées
--attente des mesures--

### 12.Exportez les données de LTSpice et importez les dans MATLAB 
--en cours de réalisation--
![](https://github.com/HEVS-ELN/eln1-project-2020-gaetvalteam/blob/master/MATLAB/ProjetIntroP12Temp.PNG)