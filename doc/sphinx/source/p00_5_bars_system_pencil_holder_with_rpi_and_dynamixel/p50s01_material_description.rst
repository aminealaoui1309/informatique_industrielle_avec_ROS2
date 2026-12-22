###########################################################
Description du matériel de la plateforme système 5 barres
###########################################################

.. index:: matériel, Raspberry Pi 5, Dynamixel AX-12A, U2D2, U2D2 Power Hub

Cette page décrit le matériel électronique du robot : ce qui calcule, ce qui fait bouger les bras, et comment tout est relié et alimenté.
La structure mécanique (barres, longueurs, débattements) est décrite dans la page :doc:`p50s02_mechanical_description`.

.. figure:: resources/img/real_system_photo.png
   :align: center
   :width: 70%

   Le système 5 barres réel, avec les deux servomoteurs AX-12A en bas.

*************************************
Vue d'ensemble
*************************************

Le robot est piloté par une Raspberry Pi 5 sous Ubuntu et ROS 2.
Elle envoie les consignes d'angle aux deux servomoteurs Dynamixel AX-12A par un convertisseur USB, le U2D2.
Les moteurs ont leur propre alimentation, séparée de celle de la Raspberry Pi.

Le trajet d'une consigne est le suivant :

#. ROS 2 calcule sur la Raspberry Pi les angles à atteindre (modèle inverse) à partir de la position voulue du stylo ;
#. ces angles sont envoyés par USB au U2D2, qui les convertit en trames Dynamixel sur le bus TTL ;
#. chaque AX-12A reçoit la trame, et s'il est concerné (c'est son identifiant) il s'asservit sur la position demandée.

.. code-block:: text

   Raspberry Pi 5 --USB--> U2D2 --TTL--> AX-12A (A1) --TTL--> AX-12A (A5)
                             |
                      U2D2 Power Hub <-- alimentation externe 12 V

.. list-table::
   :header-rows: 1
   :widths: 25 35 40

   * - Élément
     - Rôle
     - Liaison
   * - Raspberry Pi 5
     - calcule les trajectoires et le modèle inverse, fait tourner ROS 2
     - USB vers le U2D2
   * - U2D2
     - convertit l'USB en bus Dynamixel TTL
     - câble 3 broches vers les moteurs
   * - U2D2 Power Hub
     - apporte la puissance aux moteurs sur le bus
     - alimentation externe 12 V
   * - 2 × Dynamixel AX-12A
     - entraînent les bras en ``A1`` et ``A5``
     - chaînés sur le même bus
   * - Support stylo
     - tient le stylo à l'extrémité du mécanisme (effecteur)
     - vis de pression, sans moteur ni capteur

.. TODO (à confirmer sur le robot) : relever l'alimentation réelle des moteurs (tension et courant indiqués sur le bloc d'alimentation, ou tension lue avec Dynamixel Wizard) et corriger le tableau et le schéma si besoin.

*************************************
Raspberry Pi 5
*************************************

La Raspberry Pi 5 est l'ordinateur embarqué du robot.
Elle fait tourner Ubuntu 24.04 et ROS 2 Jazzy, comme le conteneur Docker utilisé en simulation.

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Caractéristique
     - Valeur
   * - Processeur
     - Broadcom BCM2712, 4 cœurs Arm Cortex-A76 à 2,4 GHz
   * - Mémoire
     - LPDDR4X, de 1 à 16 Go selon le modèle
   * - USB
     - 2 ports USB 3.0 et 2 ports USB 2.0
   * - Réseau
     - Ethernet Gigabit, Wi-Fi 802.11ac, Bluetooth 5.0
   * - Alimentation
     - 5 V / 5 A par USB-C
   * - Entrées/sorties
     - connecteur GPIO 40 broches

L'alimentation officielle de 27 W est recommandée : avec un chargeur de téléphone classique, la carte peut manquer de courant et limiter ses ports USB.
C'est important ici, car le U2D2 est relié à l'un de ces ports.

