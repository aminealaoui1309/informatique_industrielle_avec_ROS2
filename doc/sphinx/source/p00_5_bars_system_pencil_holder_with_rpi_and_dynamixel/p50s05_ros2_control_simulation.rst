############################################################
Chaîne ``ros2_control`` en simulation (MuJoCo)
############################################################
 
.. index:: ros2_control, forward_position_controller, joint_trajectory_controller, joint_state_broadcaster, MujocoTopicSystem, state_updater
 
Cette page documente l'architecture de commande ``ros2_control`` mise en place
dans l'espace de travail ``five_bars_ws`` et lancée par
``five_bars_bringup/launch/ros2_control_sim.launch.py``. Elle est conçue comme la
base commune entre la simulation MuJoCo et le pilotage du robot réel.
 
Les notations (``q1``, ``q4``, pivots ``A1`` à ``A5``) sont définies dans la page
:doc:`p50s02_mechanical_description`, le fichier xacro dans la page
:doc:`p50s03_urdf` et le matériel réel dans la page
:doc:`p50s01_material_description`.
 
====================================
Vue d'ensemble de l'architecture
====================================
 
Le système sépare la logique de commande ROS 2 (``controller_manager``, qui
exécute sa boucle à **100 Hz**) du moteur physique MuJoCo (``sim_node``).
L'interface matérielle ``five_bars_hardware/MujocoTopicSystem`` joue le rôle de
passerelle entre les interfaces de ``ros2_control`` et les topics ROS 2 du
simulateur :
 
.. graphviz::
   :caption: Flux des consignes et des états dans la chaîne ``ros2_control``
   :align: center
 
   digraph ros2_control_chain {
       rankdir=TB;
       node [shape=box, style="rounded,filled", fontname="Helvetica", fontsize=10];
       edge [fontname="Helvetica", fontsize=9];
 
       user [label="Utilisateur / Nœud de trajectoire", fillcolor="#e8f4f8"];
       fpc [label="forward_position_controller", fillcolor="#d4edda"];
       hw_w [label="MujocoTopicSystem::write()", fillcolor="#fff3cd"];
       sim [label="sim_node (MuJoCo)", fillcolor="#f8d7da"];
       gui [label="slider_gui\n(gui:=true)", fillcolor="#e2e3e5", style="rounded,dashed,filled"];
       hw_r [label="MujocoTopicSystem::read()", fillcolor="#fff3cd"];
       jsb [label="joint_state_broadcaster\n(use_local_topics: true)", fillcolor="#d4edda"];
       upd [label="state_updater\n(fermeture de chaîne en A3)", fillcolor="#cce5ff"];
       rsp [label="robot_state_publisher → /tf → RViz", fillcolor="#e8f4f8"];
 
       user -> fpc [label=" /forward_position_controller/commands\n [Float64MultiArray]"];
       fpc -> hw_w [label=" position (joint_q1, joint_q4)"];
       hw_w -> sim [label=" /five_bars/joint_commands\n [Float64MultiArray]"];
       gui -> sim [label=" /five_bars/joint_commands", style=dashed];
       sim -> hw_r [label=" /five_bars/sim/actuated_joint_states\n [JointState]"];
       hw_r -> jsb [label=" position, velocity, effort"];
       jsb -> upd [label=" /joint_state_broadcaster/joint_states\n (2 joints)"];
       upd -> rsp [label=" /joint_states (4 liaisons)"];
   }
 
Le nœud ``state_updater``
=========================
 
Seuls les deux pivots motorisés (**A1** pour ``joint_q1`` et **A5** pour
``joint_q4``) sont gérés par ``ros2_control`` et mesurés. Les pivots passifs
(**A2** et **A4**) ne le sont pas, alors que ``robot_state_publisher`` a besoin
de toutes les liaisons de l'URDF pour publier les repères TF (et donc afficher
``link2``, ``link3`` et le stylo dans RViz).
 
Le nœud ``state_updater`` complète donc l'état :
 
#. il reçoit ``q1`` et ``q4`` (``JointState``) sur son topic d'entrée, par défaut
   la sortie du ``joint_state_broadcaster`` ;
#. il impose ces deux angles dans sa propre instance du modèle MuJoCo et résout
   la fermeture de la chaîne en **A3** (méthode de Newton sur les angles
   passifs), en partant de la solution précédente pour rester sur la même
   branche d'assemblage ;
