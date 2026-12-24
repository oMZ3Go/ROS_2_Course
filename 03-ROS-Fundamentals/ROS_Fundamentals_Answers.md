# **ROS Fundamentals**

**Topics:** ROS, Nodes, Topics, Services, TCP, UDP and DDS

## **Part 1&nbsp;**

*5 questions – 2 marks each*

**Q1.** What is ROS? Why do robotics engineers use it instead of developing everything from scratch?

ROS robot operating system is an open source framework for developers engineers they use it because it provides ready made libraries that also can make communication between different parts of a robot easier so they do not have to build everything from scratch

**Q2.** What is a ROS node? Give three examples of nodes that could exist in a mobile robot.

A node is a software component that performs a specific task that was programed by a developer for example a camera node a Lidar node and a motor controller node

**Q3.** What is the difference between a publisher and a subscriber in ROS?

A publisher sends messages to a topic and a subscriber receives messages from topic

**Q4.** Which communication mechanism is more suitable for each of the following, Topic or Service? Explain why.

* Continuously publishing camera images.  
* Requesting the battery percentage once.  
* Continuously publishing the robot's position.  
* Requesting a robot to reset its configuration.

-Camera images - topic because images are sent always
-Battery percentage - service because we need to request it only for one time
-Robot position - topic because the position always changing
-Reset configuration - service because it is a specific request and need a response

**Q5.** State whether each statement is True or False and correct the false statements.

* A ROS topic can have multiple subscribers.  
* UDP guarantees the delivery of every packet.  
* TCP establishes a connection before transferring data.  
* A ROS node can be both a publisher and a subscriber.  
* ROS services are designed primarily for continuous data streaming.

-True
-False - UDP doesn't guarantee packet delivery fully
-True
-True
-False - services are mainly used for request and response

## **Part 2&nbsp;**

*5 questions – 3 marks each*

**Q6.** Explain the difference between topic-based communication and service-based communication in terms of:

* Communication model.  
* Response mechanism.  
* Suitable applications.

-Communication model: topic - publish and subscribe , service - request and response
-Response mechanism: topic - no response , service - server sends a response to a client
-Applications: topic - sensor data and position update , service - resetting settings or need information

**Q7.** Compare TCP and UDP by completing the following table.

| Feature | TCP | UDP |
| :---- | :---- | :---- |
| Connection establishment | needed | not needed |
| Guaranteed delivery under normal connection operation | true | false |
| Packet ordering | in the sent order | no guaranteed order |
| Retransmission | true | false |
| Communication overhead | higher | lower |

**Q8.** A LiDAR sensor generates 20 scans every second. Three different nodes need to receive these scans:

* Localization node.  
* Mapping node.  
* Obstacle detection node.

Draw a ROS communication diagram showing the nodes, topics and direction of data flow.

```mermaid
flowchart TD
  L[LiDAR node] -->|20 scans/sec| S([/scan])
  S --> A[Localization node]
  S --> B[Mapping node]
  S --> C[Obstacle detection node]
```

**Q9.** What is DDS, and what role does it play in ROS 2? Can two ROS 2 nodes running on different computers communicate with each other? Explain.

DDS data distribution service it is the middleware used by ROS 2 systems to find nodes exchange data 
yes two nodes on different computers can communicate if their network discovery is allowed and they have suitable domain and communication settings

**Q10.** A robot sends live camera images over an unreliable wireless network. Some network packets are lost.

* What could happen if TCP is used?  
* What could happen if UDP is used?  
* Which protocol would you prefer if receiving the latest image with minimum delay is your priority? Why?

-TCP - if it lose data it sends them again newer images are delayed
-UDP - if some packets or images are lost it doesn't send them again newer data can still arrive without delay
-I would choose UDP because for a live camera the latest image is more useful than a delayed image

## **Part 3**

*5 questions – 3 marks each*

**Q11.** Consider the following ROS system:

![Original diagram](Original_Diagram.png)