Documentation : `page produit Raspberry Pi 5 <https://www.raspberrypi.com/products/raspberry-pi-5/>`_ et `fiche technique (product brief) <https://datasheets.raspberrypi.com/rpi5/raspberry-pi-5-product-brief.pdf>`_.

.. TODO (à confirmer sur le robot) : modèle exact de la Raspberry Pi (quantité de mémoire), alimentation utilisée, et versions réelles d'Ubuntu et de ROS 2 installées.

*************************************
Servomoteurs Dynamixel AX-12A
*************************************

Les deux bras sont entraînés par des servomoteurs Dynamixel AX-12A de ROBOTIS.
Un AX-12A regroupe dans un même boîtier un moteur, un réducteur, un capteur de position et une électronique d'asservissement.
On lui envoie une position à atteindre, et il s'asservit tout seul dessus.

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Caractéristique
     - Valeur
   * - Tension d'alimentation
     - 9 à 12 V (11,1 V recommandés)
   * - Couple de blocage
     - 1,5 N·m (à 12 V, 1,5 A)
   * - Vitesse à vide
     - 59 tr/min à 12 V, soit environ 6,2 rad/s
   * - Réducteur
     - 254 : 1
   * - Plage de position
     - 0 à 300°, codée de 0 à 1023
   * - Résolution
     - 0,29°
   * - Communication
     - bus TTL half-duplex, protocole Dynamixel 1.0
   * - Débit
     - de 7 843 bit/s à 1 Mbit/s (1 Mbit/s par défaut)
   * - Identifiant
     - de 0 à 253 (1 par défaut)
   * - Masse
     - 54,6 g

Documentation : `e-Manual AX-12A <https://emanual.robotis.com/docs/en/dxl/ax/ax-12a/>`_ et `protocole Dynamixel 1.0 <https://emanual.robotis.com/docs/en/dxl/protocol1/>`_.

Ce que ça implique pour le projet
=================================

- **Résolution** : avec le modèle direct, un pas de 0,29° sur un moteur déplace le stylo de 0,2 à 0,4 mm selon la position des bras. C'est suffisant pour dessiner.
- **Plage** : le moteur couvre 300°, mais les bras ne peuvent pas tout parcourir. Les débattements utiles (``q1`` entre 30° et 170°, ``q4`` entre 10° et 150°) sont donnés dans la page :doc:`p50s02_mechanical_description`.
- **Vitesse** : la simulation limite la vitesse des servos à 6,2 rad/s, la vitesse à vide de l'AX-12A.
- **Identifiants** : les deux moteurs sont sur le même bus, ils doivent donc avoir des identifiants différents. Sortis d'usine, ils ont tous l'identifiant 1. Pour les modifier, on branche les moteurs un par un, sinon les deux répondent à la même requête.

.. TODO (à confirmer sur le robot) : relever les identifiants et le débit configurés sur les deux moteurs (avec Dynamixel Wizard par exemple) et les ajouter ici. Vérifier aussi l'ordre de grandeur de 0,2 à 0,4 mm avec les longueurs de barres de la page mécanique.

*************************************
Effecteur : le support stylo
*************************************

L'extrémité du mécanisme porte un support stylo : une pièce simple qui maintient le stylo grâce à une vis de pression.
On serre la vis pour bloquer le stylo, et on la desserre pour le retirer ou le repositionner.

Ce support est entièrement passif : il n'a ni moteur ni capteur.
Les deux servomoteurs AX-12A sont donc les seuls éléments actionnés du robot, et le robot ne peut pas lever ou abaisser lui-même le stylo.

*************************************
Liaison et alimentation des moteurs
*************************************

Le U2D2
=======