#. il calcule les vitesses des pivots passifs ;
#. il publie l'état complet sur ``/joint_states`` ainsi que la position du stylo.
 
Ses paramètres sont ``model_path``, ``input_topic``, ``output_topic`` et
``pen_topic``. D'après son en-tête, il fonctionne aussi bien avec la simulation
qu'avec le vrai robot.
 
====================================
Interface matérielle (URDF / Xacro)
====================================
 
La description ``ros2_control`` est définie dans
``five_bars_description/urdf/five_bars.ros2_control.xacro`` et incluse
conditionnellement dans ``five_bars.urdf.xacro`` via l'argument
``ros2_control`` (``true`` par défaut) :
 
* **Nom du système** : ``FiveBarsMujocoSystem`` (``type="system"``).
* **Plugin matériel** : ``five_bars_hardware/MujocoTopicSystem``.
* **Paramètres du plugin** :
 
  * ``command_topic`` : topic sur lequel ``write()`` publie le vecteur de
    consignes ``[q1, q4]`` vers ``sim_node``.
  * ``state_topic`` : topic ``sensor_msgs/msg/JointState`` écouté par ``read()``
    pour récupérer l'état renvoyé par MuJoCo.
  * ``state_timeout`` (``10.0`` s) : délai maximal d'attente du premier message
    d'état du simulateur lors de l'activation du matériel.
  * ``publish_only_on_change`` (``true``) : n'émet une nouvelle commande que si
    la consigne change, permettant la cohabitation avec l'interface à curseurs
    ``slider_gui`` sans écrasement permanent.
 
.. list-table:: Interfaces matérielles des deux axes actionnés
   :header-rows: 1
   :widths: 14 22 30 34
 
   * - Liaison
     - Interface de commande
     - Interfaces d'état
     - Bornes de la commande
   * - ``joint_q1`` (A1)
     - ``position``
     - ``position``, ``velocity``, ``effort``
     - 0,5236 à 2,9671 rad (30° à 170°)
   * - ``joint_q4`` (A5)
     - ``position``
     - ``position``, ``velocity``, ``effort``
     - 0,1745 à 2,6180 rad (10° à 150°)
 
Les bornes sont celles de la section ``limits`` du fichier ``geometry.yaml``
(angles absolus, en radians), pour des servomoteurs Dynamixel AX-12A.
 
====================================
Contrôleurs configurés
====================================
 
Le fichier ``five_bars_bringup/config/controllers.yaml`` configure le
``controller_manager`` (``update_rate`` de 100 Hz) ainsi que trois contrôleurs :
 
1. ``joint_state_broadcaster`` (``joint_state_broadcaster/JointStateBroadcaster``),
   *actif au démarrage* :
   lit les interfaces d'état ``position``, ``velocity`` et ``effort`` de
   ``joint_q1`` et ``joint_q4``. L'option ``use_local_topics: true`` redirige sa
   publication vers ``/joint_state_broadcaster/joint_states`` plutôt que
   ``/joint_states``, évitant tout conflit avec le nœud ``state_updater``.
 
2. ``forward_position_controller`` (``forward_command_controller/ForwardCommandController``),
   *actif au démarrage* :
   transmet directement les consignes de position reçues sur son topic d'entrée
   vers les interfaces de commande ``position`` de ``[joint_q1, joint_q4]``.
 
3. ``joint_trajectory_controller`` (``joint_trajectory_controller/JointTrajectoryController``),
   *chargé inactif au démarrage* :
   spawner lancé avec l'option ``--inactive``. Il est prévu pour le suivi de
   trajectoires temporelles (tracé de figures), avec
   ``allow_partial_joints_goal: false`` (une trajectoire doit viser les deux
   joints), ``stopped_velocity_tolerance: 0.05`` (rad/s) et ``goal_time: 0.5`` (s).
 
Les deux contrôleurs de commande réclament les mêmes interfaces de commande :
un seul peut être actif à la fois. Pour suivre des trajectoires, on active le
``joint_trajectory_controller`` à la place du ``forward_position_controller`` :
 
.. code-block:: bash
 
   ros2 control switch_controllers --deactivate forward_position_controller --activate joint_trajectory_controller
 
====================================
Topics et format des consignes
====================================
 
