###################################################
 Génération de la description URDF du système 5 barres
###################################################

Nous allons utiliser le modèle 3D au format step conçu et réalisé par M. Olivier PICCIN pour générer la description URDF du système 5 barres.

.. figure:: resources/img/pantograph_step_model.png
   :align: center

Il s'agit d'un assemblage comportant 5 pièces principales :

  #. BATI_ASM: le bâti de la strucuture du système 5 barres avec les 2 moteurs pas à pas. Dans l'URDF nous allons le nommer ``base``.
  #. LINK1_ASM: le bras gauche du système 5 barres. Dans l'URDF nous allons le nommer ``link1``.
  #. LINK2_ASM: l'avant bras gauche du système 5 barres. Dans l'URDF nous allons le nommer ``link2``.
  #. LINK3_ASM: l'avant bras droit du système 5 barres. Dans l'URDF nous allons le nommer ``link3``.
  #. LINK4_ASM: le bras droit du système 5 barres. Dans l'URDF nous allons le nommer ``link4``.

:download:`maquette-5-barres_asm.stp <resources/cad/maquette-5-barres_asm.stp>`

Du point de vue URDF, nous aurons aussi besoin de définir l'outil de travail: le crayon et donc de le référencer par rapport à son support qui se trouve être sur l'avant bras gauche du pentographe (``link2``).

Dans un fichier URDF, les modèles 3D sont utilisés à partir de fichiers collada (extension .dae).
Il va donc falloir convertir notre modèle 3D au format step en un ensemble de 5 modèles 3D au format collada.

==================================
Extraction des modèles 3D en step
==================================

Pour extraire les modèles 3D au format step, vous pouvez utiliser le logiciel freecad.
   
   #. :download:`base.stp <resources/cad/base.stp>`
   #. :download:`link1.stp <resources/cad/link1.stp>`
   #. :download:`link2.stp <resources/cad/link2.stp>`
   #. :download:`link3.stp <resources/cad/link3.stp>`
   #. :download:`link4.stp <resources/cad/link4.stp>`

.. _five_bars_stoppers:

Les butées du bâti
==================

.. index::
   5 barres; butées
   5 barres; bâti

Le bâti comporte deux **butées** : deux petits plots de 4 × 35 × 4 mm qui limitent
mécaniquement la course des deux bras et les empêchent de se replier l'un sur l'autre.

Elles ont été **sorties du modèle du bâti** et sont maintenant fournies comme deux pièces
distinctes. Il y a donc deux versions du bâti, et il faut choisir en connaissance de cause :

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Fichier
     - Contenu
   * - :download:`base.stp <resources/cad/base.stp>`
     - le bâti **sans** les butées — c'est la version de référence
   * - :download:`base_with_stoppers.stp <resources/cad/base_with_stoppers.stp>`
     - l'ancienne version, bâti **et** butées d'un seul tenant
   * - :download:`stopper_01.stp <resources/cad/stopper_01.stp>` |br|
       :download:`stopper_02.stp <resources/cad/stopper_02.stp>`
     - les deux butées, séparément

Les butées sont aussi disponibles directement en maillage, pour ceux qui veulent les
manipuler sans repasser par un modeleur :
:download:`stopper_01.stl <resources/cad/stopper_01.stl>` et
:download:`stopper_02.stl <resources/cad/stopper_02.stl>`,
ainsi que le bâti sans butées :download:`base.stl <resources/cad/base.stl>`.

.. note::

   Séparer les butées du bâti rend le modèle plus souple : on peut les déplacer pour changer
   le débattement autorisé, les supprimer pour étudier le mécanisme sans limite, ou les
   déclarer comme géométries de **collision** afin que le simulateur fasse respecter les
   butées au lieu de se contenter des bornes ``q1 ∈ [30°, 170°]`` et ``q4 ∈ [10°, 150°]``
   déclarées dans ``config/geometry.yaml``.

