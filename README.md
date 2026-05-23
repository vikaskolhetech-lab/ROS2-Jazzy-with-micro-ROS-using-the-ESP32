# ROS2-Jazzy-with-micro-ROS-using-the-ESP32
ROS2 Jazzy with micro ROS using the ESP32 robot
That will be much smoother. Running on a dedicated Ubuntu machine is the best option for ROS2 Jazzy + micro-ROS + robots.

I’ll give you a clean beginning-to-end installation flow for:

Ubuntu 24.04 + ROS2 Jazzy + ESP32 + micro-ROS + Wireless LED control

1. Update Ubuntu

Open terminal:

sudo apt update
sudo apt upgrade -y

Reboot:

sudo reboot
2. Install ROS2 Jazzy
Add locale
sudo apt update
sudo apt install locales -y
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

Check:

locale
Add ROS2 repository
sudo apt install software-properties-common -y
sudo add-apt-repository universe

Install curl:

sudo apt install curl -y

Add key:

sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

Add repo:

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

Update:

sudo apt update

Install ROS2 Jazzy Desktop:

sudo apt install ros-jazzy-desktop -y
3. Source ROS2 Automatically

Run:

echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc

Verify:

printenv | grep ROS

Expected:

ROS_DISTRO=jazzy
ROS_VERSION=2

Test:

ros2 topic list
4. Install Docker

Install:

sudo apt install docker.io -y

Enable:

sudo systemctl enable docker
sudo systemctl start docker

Check:

docker --version
5. Install micro-ROS Agent

Pull Docker image:

sudo docker pull microros/micro-ros-agent:jazzy
6. Find Ubuntu Wi-Fi IP

Connect Ubuntu to same hotspot/router as ESP32.

Run:

hostname -I

Example:

192.168.1.20

You will use this IP in ESP32 code.

7. Install Arduino IDE

Download:

Arduino IDE

Or terminal:

sudo snap install arduino
8. Install ESP32 Board

Arduino IDE:

File → Preferences

Add:

https://espressif.github.io/arduino-esp32/package_esp32_index.json

Go:

Tools → Board → Boards Manager

Search:

esp32

Install:

ESP32 by Espressif Systems

9. Install micro-ROS Library

Arduino IDE:

Sketch → Include Library → Manage Libraries

Search:

micro_ros_arduino

Install it.

10. Start micro-ROS Agent

Open terminal:

sudo docker run -it --rm -p 8888:8888/udp microros/micro-ros-agent:jazzy udp4 --port 8888 -v6

Keep terminal open.

Expected:

running... | port: 8888
11. Upload ESP32 Code

Replace:

hotspot name
password
Ubuntu IP

Example IP:

char agent_ip[] = "192.168.1.20";

Use this code:

#include <micro_ros_arduino.h>
#include <WiFi.h>

#include <rcl/rcl.h>
#include <rclc/rclc.h>
#include <rclc/executor.h>
#include <std_msgs/msg/bool.h>

char ssid[] = "iPhone";
char password[] = "YOUR_PASSWORD";

char agent_ip[] = "YOUR_UBUNTU_IP";
uint32_t agent_port = 8888;

rcl_allocator_t allocator;
rclc_support_t support;
rcl_node_t node;
rcl_subscription_t subscriber;
rclc_executor_t executor;

std_msgs__msg__Bool msg;

#define LED_PIN 2

void callback(const void * msgin)
{
  const std_msgs__msg__Bool * msg =
      (const std_msgs__msg__Bool *)msgin;

  digitalWrite(LED_PIN, msg->data);
}

void setup()
{
  Serial.begin(115200);

  pinMode(LED_PIN, OUTPUT);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED)
  {
    delay(1000);
  }

  set_microros_wifi_transports(
      ssid,
      password,
      agent_ip,
      agent_port
  );

  delay(2000);

  allocator = rcl_get_default_allocator();

  rclc_support_init(
      &support,
      0,
      NULL,
      &allocator
  );

  rclc_node_init_default(
      &node,
      "esp32_led_node",
      "",
      &support
  );

  rclc_subscription_init_default(
      &subscriber,
      &node,
      ROSIDL_GET_MSG_TYPE_SUPPORT(
          std_msgs,
          msg,
          Bool),
      "led_control"
  );

  rclc_executor_init(
      &executor,
      &support.context,
      1,
      &allocator
  );

  rclc_executor_add_subscription(
      &executor,
      &subscriber,
      &msg,
      &callback,
      ON_NEW_DATA
  );
}

void loop()
{
  rclc_executor_spin_some(
      &executor,
      RCL_MS_TO_NS(100)
  );
}

Upload to ESP32.

12. Verify Connection

Ubuntu terminal should show:

session established
participant created
subscriber created
13. LED ON

New terminal:

ros2 topic pub /led_control std_msgs/msg/Bool "{data: true}"

LED ON ✅

14. LED OFF
ros2 topic pub /led_control std_msgs/msg/Bool "{data: false}"

LED OFF ✅

This setup will also become the base for your ROS2 autonomous robot with ESP32 motor control later.
