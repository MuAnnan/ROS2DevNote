# 	概述

参考的文档和视频:

ROS 2 Documentation - Humble: https://docs.ros.org/en/humble/index.html







# 在 Ubuntu22 安装 ROS Humble

完全按照 [ROS 2 Documentation - Humble](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) 中的描述，在 Ubuntu22 中安装 ROS2 Humble 的步骤如下 (终端需要接入外网):

1. 首先，确保启用了 Ubuntu Universe 仓库:

   ```bash
   sudo apt install software-properties-common
   sudo add-apt-repository universe
   ```

2. 添加 ROS2 的 GPG 密钥:

   ```bash
   sudo apt update && sudo apt install curl -y
   sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
   ```

3. 将仓库添加到源列表中:

   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
   ```

4. 更新 apt 软件包缓存，安装 ROS2 Humble 桌面 和 开发工具:

   ```bash
   sudo apt update
   sudo apt upgrade
   sudo apt install ros-humble-desktop
   sudo apt install ros-dev-tools
   ```

5. 将 ROS2 Humble 添加至系统环境中 (这一步也可以直接写在 /.bashrc 文件中，重新打开终端生效):

   ```bash
   echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
   source ~/.bashrc
   ```








# workspace, package 和 node 的概念

一个 workspace 下有多个 package，一个 package 下有多个 node。

一个 workspace 就是一个文件夹；而一个 node 就是一个文件。

一个 python package 由:

- `package.xml` `resource/<package_name>` `setup.cfg` 
- `setup.py` 包含安装 package 的说明
- `<package_name>` 一个与 package 同名的目录，ROS2 工具用它来查找 package，包含 `__init__.py` 







# 使用 apt install 安装 package

使用 `apt install` 命令安装 package，package 会自动放置在系统目录 (`/opt/ros/humble`)，也不用手动 source 就自动生效。

```bash
sudo apt install ros-<version>-<package_name>
```







# 手动创建 package

初始化 package 的命令如下:

```bash
ros2 pkg create \
	--build-type ament_python \  # 声明 package 的编译类型，如果是 c++ 类型的，这里的值应当为 ament_cmake
	--dependencies rclpy \       # (可选) 声明 package 的依赖 (即使这里没有声明，后面也可以添加新的依赖)
	--node-name <node_name> \    # (可选) 使用该参数，会在 package 中创建一个简单的 "Hello World" 类型的 node，并自动配置好入口文件，使得可以直接用 ROS2 run <package_name> <node_name> 的格式去执行该文件 (即使这里没有声明，后面也可以手动创建 node，并自行配置入口文件)
	<package_name>
```







# 在 C++ package 中创建 C++ node 并配置入口文件

进入 package 的 src 目录下，直接创建 C++ 文件，例如 `talker.cpp` 和 `listener.cpp`。

打开 package 目录下的 `CMakeLists.txt` 文件，加入以下内容:

```cmake
...
add_executable(talker src/talker.cpp)  # 注意，这里的 talker 是可以任意起的，并不必一定要与文件名一致，这里的 talker 决定了 ros2 run <package_name> <node_name> 中 <node_name> 的名称，以及在该文件中 ament_target_dependencies 和 install 都是以该 talker 为索引
ament_target_dependencies(talker rclcpp std_msgs)  # 这里要写上 talker 文件的所有依赖

add_executable(listener src/listener.cpp)
ament_target_dependencies(listener rclcpp std_msgs)

install(TARGETS
  talker
  listener
  DESTINATION lib/${PROJECT_NAME})
```







# 在 C++ package 中添加新依赖

例如，要加入新依赖 `rclcpp` 和 `moveit_ros_planning_interface` ，其中 `moveit_ros_planning_interface` 是另一个手动创建的 package 中定义的。

打开 `package.xml`，加入以下内容:

```xml
<depend>rclcpp</depend>
<depend>moveit_ros_planning_interface</depend>
```

打开 `CMakeLists.txt`，加入以下内容:

```cmake
find_package(rclcpp REQUIRED)
find_package(moveit_ros_planning_interface REQUIRED)

