1. Use SSH on your terminal to connect using ssh [hello-robot@10.42.0.1](mailto:hello-robot@10.42.0.1)
2. Terminal 1 (basic commands):
	1. Double check connection using `roscore` and export ROS_IP if needed
3. Terminal 2 (start mapping):
	1. Use command `roslaunch stretch_navigation mapping.launch teleop_type:=joystick` to start creating the map with the robot
		1. After recoding, save the map by executing command ` rosrun map_server map_saver -f /home/hello-robot/stretch_user/maps/map_name` in another terminal and replace the name of the map with the correct one. This will automatically create new .yaml and .pgm files under  `~\stretch_user\maps` directory 
	2. If map file already exists under `~\stretch_user\maps` directory, then use command `oslaunch stretch_navigation navigation.launch map_yaml:=/home/hello-robot/stretch_user/maps/map_name.yaml` and replace the name of the file with the correct one
	3. If you want to open rviz, run `ssh hello-robot@10.42.0.1 -X` in another terminal and run `rosrun rviz rviz`
        4. Also probably wouldn't hurt to have `roslaunch stretch_core stretch_driver.launch broadcast_odom_tf:=true` running in some terminal but not sure if necessary in terms of launching the correct rostopics and whatnot
4. Terminal 3 + 4 (navigation):
	1. If navigation_pkg does not exist in robot terminal or need to be updated, use `git pull` to check the latest version of main branch and from your Ubuntu terminal (at the root of 26P11 directory) execute command `scp -r navigation_pkg hello-robot@10.42.0.1:~/catkin_ws/src/`
		1. If you need to remove the previous package, run `rm -rf navigation_pkg` from robot terminal 
	2. Build workspace
		1. `cd ~/catkin_ws`
		2. `source /opt/ros/noetic/setup.bash`
		3. `catkin_make`
		4. `source devel/setup.bash`
		5. `rospack find navigation_pkg`
			1. Check that package exists
		6. `chmod +x ~/catkin_ws/src/navigation_pkg/scripts/listen_target_point.py`
			1. This compiles the file into an executable file in the terminal, same for step 7
		7. `chmod +x ~/catkin_ws/src/navigation_pkg/scripts/publish_dummy_target_point.py`
		8. Open new terminal
			1. `source ~/catkin_ws/devel/setup.bash`
			2. `rosrun navigation_pkg listen_target_point.py`
		9. Open new terminal
			1. `source ~/catkin_ws/devel/setup.bash`
			2. `rosrun navigation_pkg publish_dummy_target_point.py`
			3. If need to change the coordinates, open Vim using `~/catkin_ws/src/navigation_pkg/scripts` and `vim publish_dummy_target_point.py`
				1. Edit by clicking A button from keyboard and after changes push Esc button and type ":wq" to terminal prompt. If you want to undo anything you changed, type ":wa"
				2. After editing, rerun `chmod +x ~/catkin_ws/src/navigation_pkg/scripts/publish_dummy_target_point.py` and then you can call the script using `rosrun navigation_pkg publish_dummy_target_point.py`