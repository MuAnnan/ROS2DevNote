# 	Reference

ROS.org ROS 教程：http://wiki.ros.org/cn/ROS/Tutorials#A.2BUh1.2Bp2VZegs-

Autolabor主站：http://www.autolabor.com.cn/book/ROSTutorials/chapter1/12-roskai-fa-gong-ju-an-zhuang/124-an-zhuang-ros.html







# Ubuntu 安装 ROS

Ubuntu16 安装 ROS Kinetic







## Ubuntu20 安装 ROS Noetic

Reference:

ROS.org Ubuntu install of ROS Noetic: https://wiki.ros.org/noetic/Installation/Ubuntu

Autolabor主站: http://www.autolabor.com.cn/book/ROSTutorials/chapter1/12-roskai-fa-gong-ju-an-zhuang/124-an-zhuang-ros.html



Ros Noetic 仅支持 python3，不支持 python2.7



安装步骤：

1. 设置计算机接收来自 packages.ros.org 或者 清华源、中科大源 的软件：

   ```shell
   sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
   ```

   ```shell
   sudo sh -c '. /etc/lsb-release && echo "deb http://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu/ `lsb_release -cs` main" > /etc/apt/sources.list.d/ros-latest.list'
   ```

   ```shell
   sudo sh -c '. /etc/lsb-release && echo "deb http://mirrors.ustc.edu.cn/ros/ubuntu/ `lsb_release -cs` main" > /etc/apt/sources.list.d/ros-latest.list'
   ```

2. 设置 key 和 安装

   ```shell
   sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
   ```

   ```shell
   sudo apt update
   sudo apt install ros-noetic-desktop-full
   ```

3. 配置环境变量

   ```shell
   echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
   source ~/.bashrc
   ```





## Ubuntu18 安装 ROS Melodic

ROS.org Ubuntu install of ROS melodic: https://wiki.ros.org/melodic/Installation/Ubuntu

ROS.org UbuntuMirrors: https://wiki.ros.org/ROS/Installation/UbuntuMirrors



安装步骤：

1. 设置计算机接收来自 packages.ros.org 或者 清华源、中科大源 的软件：

   ```shell
   sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
   ```

   ```shell
   sudo sh -c '. /etc/lsb-release && echo "deb http://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu/ `lsb_release -cs` main" > /etc/apt/sources.list.d/ros-latest.list'
   ```

   ```shell
   sudo sh -c '. /etc/lsb-release && echo "deb http://mirrors.ustc.edu.cn/ros/ubuntu/ `lsb_release -cs` main" > /etc/apt/sources.list.d/ros-latest.list'
   ```

2. 设置 key 和 安装

   ```shell
   sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
   ```

   ```shell
   sudo apt update
   sudo apt install ros-melodic-desktop-full
   ```

3. 配置环境变量

   ```shell
   echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
   source ~/.bashrc
   ```















# ROS 基本概念

在 ROS (Robot Operating System) 中，工作空间 (Workspace) 是一个目录结构，用于存放 ROS 软件包、源码、编译结果和环境配置等内容。工作空间的作用是组织和管理 ROS 工程，使开发者能够高效的构建和运行 ROS 应用。

ROS 工作空间中的软件包 (Package) 是 代码的基本组织单元。每个软件包包含特定的功能。通常，一个工作空间包含多个软件包，它们可以相互依赖，共同组成一个完整的机器人系统。

而软件包中的节点 (node) 是独立运行的进程，负责执行特定任务。

​	同时它也对应一个文件，每个节点对应的编程文件可以用 C++ 或 Python 编写。

一个软件包通常包含一个或多个节点，它们之间通过 ROS 的通信机制（话题、服务、参数等）进行交互。

​	值得一提的是，ROS客户端库（roscpp rospy）可以让用不同编程语言编写的节点进行相互通信。





## 理解 ROS 话题

官方文档教程参见：https://wiki.ros.org/cn/ROS/Tutorials/UnderstandingTopics

ROS 节点之间可通过话题来进行通信，一个发布话题，一个订阅话题。





## 理解 ROS 服务和参数

官方文档教程参见：https://wiki.ros.org/cn/ROS/Tutorials/UnderstandingServicesParams