add_executable(talker src/talker.cpp)
ament_target_dependencies(talker rclcpp moveit_ros_planning_interface)  # 这里写入 talker 的所有依赖
```

这样就可以在 talker 中使用添加的新依赖。

如果在初始化 package 时，声明了这些依赖，以上内容会自动配置好。







# 在 C++ package 中自定义 msg 和 srv

1. 创建 msg 和 srv 文件:

   在 package 下创建 `msg` 文件夹，在里面创建名为 `Num.msg` 和 `Sphere.msg` 的文件，分别写入:

   ```
   int64 num
   ```

   ```
   geometry_msgs/Point center
   float64 radius
   ```

   (可以看到，在 `Sphere.msg` 中还用到了额外依赖中的类型)

   在 package 下创建 `srv` 文件夹，在里面创建名为 `AddThreeInts.srv` 文件，写入:

   ```
   int64 a
   int64 b
   int64 c
   ---
   int64 sum
   ```

2. 将自定义的接口转换为特定语言的代码，打开 `CMakeLists.txt`，加入以下内容:

   ```cmake
   find_package(geometry_msgs REQUIRED)
   find_package(rosidl_default_generators REQUIRED)
   
   rosidl_generate_interfaces(${PROJECT_NAME}
     "msg/Num.msg"
     "msg/Sphere.msg"
     "srv/AddThreeInts.srv"
     DEPENDENCIES geometry_msgs
   )
   
   # 如果是在自己软件包中使用 srv，还要写入以下两行 CMake 代码 (反之，则不用添加)
   rosidl_get_typesupport_target(cpp_typesupport_target ${PROJECT_NAME} rosidl_typesupport_cpp)
   target_link_libraries(<package_name> "${cpp_typesupport_target}")
   
   ament_export_dependencies(rosidl_default_runtime)
   ```

3. 打开 `package.xml`，加入以下内容:

   ```xml
   <depend>geometry_msgs</depend>
   <buildtool_depend>rosidl_default_generators</buildtool_depend>
   <exec_depend>rosidl_default_runtime</exec_depend>
   <member_of_group>rosidl_interface_packages</member_of_group>
   ```







# 在 Python package 中创建 Python node 并配置入口文件

进入 package 的 src 目录下，直接创建 Python 文件，例如 `talker.py` 和 `listener.py`。

打开 package 目录下的 `setup.py` 文件，加入以下内容:

```python
entry_points={
    'console_scripts': [
        '<node_name> = <package_name>.<node_py_name>:main',  # <node_py_name> 是真实的 node py 文件的名字 (不包括.py后缀)，而 <node_name> 可以自定义，不一定要与 <node_py_name> 相同
      	'talker = <package_name>.talker:main',
      	'listener = <package_name>.listener:main'
    ],
},
```







# 在 Python package 中添加新依赖

例如，要加入新依赖 `rclpy` 和 `moveit_service_package`，其中 `moveit_service_package` 是手动创建的 package。

打开 `package.xml`，加入以下内容:

```xml
<depend>rclpy</depend>
<depend>moveit_service_package</depend>
```

打开 `setup.py`，加入以下内容:

```python
package_name = 'rclpy'
package_name = 'moveit_service_package'
```

这样就可以在该 package 下的 node 文件中使用添加的新依赖。

如果在初始化 package 时，声明了这些依赖，以上内容会自动配置好。







# 编译 workspace & 运行 nodes

可以直接用 `colcon build` 命令对 workspace 进行编译。

此外，还有一些参数可供选择:

```bash
colcon build \
	--packages-select <package_name> \  # 单独选择指定 package 进行编译。适用于编译完整个 workspace 后，现在只修改了一个 package 中的文件，就使用该命令单独编译该 package，节省编译时间
	--paralledl-workers 3
```

之后，就可以运行 package 中的 nodes 了:

```bash
source install/setup.bash  # 在该 workspace 路径下 (每次编译完都要运行该指令)
ros2 run <package_name> <node_name>
```







# ROS2 python 语法

## 节点基本框架

```python
import rclpy
from rclpy.node import Node

class HelloWorldNode(Node):  # 继承 Node 类
    def __init__(self):
        super().__init__('hello_world_node')     # 调用 Node 类的构造函数，初始化 node，名为 'hello_world_node'
        self.get_logger().info('Hello, world!')  # 打印信息

def main(args=None):
    rclpy.init(args=args)    # 初始化该 ROS2 Python 接口
    node = HelloWorldNode()  # 创建 node 实例
    rclpy.spin_once(node)    # 只执行一次就结束
    node.destroy_node()      # 销毁 node 实例
    rclpy.shutdown()         # 关闭该 ROS2 Python 接口
    
if __name__ == '__main__':
    main()
```



## 发布者节点

以下是一个简单的 Python 话题发布者程序:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalPublisher(Node):  # 继承 Node 类
    def __init__(self):
        super().__init__('minimal_publisher')  # 调用 Node 类的构造函数，初始化 node，名为 'minimal_publisher'
        self.publisher_ = self.create_publisher(String, 'topic', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0
        
    def timer_callback(self):
        msg = String()
        msg.data = 'Hello World: %d' % self.i
        self.publisher_.publish(msg)
        self.get_logger().info('Publishing: "%s"' % msg.data)
        self.i += 1
        
def main(args=None):
    rclpy.init(args=args)
    node = MinimalPublisher()
    
    rclpy.spin(node)		# 不让节点退出，直到节点被明确关闭
    node.destroy_node()	
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html



## 订阅者节点

以下是一个简单的 Python 话题订阅者程序:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__('minimal_subscriber')
        self.subscription = self.create_subscription(
            String,
            'topic',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning
        
    def listener_callback(self, msg):
        self.get_logger().info('I heard: "%s"' % msg.data)

def main(args=None):
    rclpy.init(args=args)
    node = MinimalSubscriber()
    
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```



