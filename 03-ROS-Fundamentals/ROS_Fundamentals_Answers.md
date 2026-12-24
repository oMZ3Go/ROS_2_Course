# **ROS Fundamentals**

**Topics:** ROS, Nodes, Topics, Services, TCP, UDP and DDS

## **Part 1**

*5 questions – 2 marks each*

**Q1.** What is ROS? Why do robotics engineers use it instead of developing everything from scratch?

**Answer:**

ROS (Robot Operating System) is an open-source framework for developing robots. It provides ready-made tools, libraries and communication methods, which save development time.



**Q2.** What is a ROS node? Give three examples of nodes that could exist in a mobile robot.

**Answer:**

A node is a software component that performs a specific task. Examples: camera node, LiDAR node and motor controller node.



**Q3.** What is the difference between a publisher and a subscriber in ROS?

**Answer:**

A publisher sends messages to a topic, while a subscriber receives messages from that topic.



**Q4.** Which communication mechanism is more suitable for each of the following, Topic or Service? Explain why.

* Continuously publishing camera images.  
* Requesting the battery percentage once.  
* Continuously publishing the robot's position.  
* Requesting a robot to reset its configuration.

**Answer:**

- Camera images: Topic, because images are sent continuously.
- Battery percentage: Service, because only one response is needed.
- Robot position: Topic, because the position changes continuously.
- Reset configuration: Service, because it is a specific request that needs a response.



**Q5.** State whether each statement is True or False and correct the false statements.

* A ROS topic can have multiple subscribers.  
* UDP guarantees the delivery of every packet.  
* TCP establishes a connection before transferring data.  
* A ROS node can be both a publisher and a subscriber.  
* ROS services are designed primarily for continuous data streaming.

**Answer:**

1. True.
2. False. UDP does not guarantee packet delivery.
3. True.
4. True.
5. False. Services are mainly used for request-response communication.

## **Part 2**

*5 questions – 3 marks each*

**Q6.** Explain the difference between topic-based communication and service-based communication in terms of:

* Communication model.  
* Response mechanism.  
* Suitable applications.

**Answer:**

| Feature | Topic | Service |
|---|---|---|
| Communication model | Publish/subscribe | Request/response |
| Response mechanism | No direct response required | Server returns a response |
| Applications | Sensor data and position updates | Resetting settings and requesting information |



**Q7.** Compare TCP and UDP by completing the following table.

**Answer:**

| Feature | TCP | UDP |
|---|---|---|
| Connection establishment | Required | Not required |
| Guaranteed delivery under normal connection operation | Yes | No |
| Packet ordering | Ordered byte stream | Not guaranteed |
| Retransmission | Yes | No |
| Communication overhead | Higher | Lower |



**Q8.** A LiDAR sensor generates 20 scans every second. Three different nodes need to receive these scans:

* Localization node.  
* Mapping node.  
* Obstacle detection node.

Draw a ROS communication diagram showing the nodes, topics and direction of data flow.

**Answer:**

![ROS communication diagram][q8-diagram]



**Q9.** What is DDS, and what role does it play in ROS 2? Can two ROS 2 nodes running on different computers communicate with each other? Explain.

**Answer:**

DDS stands for Data Distribution Service. It is a middleware standard used in ROS 2 for discovery, data exchange and QoS. Yes, nodes on different computers can communicate if their network, domain and communication settings are compatible.



**Q10.** A robot sends live camera images over an unreliable wireless network. Some network packets are lost.

* What could happen if TCP is used?  
* What could happen if UDP is used?  
* Which protocol would you prefer if receiving the latest image with minimum delay is your priority? Why?

**Answer:**

- TCP: Lost data is retransmitted, which may delay newer images.
- UDP: Some packets or images may be lost, but newer data can still arrive without waiting for retransmission.
- I would choose UDP because receiving the latest image quickly is more important than receiving every image.

## **Part 3**

*5 questions – 3 marks each*

**Q11.** Consider the following ROS system:

![][image1]

* What happens if the mapping node crashes?  
* What happens if the LiDAR node crashes?  
* Can another subscriber join the `/scan` topic while the system is running?

Justify your answers.

**Answer:**

- If the mapping node crashes, mapping stops, but localization and obstacle detection can still receive scans.
- If the LiDAR node crashes, all three subscribers stop receiving new scans because the publisher is gone.
- Yes. Another node can subscribe to `/scan` during operation if its message type and QoS are compatible.