节点之间还可以通过服务来进行通讯。服务允许节点发送一个**请求（request）**并获得一个**响应（response）**。









# 初始化工作空间 & 创建软件包

ros wiki 教程: https://wiki.ros.org/cn/ROS/Tutorials/CreatingPackage



在使用 ros 完成一个项目时，首先第一步是要为其创建一个工作空间。

catkin 是常用的工作空间管理工具，初始化一个 catkin 工作空间的步骤如下:

1. 创建一个文件夹（文件夹名称为工作空间的名称），在该文件夹下创建 src 文件夹。

2. 在工作空间文件夹下（非 src 文件夹下）打开终端，运行以下命令进行初始化:

   ```shell
   catkin_make
   ```

3. 接下来，便可以在 src 文件夹下创建软件包。

   在 src 文件夹下运行以下命令： (同时声明这个软件包依赖于 std_msgs、roscpp 和 rospy)

   ```shell
   catkin_create_pkg <软件包名称> std_msgs roscpp rospy
   ```

   这会创建该 软件包名称 的文件夹，软件包里包含 package.xml 和 CMakeLists.txt 文件。这两个文件部分填写了在执行`catkin_create_pkg`命令时提供的信息

4. 最后，在 catkin 工作区中再次执行 catkin_make 命令中构建软件包:

   ```shell
   catkin_make
   ```

   







# 使用 rosrun 执行 python 节点

ros wiki 教程: http://wiki.ros.org/cn/ROS/Tutorials/WritingPublisherSubscriber%28python%29



而想要使用 rosrun 运行自己写的 python 节点的步骤如下：

1. 给 python 文件添加可执行权限，在当前路径终端下，执行以下命令（假设文件名称为 talker.py）:

   ```shell
   chmod +x talker.py
   ```

2. 将该软件包下 CMakeLists.txt 文件中以下这段文本取消注释，并加入 python 文件的路径:

   ```
   catkin_install_python(PROGRAMS scripts/talker.py
     DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
   )
   ```

   如果涉及多个 python 文件，则像下面这样写入:

   ```
   catkin_install_python(PROGRAMS
     scripts/talker_p.py
     scripts/listener_p.py
     DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
   )
   ```

3. 最后回到工作空间路径，使用 catkin_make 命令进行编译，然后执行 source 命令

   ```shell
   catkin_make
   source ./devel/setup.bash
   ```

   此时便可以用 rsorun 运行该软件包下的该节点了

   ```shell
   rosrun beginner_tutorials talker.py
   ```



注意！代码的首行一定要写 `#! /usr/bin/env python` ，否则会报错



ROS 中还有有一个简单的使用 `rosrun` 运行节点的示例:

在运行所有的 ROS 程序前，都要运行 roscore 命令

```shell
roscore 
```

然后在一个新的终端中运行

```shell
rosrun turtlesim turtlesim_node
```









# rospy 基础语法

如果想要一个 Python 文件使用 ROS 的通信，就需要使用 ROS 提供的 rospy 库。

​	init_node 方法是来初始化在 ROS 中的通讯节点。

示例代码如下：

```python
import rospy
rospy.init_node('talker', anonymous=True)  # anonymous 参数可以省略，其作用是在名字末尾添加随机数，防止名字重复
```



 `rospy.loginfo` 它有3个任务：打印消息到屏幕上；把消息写入节点的日志文件中；写入rosout。





Reference: 

ROS.org: http://wiki.ros.org/rospy/Tutorials



`std_msgs.msg`的导入则是为了使我们能够重用`std_msgs/String`消息类型（即一个简单的字符串容器）来发布。

`pub = rospy.Publisher("chatter", String, queue_size=10)`声明该节点正在使用`String`消息类型发布到`chatter`话题。

​	这里的`String`实际上是`std_msgs.msg.String`类。

​	`queue_size`参数用于在订阅者接收消息的速度不够快的情况下，限制排队的消息数量。

​	tcp_nodelay，如果为True的话，设置节点延迟在 tcp 节点上。这个结果以降低发布者的效率为代价。

```python
from std_msgs.msg import String
pub = rospy.Publisher('chatter', String, queue_size=10)
```



创建一个 rospy.Rate 对象，并借助其方法 sleep()，以达到想要的速率循环。例如参数为 10 时，即每秒循环十次

