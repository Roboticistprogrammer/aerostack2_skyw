git clone https://github.com/Roboticistprogrammer/aerostack2_skyw.git
cd aerostack2_skyw

mkdir -p src
vcs import src < aerostack2.repos

source /opt/ros/humble/setup.bash
rosdep update
rosdep install --from-paths src --ignore-src -r -y

colcon build --symlink-install
source install/local_setup.bash