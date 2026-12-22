############################################################
Chaîne ``ros2_control`` en simulation (MuJoCo)
############################################################

Cette page documente l'architecture de commande ``ros2_control`` mise en place
dans l'espace de travail ``five_bars_ws`` et lancée par
``five_bars_bringup/launch/ros2_control_sim.launch.py``. Elle constitue la base
commune entre la simulation MuJoCo et le pilotage du robot réel (voir
:doc:`p50s01_material_description`).

====================================
Vue d'ensemble de l'architecture
====================================

Le système sépare strictement la logique de commande ROS 2 (``controller_manager``)
du moteur physique MuJoCo (``sim_node``). L'interface matérielle
``five_bars_hardware/MujocoTopicSystem`` joue le rôle de passerelle entre les
interfaces mémoire de ``ros2_control`` et les topics ROS 2 du simulateur :

.. graphviz::
   :caption: Flux des consignes et des états dans la chaîne ``ros2_control``
   :align: center

   digraph ros2_control_chain {
       rankdir=TB;
       node [shape=box, style="rounded,filled", fontname="Helvetica", fontsize=10];
       edge [fontname="Helvetica", fontsize=9];

       user [label="Utilisateur / Nœud de trajectoire", fillcolor="#e8f4f8"];
       fpc [label="forward_position_controller\n(100 Hz)", fillcolor="#d4edda"];
       hw_w [label="MujocoTopicSystem::write()", fillcolor="#fff3cd"];
       sim [label="sim_node (MuJoCo)", fillcolor="#f8d7da"];
       gui [label="slider_gui\n(gui:=true)", fillcolor="#e2e3e5", style="rounded,dashed,filled"];
       hw_r [label="MujocoTopicSystem::read()", fillcolor="#fff3cd"];
       jsb [label="joint_state_broadcaster\n(use_local_topics: true)", fillcolor="#d4edda"];
       upd [label="state_updater\n(cinématique fermée)", fillcolor="#cce5ff"];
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

.. note::

   Seuls les deux pivots motorisés (**A1** pour ``joint_q1`` et **A5** pour
   ``joint_q4``) sont gérés par ``ros2_control``. Les pivots passifs (**A2** et
   **A4**) ne sont ni commandés ni mesurés directement ; leurs angles sont
   recalculés par le nœud ``state_updater`` afin de publier un état complet sur
   ``/joint_states`` pour ``robot_state_publisher``.

====================================
Interface matérielle (URDF / Xacro)
====================================

La description ``ros2_control`` est définie dans
``five_bars_description/urdf/five_bars.ros2_control.xacro`` et incluse
conditionnellement dans ``five_bars.urdf.xacro`` via l'argument
``ros2_control:=true`` :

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
   :widths: 18 28 34 20

   * - Liaison
     - Interface de commande
     - Interfaces d'état
     - Bornes
   * - ``joint_q1``
     - ``position``
     - ``position``, ``velocity``, ``effort``
     - ``[q1_min, q1_max]``
   * - ``joint_q4``
     - ``position``
     - ``position``, ``velocity``, ``effort``
     - ``[q4_min, q4_max]``

====================================
Contrôleurs configurés
====================================

Le fichier ``five_bars_bringup/config/controllers.yaml`` configure le
``controller_manager`` à une fréquence de **100 Hz** ainsi que trois
contrôleurs :

1. **``joint_state_broadcaster``** (``joint_state_broadcaster/JointStateBroadcaster``) — *actif au démarrage* :
   lit les interfaces d'état ``position``, ``velocity`` et ``effort`` de
   ``joint_q1`` et ``joint_q4``. L'option ``use_local_topics: true`` redirige sa
   publication vers ``/joint_state_broadcaster/joint_states`` plutôt que
   ``/joint_states``, évitant tout conflit avec le nœud ``state_updater``.

2. **``forward_position_controller``** (``forward_command_controller/ForwardCommandController``) — *actif au démarrage* :
   transmet directement les consignes de position reçues sur son topic d'entrée
   vers les interfaces de commande ``position`` de ``[joint_q1, joint_q4]``.

3. **``joint_trajectory_controller``** (``joint_trajectory_controller/JointTrajectoryController``) — *chargé inactif au démarrage* :
   spawner lancé avec l'option ``--inactive``. Il est prévu pour le suivi de
   trajectoires temporelles (tracé de figures) avec ``allow_partial_joints_goal: false``,
   ``stopped_velocity_tolerance: 0.05`` rad/s et ``goal_time: 0.5`` s. Il s'active
   en remplacement de ``forward_position_controller`` via un basculement de
   contrôleurs.

====================================
Topics et format des consignes
====================================

.. list-table:: Principaux topics de la chaîne
   :header-rows: 1
   :widths: 36 30 34

   * - Topic
     - Type de message
     - Rôle et contenu
   * - ``/forward_position_controller/commands``
     - ``std_msgs/msg/Float64MultiArray``
     - Consignes articulaires ``data: [q1, q4]`` en **radians**.
   * - ``/joint_state_broadcaster/joint_states``
     - ``sensor_msgs/msg/JointState``
     - État brut des 2 pivots motorisés (``joint_q1``, ``joint_q4``).
   * - ``/joint_states``
     - ``sensor_msgs/msg/JointState``
     - État complet des 4 liaisons publié par ``state_updater`` pour TF et RViz.

====================================
Lancement et tests en simulation
====================================

.. tabs::

   .. tab:: Lancement standard

      Démarre le simulateur MuJoCo, ``robot_state_publisher``, le
      ``controller_manager`` et ``state_updater`` :

      .. code-block:: bash

         ros2 launch five_bars_bringup ros2_control_sim.launch.py

   .. tab:: Avec curseurs (GUI)

      Ouvre en parallèle la fenêtre de commande manuelle ``slider_gui`` :

      .. code-block:: bash

         ros2 launch five_bars_bringup ros2_control_sim.launch.py gui:=true

   .. tab:: Avec RViz

      Lance RViz avec la configuration ``five_bars.rviz`` pour visualiser la
      chaîne cinématique complète :

      .. code-block:: bash

         ros2 launch five_bars_bringup ros2_control_sim.launch.py rviz:=true

Vérifier l'état des contrôleurs et envoyer une consigne de test (en radians) :

.. code-block:: bash

   # Vérifier les contrôleurs chargés et leur état (active / inactive)
   ros2 control list_controllers

   # Vérifier les interfaces matérielles réclamées
   ros2 control list_hardware_interfaces

   # Envoyer une consigne ponctuelle [q1, q4] en radians
   ros2 topic pub --once /forward_position_controller/commands \
     std_msgs/msg/Float64MultiArray "{data: [2.2, 1.0]}"

====================================
Transition vers le robot réel
====================================

L'architecture des contrôleurs (``controllers.yaml``), les noms des joints
(``joint_q1``, ``joint_q4``) et les topics de commande restent inchangés lors du
passage sur la maquette physique. Seule la couche matérielle est modifiée :

* **Ce qui change** : dans la balise ``<hardware>`` du fichier URDF/Xacro, le
  plugin de simulation ``five_bars_hardware/MujocoTopicSystem`` est remplacé par
  le pilote matériel Dynamixel communicant avec les servomoteurs AX-12A via
  l'interface USB U2D2 (voir :doc:`p50s01_material_description`).
* **Ce qui reste identique** : ``controller_manager``, ``joint_state_broadcaster``,
  ``forward_position_controller``, ``joint_trajectory_controller``, ainsi que
  ``state_updater`` et ``robot_state_publisher`` pour la reconstruction cinématique
  et la visualisation RViz.