.. warning::

   **Ces butées ne font pour l'instant partie ni de l'URDF ni du modèle MuJoCo du projet
   ROS 2.** Les fichiers sont fournis pour pouvoir expérimenter, mais le modèle simulé
   utilise toujours le bâti sans butées et des bornes articulaires purement numériques.
   Leur intégration reste à faire.

   Attention aussi : ces maillages sortent du modeleur **en millimètres et dans le repère de
   l'assemblage CAO**. Avant de les utiliser dans un URDF ou un MJCF, il faut les ramener en
   **mètres** et dans le **repère du corps** porteur, comme le fait
   ``five_bars_description/tools/convert_cad.py`` pour les cinq pièces principales.

=====================================
Conversion des modèles 3D en collada
=====================================

Pour convertir les modèles 3D en collada (dae), vous pouvez utiliser le logiciel freecad.
   
   #. :download:`base.dae <resources/cad/base.dae>`
   #. :download:`link1.dae <resources/cad/link1.dae>`
   #. :download:`link2.dae <resources/cad/link2.dae>`
   #. :download:`link3.dae <resources/cad/link3.dae>`
   #. :download:`link4.dae <resources/cad/link4.dae>`

=========================
Création du fichier URDF
=========================

Dans le package ``five_bars_description``, la description cinématique et visuelle du robot est définie au format Xacro dans :

.. code-block:: text

   mujoco/five_bars_ws/src/five_bars_description/urdf/five_bars.urdf.xacro

Contrairement à l'approche classique utilisant des fichiers Collada (``.dae``), ce modèle charge directement les **maillages STL binaires** générés par ``tools/convert_cad.py`` (exprimés en **mètres** et recalés dans le repère local de chaque corps) via des balises ``<mesh>`` :

.. code-block:: xml

   <mesh filename="package://five_bars_description/meshes/${name}.stl"/>

Les paramètres géométriques (entraxe ``l0``, longueurs des bras ``l1`` à ``l4``, décalage du stylo) ainsi que les bornes articulaires sont centralisés dans ``config/geometry.yaml`` et chargés dynamiquement par Xacro.

Structure arborescente et boucle fermée
======================================

Le format URDF ne permet de décrire qu'une **arborescence cinématique** (chaque lien ne possède qu'un seul parent). La boucle mécanique fermée du pantographe au niveau du pivot distal **A3** est donc volontairement ouverte dans l'URDF :

* **Branche gauche (verte)** : ``base`` :math:`\rightarrow` ``joint_q1`` (actif, pivot A1) :math:`\rightarrow` ``link1`` :math:`\rightarrow` ``joint_A2`` (passif, pivot A2) :math:`\rightarrow` ``link2``, qui porte l'effecteur fixe ``pen_tip`` (cylindre rouge) et le repère témoin ``A3_link2``.
* **Branche droite (bleue)** : ``base`` :math:`\rightarrow` ``joint_q4`` (actif, pivot A5) :math:`\rightarrow` ``link4`` :math:`\rightarrow` ``joint_A4`` (passif, pivot A4) :math:`\rightarrow` ``link3``, qui porte le repère témoin ``A3_link3``.

Pour refermer la chaîne lors de la visualisation dans RViz, le nœud ``five_bars_mujoco/state_updater`` calcule en temps réel les angles des articulations passives (``joint_A2`` et ``joint_A4``) à partir des positions motrices ``q1`` et ``q4`` de sorte que les deux repères ``A3_link2`` et ``A3_link3`` restent confondus.

Le fichier ``urdf/five_bars.ros2_control.xacro`` complète l'URDF lorsque l'argument ``ros2_control:=true`` est actif, en déclarant les interfaces de commande et d'état des deux actionneurs ``joint_q1`` et ``joint_q4``.

=========================================
Vérification des maillages (check_meshes)
=========================================

Avant d'utiliser les fichiers ``.stl`` dans RViz ou dans le simulateur MuJoCo, le script ``tools/check_meshes.py`` vérifie quatre critères sur chaque pièce :

1. **FORMAT** : fichier STL binaire valide dont la taille correspond exactement à l'en-tête.
2. **FACES** : nombre de triangles inférieur ou égal à 200 000 (limite du décodeur STL de MuJoCo).
3. **UNITÉS** : dimensions cohérentes en **mètres** (et non en millimètres).
4. **REPÈRE** : boîte englobante alignée à moins de 5 mm près sur le repère local attendu du corps.

