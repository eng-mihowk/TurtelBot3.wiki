## turminal يجب عليك ادخال بعض الاسطر البرمجيه في turtelBot3 لتشغيل 
## جديد terminal لديك ثم قم بفتح ROS و لنبدأ عمليه التنصيب تاكد اولا من نوع نظام 
### Install ROS 1 on Remote PC:
## و ادخل هذه الاوامر كل واحد بحده
* ` sudo apt update`
* ` sudo apt upgrade`
* ` wget https://raw.githubusercontent.com/ROBOTIS-GIT/robotis_tools/master/install_ros_melodic.sh`
* ` chmod 755 ./install_ros_melodic.sh `
* ` bash ./install_ros_melodic.sh`
## Install Dependent ROS 1 Packages:
## الان نقوم بتنزيل بعض الحزم بأستخدام الاسطر التاليه 
* `sudo apt-get install ros-melodic-joy ros-melodic-teleop-twist-joy \`
*   `ros-melodic-teleop-twist-keyboard ros-melodic-laser-proc \`
*   `ros-melodic-rgbd-launch ros-melodic-depthimage-to-laserscan \`
*   `ros-melodic-rosserial-arduino ros-melodic-rosserial-python \`
*   `ros-melodic-rosserial-server ros-melodic-rosserial-client \`
*   `ros-melodic-rosserial-msgs ros-melodic-amcl ros-melodic-map-server \`
*   `ros-melodic-move-base ros-melodic-urdf ros-melodic-xacro \`
*   `ros-melodic-compressed-image-transport ros-melodic-rqt* \`
*   `ros-melodic-gmapping ros-melodic-navigation ros-melodic-interactive-markers`
## نقوم بأدخالها كلها مع بعض دفعه واحده
## Install TurtleBot3 Packages:
## TurtelBot3الان نقوم بتنصيب حزم ال
## نقوم بأدخالها كلن على حده
* `sudo apt-get install ros-melodic-dynamixel-sdk
*  sudo apt-get install ros-melodic-turtlebot3-msgs
*  sudo apt-get install ros-melodic-turtlebot3`
## Set TurtleBot3 Model Name:
## نقوم بأختيار النوع الذي نريد العمل عليه turtelBot في الخطوة الاخيره في عمليه تنصيب حزم 
## waffle pi او burger تستطيع الاختيار اما نسخه 
## burger الامر الخاص لنسخه 
`echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc`
## waffle pi اما الخاص بنسخه 
`echo "export TURTLEBOT3_MODEL=waffle_pi" >> ~/.bashrc`
## turtelBot3 بهذا الشكل نكون قد انتهينا من عمليه تنصيب حزم 
### Gazebo Simulation Install Simulation Package:
## في هذه المرحله نقوم بتثبت حزم العالم الافتراضي 
## خاص temrinal ولكي نقوم بذلك ندخل هذه الاسطر كلن على حده في 
* `cd ~/catkin_ws/src/
*  git clone -b melodic-devel https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git
*  cd ~/catkin_ws && catkin_make`
## خاص به terminal بعد الانتهاء من هذه الخطوة ندخل هذا الامر في 
`source ~/catkin_ws/devel/setup.bash`
### Launch Simulation World:
## و المنزلturtelBot3 مع الروبوت نحتاج ان نحدد العالم الذي نود العمل عليه هناك ثلاث انواع من العوالم الفارغ و عالم gazebo  لتشغيل نظام 
## turtelBot3 في المشروع الذي قمت به اخترت عالم
## نقوم بأدخال الاوامر التاليهgazebo ولنبدأ تشغيل 
`export TURTLEBOT3_MODEL=burger`
`roslaunch turtlebot3_gazebo turtlebot3_world.launch`
## مع الروبوت gazebo وهكذا تكون قد شغلت 
### SLAM Simulation:
## او المنزلturtleBot3 يجب ان يكون العالم اما عالم SLAM لتشغيل 
## termianl ثم تقوم بأدخال الاوامر التاليه كلن على حده في 
* `export TURTLEBOT3_MODEL=burger
*  roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping`
## خاص بهTerminal تقوم بأدخال الاسطر التاليه في SLAM ولتسطيع التحكم في الروبوت داخل 
* ` export TURTLEBOT3_MODEL=burger
*   roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`
## بعد ان تجوب العالم و تريد ان تحفظ البيئة التي قرأها الروبوت استخدم الامر التالي
`rosrun map_server map_saver -f ~/map`
## SLAM و gazebo في برنامج turtelBot3 بهذا الشكل تكون قد اتممت تشغيل روبوت 
## للاطلاع على مزيد من المعلومات [TurtleBor3](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/#pc-setup)