```python
rate = rospy.Rate(10)

while not rospy.is_shutdown():
  hello_str = "hello world %s" % rospy.get_time()
  rospy.loginfo(hello_str)
  pub.publish(hello_str)
  rate.sleep()
```

上面的代码是一个相当标准的rospy结构：检查`rospy.is_shutdown()`标志，然后执行代码逻辑。你必须查看`is_shutdown()`以检查程序是否应该退出（例如有`Ctrl+C`或其他）。

pub.publish(hello_str) 将一个字符串发布到`chatter`话题。

rate.sleep() 和`time.sleep()`类似

此循环还调用了`rospy.loginfo(str)`，它有3个任务：打印消息到屏幕上；把消息写入节点的日志文件中；写入[rosout](http://wiki.ros.org/rosout)。[rosout](http://wiki.ros.org/rosout)是一个方便的调试工具：您可以使用[rqt_console](http://wiki.ros.org/rqt_console)来拉取消息，而不必在控制台窗口找你节点的输出。





这声明你的节点订阅了`chatter`话题，类型是`std_msgs.msgs.String`。当接收到新消息时，`callback`函数被调用，消息作为第一个参数。

```python
rospy.init_node('listener', anonymous=True)
rospy.Subscriber("chatter", String, callback)
```



`rospy.spin()`只是不让你的节点退出，直到节点被明确关闭。













# ROS msg 类型

Reference: https://robot.czxy.com/car/addenda/rosmsg/



ROS 中 msg 类型有：

bool

int8  int16  int32  int64

float32  float64

string







# 话题通信

## 发布者代码

ros wiki 教程: http://wiki.ros.org/cn/ROS/Tutorials/WritingPublisherSubscriber%28python%29



在发布者代码中，使用 `rospy.Publisher` 创建一个特定名称的话题，例如 "chatter"。

然后使用 `publish` 方法进行发布。

示例代码如下：

```python
import rospy
from std_msgs.msg import String  # 使用 String 消息类型

pub = rospy.Publisher('chatter', String, queue_size=10)  # 创建一个名为 chatter 的话题，消息类型为字符串
																												 # 参数 queue_size 用于在订阅者接收消息的速度不够快的情况下，限制排队的消息数量。
hello_str = "hello world %s" % rospy.get_time()
pub.publish(hello_str)
```



一个循环发布话题的程序如下：

```python
#!/usr/bin/env python3
import rospy
from std_msgs.msg import String  #使用 String 消息类型

def talker():
	pub = rospy.Publisher('chatter', String, queue_size=10)
  rospy.init_node('talker', anonymous=True)
  rate = rospy.Rate(10)
  while not rospy.is_shutdown():
	  hello_str = "hello world %s" % rospy.get_time()
    rospy.loginfo(hello_str)
    pub.publish(hello_str)
    rate.sleep()

if __name__ == '__main__':
  try: talker()
	except rospy.ROSInterruptException: pass
```

创建 rate，在后面使用 sleep 方法，使 while 循环一秒执行10次。

`rospy.is_shutdown()` 当用户按下 Ctrl+C 会返回 True





## 订阅者代码

在订阅者代码中，使用 `rospy.Subscriber` 订阅一个特定名称的话题。

并才参数中写入一个用来接收话题的函数，函数中承接的参数例如名为 data，data.data 中就是接收的内容

示例代码如下：

```python
import rospy
from std_msgs.msg import String

def callback(data):
	rospy.loginfo(rospy.get_caller_id() + "I heard %s", data.data)
   
def listener():
	rospy.init_node('listener', anonymous=True)
	rospy.Subscriber("chatter", String, callback)
	rospy.spin()

	if __name__ == '__main__':
		listener()
```

`rospy.spin()`只是不让节点退出，直到节点被明确关闭。











## 创建自定义的 msg 类型

ROS wiki 教程: https://wiki.ros.org/cn/ROS/Tutorials/CreatingMsgAndSrv

Bilibili 古月入门21讲（话题消息的定义与使用）: https://www.bilibili.com/video/BV1zt411G7Vn?spm_id_from=333.788.videopod.episodes&vd_source=9ac83b3ca683e3dcf6e29152632646e8&p=12



以下是一个创建自定义的 msg 类型的示例：

1. 在软件包下创建文件夹 msg，在该文件夹下创建 `Person.msg` 文件

   ```shell
   touch Person.msg
   ```

   写入自定义的类型

   ```
   string 	name
   uint8 	sex
   uint8 	age
   
   uint8	unknow = 0
   uint8 male	 = 1
   uint8 female = 2
   ```

2. 在 package.xml 中添加功能包依赖：（在最后的 `<!-- The export ...>` 上面）

   ``` xml
   	<build_depend>message_generation</build_depend>
   	<exec_depend>message_runtime</exec_depend>
   ```

3. 在 CMakeLists.txt 文件中，将下面这些取消注释，并添加相关内容

   ```
   find_package(catkin REQUIRED COMPONENTS
   	roscpp
   	rospy
   	std_msgs
   	message_generation  // 添加此项
   )
   ```

   ```
   add_message_files(
     FILES
     Person.msg
   )
   generate_messages(
     DEPENDENCIES
     std_msgs
   )
   ```

   （add_message_files 声明自定义的接口，进行编译；generate_messages 则是说明编译该接口时用到哪些ROS已有的库或者包）

   ```
   catkin_package(
     ...
     CATKIN_DEPENDS message_runtime ...
     ...)
   ```

4. 最后在工作空间下进行 catkin_make

   ```shell
   catkin_make
   ```

   





## 话题通信中使用使用自定义 msg 类型 python 代码

直接从软件包的 msg 中导入自定义的 msg 类型。示例代码如下：

```python
from package_bootcamp.msg import Person
```

然后如对象一样声明，挨个给属性赋值即可。示例代码如下：

```python
person_msg = Person()
person_msg.name = "Tom"
person_msg.age = 18
person_msg.sex = Person.male
```



完整的发布者和订阅者代码示例如下：

发布者

```python
#!/usr/bin/env python
import rospy
from package_bootcamp.msg import Person

def velocity_publisher():
  rospy.init_node("person_publisher", anonymous = True)
  person_info_pub = rospy.Publisher("/person_info", Person, queue_size = 10)
  rate = rospy.Rate(10)
  while not rospy.is_shutdown():
    person_msg = Person()
    person_msg.name = "Tom"
    person_msg.age = 18
    person_msg.sex = Person.male
    
    person_info_pub.publish(person_msg)
    rospy.loginfo("Publish person message[%s, %d, %d]",
                 person_msg.name, person_msg.age, person_msg.sex)
    rate.sleep()
    
if __name__ == "__main__":
  try:
    velocity_publisher()
  except rospy.ROSInterruptException:
    pass
```

订阅者

```python
#!/usr/bin/env python
import rospy
from package_bootcamp.msg import Person

def callback(data):
  rospy.loginfo("Subcribe Person Info: name:%s  age:%d  sex:%d",
               data.name, data.age, data.sex)
  
def person_subscriber():
  rospy.init_node("person_subscriber", anonymous=True)
  rospy.Subscriber("/person_info", Person, callback)
  rospy.spin()
  
if __name__ == "__main__":
  person_subscriber()
```









# 服务通信

## 自定义 srv

ROS wiki 教程: https://wiki.ros.org/cn/ROS/Tutorials/CreatingMsgAndSrv

Bilibili 古月入门21讲（服务数据的定义与使用）: https://www.bilibili.com/video/BV1zt411G7Vn?spm_id_from=333.788.videopod.episodes&vd_source=9ac83b3ca683e3dcf6e29152632646e8&p=15



自定义 srv 文件和自定义 msg 文件类型。以下是一个示例：

1. 在软件包下新建文件夹 `srv` ，里面创建 Person.srv 文件：（srv 与 msg 不能重名）

   ```shell
   touch Person.srv
   ```

   写入

   ```
   string name
   uint8  age
   uint8  sex
   
   uint8 unknow = 0
   uint8 male   = 1
   uint8 female = 2
   ---
   string result
   ```

   --- 线上面的是请求数据，线下面的数据是响应数据

2. 在 package.xml 中添加功能包依赖：（在最后的 `<!-- The export ...>` 上面）(这与 msg 一致)

   ```xml
   	<build_depend>message_generation</build_depend>
   	<exec_depend>message_runtime</exec_depend>
   ```

3. 在 CMakeLists.txt 文件中，将下面这些取消注释，并添加相关内容

   ```
   find_package(catkin REQUIRED COMPONENTS
   	roscpp
   	rospy
   	std_msgs
   	message_generation  # 添加此项
   )
   ```

   ```
   add_servic_files(
     FILES
     Person.srv
   )
   generate_messages(
     DEPENDENCIES
     std_msgs
   )
   ```

   ```
   catkin_package(
     ...
     CATKIN_DEPENDS message_runtime ...
     ...)
   ```







## 服务端代码

ROS wiki 教程: https://wiki.ros.org/cn/ROS/Tutorials/WritingServiceClient%28python%29



在服务端代码中，直接从软件包下导入 srv 数据类型、srv 响应数据类型。

并使用 `rospy.Service` 创建一个服务，并传入函数参数用来处理请求的数据。

示例代码如下：

```python
import rospy
from package_bootcamp.srv import Person, PersonResponse

def personCallback(req):
  rospy.loginfo("Person: name:%s  age:%d  sex:%d", req.name, req.age, req.sex)
  return PersonResponse("OK")  # response 客户端接收到的数据

def person_server():
  rospy.init_node("person_server")
  s = rospy.Service("show_person", Person, personCallback)  # 创建一个名为 show_person 的 sever，注册回调函数 personCallback
  print "Ready to show person information"
  rospy.spin()
  
if __name__ == "__main__":
  person_server()
```





## 客户端代码

在客户端代码中，直接从软件包下导入 srv 数据类型、srv 请求数据类型。

并使用 `rospy.ServiceProxy` 创建一个客户端，随时可以发送请求数据。

示例代码如下：

```python
import sys
import rospy
from package_bootcamp.srv import Person, PersonRequest

def person_client():
  rospy.init_node("person_client")
  rospy.wait_for_service("show_person")  # 等待 show_person server
  try:
    person_client = rospy.ServiceProxy("show_person", Person)  # 创建一个服务客户端，连接名为 show_person 的客户端
    response = person_client("Tom", 20, PersonRequest.male)    # 请求服务调用，输入请求数据
    return response.result
  except rospy.ServiceExeption, e:
    print "service call faild: %s"%e

if __name__ == "__main__":
  print "Show person result : %s" % (person_client())
```









# Action 通信

ROS wiki 教程:

https://wiki.ros.org/cn/actionlib_tutorials/Tutorials

https://wiki.ros.org/cn/actionlib_tutorials/Tutorials/SimpleActionServer%28ExecuteCallbackMethod%29

https://wiki.ros.org/cn/actionlib_tutorials/Tutorials/Writing%20a%20Simple%20Action%20Server%20using%20the%20Execute%20Callback%20%28Python%29

在 ROS 中，Action 是一种用于长期执行任务的通信机制。它通常用于需要反馈、取消或者运行时间较长的任务，如控制机械臂的运行、执行路径规划等。与常规的 Service 和 Topic 不同，Action 允许客户端在请求执行任务时得到反馈，并且可以随时取消任务。

Action 中的服务器端就是机器人，而客户端是向机器人发送任务指令的实体。

在创建包含 Action 通信的软件包时，应该添加 `actionlib` 和 `actionlib_msgs` 的依赖。示例代码如下：

```shell
$ catkin_create_pkg actionlib_tutorials actionlib message_generation roscpp rospy std_msgs actionlib_msgs
```

如果一开始没有添加这两个依赖，也可以后期在 package.xml 文件中添加，例如

```xml
<build_depend>actionlib</build_depend>
<exec_depend>actionlib</exec_depend>
```



## 自定义 action

以下是一个创建自定义 action 的示例:

1. 在软件包下创建 `action` 文件夹，并新建 `MoveToGoal.action` 文件在该文件中定义 action 的 目标、结果和执行中的反馈：

   ```shell
   touch MoveToGoal.action
   ```

   ```
   # 目标：机器人要到达的位置
   float64 x
   float64 y
   ---
   # 最终结果：机器人运行完毕的最终结果
   bool   success
   string message
   ---
   # 执行中的反馈：机器人当前的位置
   float64 curren_x
   float64 curren_y
   ```

2. 在 CMakeLists.txt 文件中，将下面这些取消注释，并添加相关内容

   ```
   find_package(catkin REQUIRED COMPONENTS 
     actionlib
     actionlib_msgs  # 如果使用 catkin_create_package 生成的 CMakeLists.txt，这一行可能已经添加
   )
   ```

   ```
   add_action_files(
     FILES 
     MoveToGoal.action
   )
   ```

   ```
   generate_messages(
     DEPENDENCIES 
     actionlib_msgs 
     std_msgs
   )
   ```

   ```
   catkin_package(
     CATKIN_DEPENDS actionlib actionlib_msgs
   )
   ```



## 服务端代码

在行为服务端代码中，要引入 `actionlib` 库，还要要从软件包的 msg 中引入尾缀为 Action、Feedback、Result 的消息类型。

使用 `actionlib.SimpleActionServer` 创建一个创建一个服务端，并传入名字、消息类型、处理函数等参数。使用 `start` 方法启动该客户端。

使用 Feedback 和 Result 设置消息的方法与 srv 中类似。

示例代码如下：

```python
import rospy
import actionlib
from package_bootcamp.msg import MoveToGoalAction, MoveToGoalFeedback, MoveToGoalResult

class MoveToGoalService(object):
  feedback = MoveToGoalFeedback()
  result = MoveToGoalResult()
  
  def __init__(self):
    self.server = actionlib.SimpleActionServer(
    	"move_to_goal",
      MoveToGoalAction,
      execute_cb = self.callback,
      auto_start = False
    )
    self.server.start()
    
  def callback(self, goal):
    current_x, current_y = 0.0, 0.0
    rate = rospy.Rate(1)
    while current_x < goal.x and current_y < goal.y:
      current_x += 0.1
      curren_y += 0.1
      self.feedback.current_x = current_x
      self.feedback.current_y = current_y
      rospy.loginfo("Current Postion: %f %f", current_x, current_y)
      self.server.publish_feedback(self.feedback)
      rate.sleep()
      
    self.result.success = True
    self.result.message = "Goal reached!"
    self.server.set_succeeded(self.result)

    
if __name__ == "__main__":
  rospy.init_node("move_to_goal_server")
  actionServer = MoveToGoalService()
  rospy.spin()
```

因为 server 要在多个函数之间使用，所以用 class 的形式比较方便

而服务通信不用，是因为它不借助 server 进行反馈



## 客户端代码

ROS wiki 教程: https://wiki.ros.org/cn/actionlib_tutorials/Tutorials/Writing%20a%20Simple%20Action%20Client%20%28Python%29

在客户端代码中，要引入 `actionlib` 库，还要要从软件包的 msg 中引入尾缀为 Action、Goal 的消息类型。

使用 `actionlib.SimpleActionClient` 创建客户端，并通过相关方法发送数据和等待响应结果。

示例代码如下：

```python
import rospy
import actionlib
from package_bootcamp.msg import MoveToGoalAction, MoveToGoalGoal

def move_to_goal_client():
  # 创建 Action 客户端
  client = actionlib.SimpleActionClient("move_to_goal", MoveToGoalAction)
  
  # 等待服务器启动
  client.wait_for_server()
  
  # 创建目标信息
  goal = MoveToGoalGoal()
  goal.x = 5.0
  goal.y = 5.0
  
  # 发送目标
  client.send_goal(goal)
  
  # 等待结果
  client.wait_for_result()
  
  return client.get_result()
  
if __name__ == "__main__":
  try:
    rospy.init_node("move_to_goal_client")
    result = move_to_goal_client()
    rospy.loginfo("Result: " + result.message)
  except rospy.ROSInterruptException:
    pass
```







# 关于命名

按照模块，就叫一个名字，取突出特征来起一个尽量简洁的名字。

比如负责修改任务列表的模块，就叫 modifier

它的 action 命名为 modifierAction，服务名称为 modifierService 或 modifierActionService，只有他自身节点命名为 modifier









# rosdep 安装依赖项

Reference: 

ROS.org: http://wiki.ros.org/rosdep ｜ https://docs.ros.org/en/independent/api/rosdep/html/overview.html

对于 Ubuntu >= 20.04 ，使用

```shell
$ sudo apt-get install python3-rosdep
$ sudo rosdep init
$ rosdep update
```