## 客户端节点

代码示例:

```python
import sys
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class ClientNode(Node):
    def __init__(self):
        super().__init__('minimal_client_async')
        self.client = self.create_client(AddTwoInts, 'add_two_ints')  # 创建一个客户端实例，指定 srv 类型为 AddTwoInts，服务名称为 'add_two_ints'
        while not self.client.wait_for_service(timeout_sec=1.0):      # 在服务可用之前不断等待，每秒检查一次。若服务未准备好，则输出日志提醒
            self.get_logger().info('service not available, waiting again...')
        self.request = AddTwoInts.Request()  # 创建一个请求实例，用于填充两个整数的值
        
    def send_request(self, a, b):  # 声明 向服务端 发送请求的方法函数
        self.request.a = a
        self.request.b = b
        self.future = self.client.call_async(self.request)   # 客户端 向 服务端 发送请求(异步)，返回一个 Future 对象，用于追踪结果
        rclpy.spin_until_future_complete(self, self.future)  # 阻塞进程 直到服务端返回结果
        return self.future.result()                          # return 服务端响应的结果

def main(args=None):
    rclpy.init(args=args)
    node = ClientNode()  # 初始化 node 实例
    response = node.send_request(int(sys.argv[1]), int(sys.argv[2]))  # 调用 上面自定义的 send_request 方法
    minimal_client.get_logger().info('Result of add_two_ints: for %d + %d = %d' % (int(sys.argv[1]), int(sys.argv[2]), response.sum))
    minimal_client.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```



AddTwoInts 是一个 srv

```
int64 a
int64 b
---
int64 sum
```







# ROS2 C++ 语法

## 最简单的节点

最简单的打印 "Hello World" 的节点

```c++
#include "rclcpp/rclcpp.hpp"  // 引入 ROS2 中的 C++ 客户端 rclcpp，提供 节点、日志、服务等功能

int main(int argc, char **argv) {
  rclcpp::init(argc, argv);  // 初始化 ROS 2
  auto node = rclcpp::Node::make_shared("hello_world_node");  // 创建一个节点，名为 "hello_world_node"
  RCLCPP_INFO(node->get_logger(), "Hello World");  // 打印日志信息
  rclcpp::spin(node);  // 节点进入一个循环，程序会阻塞在这里，直到用户按下 Ctrl + C
  rclcpp::shutdown();  // 清理当前节点进程的 ROS2 资源，安全退出。
  return 0;
}
```





## 服务端节点

创建一个名为 `cpp_srvcli` 的 package:

```bash
ros2 pkg create --build-type ament_cmake cpp_srvcli --dependencies rclcpp example_interfaces
```

在 src 下创建文件 `add_two_ints_server.cpp`，写入代码:

```c++
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/srv/add_two_ints.hpp"  // 导入内置服务定义 AddTwoInts 的头文件，这个服务的请求包含两个整数 a 和 b，响应包含一个整数 sum。
#include <memory>  // 使用 std::shared_ptr 智能指针，用于管理对象生命周期，避免内存泄漏

// 定义一个名为 add 的函数，作为服务端收到请求时的回调函数。
// request：请求对象的智能指针，包含两个整数 a 和 b。 response：响应对象的智能指针，用来写入计算结果 sum。
void add(const std::shared_ptr<example_interfaces::srv::AddTwoInts::Request> request,
          		 std::shared_ptr<example_interfaces::srv::AddTwoInts::Response> response) {
  response->sum = request->a + request->b;  // 对请求中的 a 和 b 求和，并将结果赋值给响应对象中的 sum 成员。
  RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "Incoming request\na: %ld" " b: %ld", request->a, request->b);
  RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "sending back response: [%ld]", (long int)response->sum);
}

int main(int argc, char **argv) {
  rclcpp::init(argc, argv);
  std::shared_ptr<rclcpp::Node> node = rclcpp::Node::make_shared("add_two_ints_server");  // 创建一个名为 "add_two_ints_server" 的 ROS 节点
  rclcpp::Service<example_interfaces::srv::AddTwoInts>::SharedPtr service =
    node->create_service<example_interfaces::srv::AddTwoInts>("add_two_ints", &add);  // 创建一个名为 "add_two_ints" 的服务，服务类型为 AddTwoInts。
  RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "Ready to add two ints.");
  rclcpp::spin(node);
  rclcpp::shutdown();
}
```

注意，这里使用到了 example_interfaces 中的 srv 的 add_two_ints.hpp，即 `#include "example_interfaces/srv/add_two_ints.hpp"`

如果是在该包中自己创建的 srv 类型，那就 `#include "<package_name>/srv/<srv_name>"` ，同时代码中对应的部分也进行修改。