Exécution depuis ``mujoco/five_bars_ws/src/five_bars_description`` :

.. code-block:: bash

   python3 tools/check_meshes.py

Sortie obtenue sur les sept maillages du dépôt :

.. code-block:: text

   [ ok ] base.stl
           95706 faces, 4.79 Mo
           boîte (m) min=[-0.1200, -0.1000, -0.0110] max=[0.2800, 0.2400, 0.1210]
           REPERE : conforme (écart max 0.0 mm)
   [ ok ] link1.stl
           104748 faces, 5.24 Mo
           boîte (m) min=[-0.0110, -0.0150, 0.0490] max=[0.0950, 0.0150, 0.1129]
           REPERE : conforme (écart max 0.1 mm)
   [ ok ] link2.stl
           108136 faces, 5.41 Mo
           boîte (m) min=[-0.0150, -0.0150, 0.0770] max=[0.1720, 0.0320, 0.1081]
           REPERE : conforme (écart max 0.1 mm)
   [ ok ] link3.stl
           164782 faces, 8.24 Mo
           boîte (m) min=[-0.0150, -0.0150, 0.0568] max=[0.1620, 0.0150, 0.1129]
           REPERE : conforme (écart max 0.2 mm)
   [ ok ] link4.stl
           79750 faces, 3.99 Mo
           boîte (m) min=[-0.0110, -0.0150, 0.0490] max=[0.0940, 0.0150, 0.1081]
           REPERE : conforme (écart max 0.1 mm)
   [ ok ] stopper_01.stl
           298 faces, 0.01 Mo
           boîte (m) min=[0.1810, -0.0020, 0.0480] max=[0.1850, 0.0020, 0.0830]
           REPERE : conforme (écart max 0.0 mm)
   [ ok ] stopper_02.stl
           298 faces, 0.01 Mo
           boîte (m) min=[0.1135, 0.0370, 0.0480] max=[0.1175, 0.0410, 0.0830]
           REPERE : conforme (écart max 0.5 mm)

==============================
Visualisation dans RViz
==============================

Lancement complet avec le simulateur et l'IHM curseurs
=====================================================

Dans un environnement ROS 2 disposant de MuJoCo (par exemple le conteneur Docker du projet), la commande suivante lance simultanément le simulateur ``sim_node``, l'IHM curseurs ``slider_gui``, le résolveur de boucle fermée ``state_updater``, ``robot_state_publisher`` et **RViz** préconfiguré avec ``five_bars_bringup/rviz/five_bars.rviz`` :

.. code-block:: bash

   ros2 launch five_bars_bringup sim_gui.launch.py rviz:=true

Test autonome de l'URDF sans simulateur physique
================================================

Il est également possible de générer le fichier URDF à partir du Xacro et de l'inspecter isolément dans RViz avec ``joint_state_publisher_gui`` :

.. code-block:: bash

   xacro src/five_bars_description/urdf/five_bars.urdf.xacro ros2_control:=false > /tmp/five_bars.urdf
   ros2 run robot_state_publisher robot_state_publisher /tmp/five_bars.urdf &
   ros2 run joint_state_publisher_gui joint_state_publisher_gui &
   ros2 run rviz2 rviz2 -d src/five_bars_bringup/rviz/five_bars.rviz

Lorsque toutes les articulations sont à zéro, les deux chaînes cinématiques apparaissent parallèles (arbre URDF ouvert). En ajustant les quatre curseurs (``joint_q1``, ``joint_A2``, ``joint_q4``, ``joint_A4``) ou via ``state_updater``, les deux branches se rejoignent au niveau du support du crayon (``pen_tip``) et les repères ``A3_link2`` et ``A3_link3`` coïncident :

.. figure:: resources/img/urdf_rviz_closed_chain.png
   :align: center
   :width: 90%

   Visualisation du modèle URDF du système 5 barres dans RViz avec fermeture de la chaîne cinématique en A3.