**Q12.** A robot continuously receives velocity commands from a controller. A network delay causes an old velocity command to arrive after a newer command.

* Why could this be dangerous?  
* How could TCP and UDP behave differently in this situation?  
* Why might guaranteed delivery alone be insufficient for a real-time robotic system?

**Answer:**

- An old command could make the robot move when it should stop, causing a collision.
- TCP delivers data in order on one connection, but retransmission can delay newer commands. UDP can deliver packets out of order or lose them.
- A command must arrive before its deadline to be useful. Guaranteed delivery alone does not guarantee that.



**Q13.** Two ROS 2 robots are connected to the same Wi-Fi network. Each robot runs its own camera, localization and navigation nodes.

* How can nodes on different robots discover each other?  
* What problem could occur if both robots publish different data to the same topic name?  
* How would you organize their communication to avoid this problem?

**Answer:**

- DDS discovery allows nodes to find each other when network and domain settings permit it.
- If the topic names and message types match, subscribers may receive data from both robots.
- I would use separate namespaces, such as `/robot1/camera` and `/robot2/camera`, and do the same for localization and navigation topics.



**Q14.** A student makes the following statements:

> Topics are always asynchronous, services are always synchronous, TCP is always better than UDP, and DDS is another transport protocol like TCP.

Identify and explain the incorrect or oversimplified statements.

**Answer:**

- Topics normally use asynchronous publish/subscribe communication, but this does not mean every publishing operation is non-blocking.
- Services use request/response, but clients can call them synchronously or asynchronously.
- TCP is not always better. UDP can be more suitable for time-sensitive data.
- DDS is middleware, not a transport protocol like TCP. It can use UDP or other transports.



**Q15. System Design Challenge**

You are designing an autonomous delivery robot with the following components:

* Camera  
* LiDAR  
* IMU  
* Localization system  
* Navigation system  
* Motor controller  
* Battery monitoring system  
* Emergency stop system

Without writing any code:

1. Identify the ROS nodes required.  
2. Identify the required topics and services.  
3. Identify the publishers and subscribers.  
4. Draw the complete system communication diagram.  
5. Explain where reliable delivery is important and where low-latency communication is more important.  
6. Explain the role of DDS in the overall system.

**Answer:**

**1. ROS nodes**

Camera, LiDAR, IMU, Localization, Navigation, Motor Controller, Battery Monitor and Emergency Stop.

**2. Topics and 3. Publishers and subscribers**

| Topic | Publisher | Subscriber(s) |
|---|---|---|
| `/camera/image` | Camera | Navigation |
| `/scan` | LiDAR | Localization, Navigation |
| `/imu/data` | IMU | Localization |
| `/pose` | Localization | Navigation |
| `/cmd_vel` | Navigation | Motor Controller |
| `/battery_state` | Battery Monitor | Navigation |
| `/emergency_stop` | Emergency Stop | Motor Controller, Navigation |

Services (example names):

| Service | Client | Server |
|---|---|---|
| `/get_battery` | Navigation | Battery Monitor |
| `/reset_localization` | Navigation | Localization |

**4. Communication diagram**

```text
Camera ------ /camera/image ----------------> Navigation
LiDAR ------- /scan --------+---------------> Navigation
                            +--> Localization
IMU --------- /imu/data -------> Localization
Localization  /pose ------------------------> Navigation
Battery ----- /battery_state ---------------> Navigation
Navigation -- /cmd_vel ---------------------> Motor Controller
Emergency Stop -- /emergency_stop ----------> Motor Controller
                               +------------> Navigation

Service requests and responses:
Navigation <--- /get_battery ---------> Battery Monitor
Navigation <--- /reset_localization --> Localization
```

**5. Reliable delivery and low latency**

Reliable delivery is important for emergency stop status, service requests and battery warnings. Low latency is important for camera images, LiDAR scans, IMU data and velocity commands. Old movement commands should be rejected. A real emergency stop should also have an independent hardware safety circuit.

**6. Role of DDS**

DDS helps the nodes discover each other and exchange messages. QoS settings allow the system to choose reliable or best-effort communication depending on the type of data.

[image1]: Original_Diagram.png
[q8-diagram]: Q8_ROS_Diagram.png