.. list-table:: Principaux topics de la chaîne
   :header-rows: 1
   :widths: 38 28 34
 
   * - Topic
     - Type de message
     - Rôle et contenu
   * - ``/forward_position_controller/commands``
     - ``std_msgs/msg/Float64MultiArray``
     - Consignes articulaires ``data: [q1, q4]`` en **radians**.
   * - ``/five_bars/joint_commands``
     - ``std_msgs/msg/Float64MultiArray``
     - Commande transmise par ``write()`` au simulateur (alimentée aussi par ``slider_gui``).
   * - ``/five_bars/sim/actuated_joint_states``
     - ``sensor_msgs/msg/JointState``
     - État des 2 pivots motorisés renvoyé par MuJoCo, lu par ``read()``.
   * - ``/joint_state_broadcaster/joint_states``
     - ``sensor_msgs/msg/JointState``
     - État brut des 2 pivots motorisés (``joint_q1``, ``joint_q4``).
   * - ``/joint_states``
     - ``sensor_msgs/msg/JointState``
     - État complet des 4 liaisons publié par ``state_updater`` pour TF et RViz.
 
====================================
Lancement et tests en simulation
====================================
 
La commande de lancement, à exécuter dans le conteneur Docker du workspace :
 
.. code-block:: bash
 
   ros2 launch five_bars_bringup ros2_control_sim.launch.py
 
Elle démarre le simulateur MuJoCo, ``robot_state_publisher``, le
``controller_manager`` avec ses contrôleurs, et ``state_updater``. La simulation
part de la configuration de référence (« home ») de ``geometry.yaml`` :
``q1`` = 90° et ``q4`` ≈ 65,9°.
 
Les arguments se combinent, par exemple ``gui:=true rviz:=true`` :
 
.. list-table:: Arguments du fichier de lancement
   :header-rows: 1
   :widths: 20 15 65
 
   * - Argument
     - Défaut
     - Effet
   * - ``use_viewer``
     - ``true``
     - ouvre le viewer 3D de MuJoCo (mettre ``false`` s'il ne s'affiche pas)
   * - ``gui``
     - ``false``
     - lance l'interface à curseurs ``slider_gui`` sur le topic de commande
   * - ``rviz``
     - ``false``
     - lance RViz avec la configuration ``five_bars.rviz``
 
Vérifier l'état des contrôleurs et envoyer une consigne de test (en radians) :
 
.. code-block:: bash
 
   # Vérifier les contrôleurs chargés et leur état (active / inactive)
   ros2 control list_controllers
 
   # Vérifier les interfaces matérielles réclamées
   ros2 control list_hardware_interfaces
 
   # Envoyer une consigne ponctuelle [q1, q4] en radians
   ros2 topic pub --once /forward_position_controller/commands \
     std_msgs/msg/Float64MultiArray "{data: [2.2, 1.0]}"
 
La consigne d'exemple correspond à ``q1`` ≈ 126° et ``q4`` ≈ 57°, dans les
débattements des deux moteurs. D'après le fichier de lancement,
``joint_state_broadcaster`` et ``forward_position_controller`` doivent
apparaître ``active``, et ``joint_trajectory_controller`` ``inactive``.
 
.. TODO (à compléter) : coller ici les vraies sorties de ``ros2 control list_controllers`` et ``list_hardware_interfaces`` après un lancement en simulation, et une capture de RViz après l'envoi d'une consigne.
 
====================================
Transition vers le robot réel
====================================
 
D'après le README du workspace, l'architecture des contrôleurs
(``controllers.yaml``), les noms des joints (``joint_q1``, ``joint_q4``) et les
topics de commande sont prévus pour rester identiques sur la maquette physique.
Seule la couche matérielle change :
 
* **Ce qui change** : dans la balise ``<hardware>`` du fichier URDF/Xacro, le
  plugin de simulation ``five_bars_hardware/MujocoTopicSystem`` est remplacé par
  un pilote Dynamixel communiquant avec les servomoteurs AX-12A via
  l'interface USB U2D2 (voir :doc:`p50s01_material_description`).
* **Ce qui est prévu identique** : ``controller_manager``,
  ``joint_state_broadcaster``, ``forward_position_controller``,
  ``joint_trajectory_controller``, ainsi que ``state_updater`` et
  ``robot_state_publisher`` pour la reconstruction cinématique et la
  visualisation RViz.
* **Ce qui disparaît** : ``sim_node`` et l'interface à curseurs, remplacés par
  les servomoteurs.
 
.. TODO (à compléter avec les coéquipiers) : indiquer le pilote Dynamixel réellement utilisé sur la maquette et ses paramètres une fois le passage au réel fait.
 