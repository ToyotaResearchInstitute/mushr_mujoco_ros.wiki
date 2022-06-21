1. Download latest mujoco package

    a) https://github.com/deepmind/mujoco/releases

    b) Unpack and place in `~/.mujoco/`
2. Set up Mushr.io requirements

    a) If you haven’t installed git, run `sudo apt install git-all`

    b) Make sure you have installed ROS melodic according to these instructions: http://wiki.ros.org/melodic/Installation/Ubuntu

    c) Install required ros packages:
`sudo apt install -y ros-melodic-ackermann-msgs ros-melodic-map-server ros-melodic-serial ros-melodic-urg-node ros-melodic-robot-state-publisher ros-melodic-xacro ros-melodic-realsense2-description`
3. Create a catkin workspace (like `mushr_ws`) and create a `src` directory in there
4. Clone the following directories into the src directory:

    a) https://github.com/ToyotaResearchInstitute/mushr_sim

    b) https://github.com/prl-mushr/mushr.git

    c) https://github.com/prl-mushr/mushr_base.git 
5. Set up the mushr mujoco ros wrapper

    a) Clone the mushr mujoco ros repo into the src directory: https://github.com/ToyotaResearchInstitute/mushr_mujoco_ros

    b) Check out the `open-source-mujoco-update` branch

   c) Install GL libraries with `sudo apt-get install libglfw3-dev libglew-dev`
6. Move out to your workspace directory (`mushr_ws`) and run `catkin_make`
7. Run `source mushr_ws/devel/setup.bash` in any terminal you would like to launch mujoco from
8. To test, run `roslaunch mushr_mujoco_ros one_car.launch` and try driving the car around with the WASD keys.
