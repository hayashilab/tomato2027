# tomato2027
Tomato Harvesting Robot — Hayashi Lab (TomatoCon 2026)
Software for the Hayashi Lab tomato harvesting robot, developed for the 13th Tomato Robot Competition (TomatoCon 2026) organized by Kyushu Institute of Technology. The robot harvests ripe tomatoes without pulling them off the plant: a new gripper holds the fruit and cuts the peduncle by rotating the hand.

日本語版 README はこちら

The 2025 system is archived at hayashilab/tomato2025.

Highlights
New gripper — three fingers opened and closed by a single motor; a blade on the side cuts the peduncle when the arm rotates the hand.
Two-stage detection — YOLO26m classifies fruit ripeness (3 classes, mAP50 0.813), then a second model finds the peduncle. Peduncle labels were generated automatically with Qwen3-VL. About 54 FPS.
Two cameras — Azure Kinect for the wide view, RealSense on the hand for close-range correction.
Simulation — xArm7 in Gazebo Harmonic + MoveIt 2 (ROS 2 Humble), in progress.
Hardware
Component	Hardware
Mobile base	AgileX BUNKER
Arm	UFACTORY xArm7
Far camera	Microsoft Azure Kinect
Hand camera	Intel RealSense D435i
Gripper	Custom 3-finger gripper with side blade
Harvesting flow
Stop in front of a plant.
Choose a target, starting from the outer and lower fruit.
Correct the target position with the hand camera.
Grasp the fruit.
Rotate the hand to cut the peduncle.
Place the fruit in the storage box.
Repository layout
The repository will hold both the real-robot code and the simulation. Code is added through pull requests as it becomes ready.

tomato2027/
├── robot/       # Real-robot code: detection, arm control, gripper (coming soon)
├── sim_ws/      # Gazebo simulation (coming soon)
├── scripts/     # Setup scripts
└── docs/        # Setup notes and images
Simulation quick start
Available once the simulation code is merged.

Requires Ubuntu 22.04, ROS 2 Humble (ros-humble-desktop) and MoveIt (ros-humble-moveit).

git clone https://github.com/hayashilab/tomato2027.git
cd tomato2027
bash scripts/setup_humble_harmonic.sh   # installs Gazebo Harmonic, fetches deps, builds

source sim_ws/install/setup.bash
ros2 launch tomato_sim_bringup xarm7_gz_moveit.launch.py
See docs/setup.md for details.

Roadmap
xArm7 in Gazebo, controlled from MoveIt
New gripper in simulation (/gripper/open, /gripper/close)
Azure Kinect and RealSense with the same topic names as the real robot
Randomized tomato plants and rows
Peduncle cutting in simulation
Detection → grasp → cut → store, end to end
Real-robot code for the 2026 system
Publications
川畑, 林. . SAW2026 (Smart Agriculture Workshop), 2026.
License
To be decided.

Team
Hayashi Laboratory, Kyushu Institute of Technology