Le U2D2 est un petit convertisseur USB de ROBOTIS.
Branché en USB sur la Raspberry Pi, il apparaît sous Linux comme un port série (en général ``/dev/ttyUSB0``).
Côté moteurs, il sort un bus TTL à 3 broches (masse, alimentation, données), celui des AX-12A.

Le U2D2 **n'alimente pas** les moteurs : il ne fait passer que les données.

Documentation : `e-Manual U2D2 <https://emanual.robotis.com/docs/en/parts/interface/u2d2/>`_.

Le U2D2 Power Hub
=================

La carte U2D2 Power Hub se branche sur le U2D2 et injecte la puissance sur le bus.
Elle accepte de 3,5 à 24 V et jusqu'à 10 A, par une prise jack, un connecteur Molex ou un bornier à vis (une seule entrée à la fois).
Pour les AX-12A, on l'alimente en 12 V au plus.

Documentation : `e-Manual U2D2 Power Hub <https://emanual.robotis.com/docs/en/parts/interface/u2d2_power_hub/>`_.

Câblage
=======

Les deux moteurs sont **chaînés** : chaque AX-12A a deux connecteurs TTL, on relie le U2D2 au premier moteur, puis le premier au second.
Ils reçoivent tous les deux les mêmes trames, et chacun ne répond qu'à son identifiant.

.. note::

   La Raspberry Pi (5 V par USB-C) et les moteurs (12 V par le Power Hub) ont deux alimentations séparées.
   Il ne faut jamais alimenter les moteurs depuis la Raspberry Pi : les pics de courant des servos la feraient redémarrer.

.. TODO (à faire) : ajouter une photo de l'électronique (Raspberry Pi, U2D2, câblage), avec une légende qui nomme chaque élément.

*************************************
Équivalent en simulation
*************************************

En simulation, les moteurs sont remplacés par le simulateur MuJoCo.
Le lien avec ROS 2 est assuré par le plugin ``five_bars_hardware::MujocoTopicSystem``, une interface matérielle ``ros2_control`` qui joue le rôle des servomoteurs.

Ce plugin expose :

- **deux joints actionnés**, ``q1`` et ``q4`` : il refuse de s'initialiser avec un autre nombre de joints ;
- **une seule interface de commande** par joint : la position ;
- **des interfaces d'état** : la position est obligatoire, la vitesse et l'effort sont facultatifs.

Il ne pilote aucun moteur : il échange des messages ROS 2 avec le simulateur.
Il publie les positions demandées sur un topic de commande et lit les positions mesurées sur un topic d'état.
Quelques comportements utiles à connaître :

- aucune commande n'est envoyée tant qu'un contrôleur n'a pas écrit de consigne : à l'activation, le simulateur garde sa position courante ;
- par défaut, la commande n'est republiée que si elle change (paramètre ``publish_only_on_change``) ;
- si aucun état n'arrive au bout de 10 s (paramètre ``state_timeout``), le plugin affiche un avertissement qui demande si le nœud ``five_bars_mujoco/sim_node`` est lancé.

D'après le README du workspace ``five_bars_ws``, pour passer de la simulation au robot il suffit de remplacer la balise ``<hardware>`` de l'URDF par un pilote Dynamixel.
La section suivante décrit la mise en œuvre sur la maquette.

*************************************
Mise en œuvre sur la maquette
*************************************

L'équipe a fait fonctionner la maquette : le robot a tracé un cercle avec le stylo.

.. TODO (à compléter avec les coéquipiers) : pilotage utilisé (Raspberry Pi ou PC), pilote Dynamixel, port série, identifiants et débit des moteurs, tension d'alimentation ; commande de lancement ; paramètres du cercle (centre, rayon, durée) ; photo ou vidéo du tracé à ajouter dans ``resources/img`` ; limites ou problèmes rencontrés. ; commande de lancement ; paramètres du cercle (centre, rayon, durée) ; photo ou vidéo du tracé à ajouter dans ``resources/img`` ; limites ou problèmes rencontrés.