* What happens if the mapping node crashes?  
* What happens if the LiDAR node crashes?  
* Can another subscriber join the `/scan` topic while the system is running?

Justify your answers.

-if the mapping node stops only mapping is effected localization and obstacle detection still work
-if the Lidar node stops all three subscribers stop receiving new data because Lidar is the publisher so they stop working
-yes another subscriber can subscribe while the system is on as long as it uses the same name of the topic and a compatible message type

**Q12.** A robot continuously receives velocity commands from a controller. A network delay causes an old velocity command to arrive after a newer command.

* Why could this be dangerous?  
* How could TCP and UDP behave differently in this situation?  
* Why might guaranteed delivery alone be insufficient for a real-time robotic system?

-an older velocity command could make the robot move further after it stopped and that can cause a crash
-TCP delivers data in the sent order on one connection but resend commands can delay the newer ones
UDP can lose packets or deliver them in the wrong order
-in a real time system a command has to arrive on specific time to be useful guaranteed delivery doesn't guarantee that so the robot should reject the old commands

**Q13.** Two ROS 2 robots are connected to the same Wi-Fi network. Each robot runs its own camera, localization and navigation nodes.

* How can nodes on different robots discover each other?  
* What problem could occur if both robots publish different data to the same topic name?  
* How would you organize their communication to avoid this problem?

-DDS discovery allows nodes to find each other if they have the same ROS domain and the network allows it
-if both robots publish on the same topic with the exact same message type the subscribers receive mixed data from both
-I would use separate namespaces like /robot1/camera and /robot2/camera and do the same for localization and navigation


**Q14.** A student makes the following statements:

> Topics are always asynchronous, services are always synchronous, TCP is always better than UDP, and DDS is another transport protocol like TCP.

Identify and explain the incorrect or oversimplified statements.

-topics usually send messages in the background without waiting though sending can still pause your code for a short time
-services use request and response but the client can call them synchronously or asynchronously
-TCP is not always better 
UDP can be more suitable for type of data that needs to arrive fast
-DDS is middleware and not a transport protocol like TCP it can use UDP or other transports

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

-nodes needed:
Camera - Lidar - IMU - Localization - Navigation - Motor Controller - Battery Monitor - Emergency Stop

-topics - services - publishers - subscribers needed:
/camera/image - Camera - Navigation
/scan - Lidar - Localization -Navigation
/imu/data - IMU - Localization
/pose - Localization - Navigation
/cmd_vel - Navigation - Motor Controller
/battery_state - Battery Monitor - Navigation
/emergency_stop - Emergency Stop - Motor Controller - Navigation

-services:

/get_battery - Navigation client - Battery Monitor server

/reset_localization - Navigation client - Localization server

```mermaid
flowchart TD
  C[Camera] --> CI([/camera/image]) --> N[Navigation]
  L[LiDAR] --> S([/scan])
  I[IMU] --> IM([/imu/data]) --> P[Localization]
  S --> P
  S --> N
  P --> PO([/pose]) --> N
  B[Battery monitor] --> BS([/battery_state]) --> N
  E[Emergency stop] --> ES([/emergency_stop])
  ES --> N
  ES --> M[Motor controller]
  N --> V([/cmd_vel]) --> M
  N <-.->|/get_battery| B
  N <-.->|/reset_localization| P
  classDef topic fill:#e0f2fe,stroke:#64748b,color:#172334
  class CI,S,IM,PO,BS,ES,V topic
```

Solid arrows show topic data flow and dashed arrows show service requests and responses.

-reliable delivery and low latency:
reliable delivery is important for emergency stop status service requests and battery warnings a stop message needs to get there fast too low latency is more important for camera images Lidar scans and IMU data because new sensor readings keep coming
-velocity commands should arrive fast and old commands should be rejected if no new commands arrive the motor controller should stop the robot an actual emergency stop also needs a specific hardware safety circuit
-DDS helps the nodes discover each other and exchange messages using QoS we can choose reliable or best-effort communication based on the type of data

&nbsp;
