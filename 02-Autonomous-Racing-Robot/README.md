# Autonomous Racing Robot Challenge

## Selected algorithm

I chose a modified Follow the Gap (FTG) algorithm with footprint-aware path checking and adaptive speed control. It uses the current 2D LiDAR scan to find open directions, checks possible curved paths and selects a safe steering command. The target speed is 5 m/s, but the robot slows down when the available space or turning radius does not allow this speed safely.

The controller is reactive. It does not use SLAM, Nav2, a stored map, waypoints, GPS or global position.

## Research questions

1. **How can a robot distinguish between occupied and free space using LiDAR?**  
   A valid laser return represents a detected surface. The space between the sensor and that return is observed as free along the beam. Space behind the return is unknown. Adjacent beams can approximate a local free-space region, but invalid readings and large gaps between beams must not be treated as free.

2. **How can the robot determine which direction is safest?**  
   It identifies open gaps in the scan, then evaluates possible forward paths. A suitable path must have enough clearance for the whole robot and enough distance for braking. Among safe paths, the controller prefers forward progress and smooth steering toward an open gap.

3. **Is driving toward the farthest detected point always safe?**  
   No. The farthest beam may pass close to a wall or through an opening narrower than the robot. It also does not describe the curved path the robot will actually follow. Clearance and the swept footprint must be checked before steering toward a point.

4. **How can the robot consider its own physical width?**  
   The robot is approximated by a circle enclosing its footprint, with an additional safety margin. A path is rejected if the circle would cross a wall or enter unobserved space. For a rectangular robot of width W and length L, centered at the control point, the radius is R = sqrt((W/2)^2 + (L/2)^2) + margin.

5. **How should the robot adjust its velocity when approaching a sharp turn?**  
   It should slow down before entering the turn. The speed is limited by the distance available for stopping, path curvature and the robot's motion limits. On a clear straight section it can accelerate toward 5 m/s again.

6. **How can the robot navigate an unknown environment without building a map?**  
   It uses reactive local navigation. Free space is calculated in the robot's local frame from each scan and discarded when a new scan arrives. The track walls guide the robot without requiring global coordinates or a destination.

7. **How does the robot continuously update its decisions while moving?**  
   A ROS 2 node subscribes to the LiDAR topic. Every new scan triggers the processing, gap detection, path selection and speed calculation again. A separate watchdog requests a stop if scans stop arriving or become unusable.

## Implementation

### 1. ROS 2 interface

| Item | Interface |
| --- | --- |
| Input | `/scan` (`sensor_msgs/msg/LaserScan`) |
| Controller | `racing_controller` node |
| Output | `/cmd_vel` (`geometry_msgs/msg/Twist`), assuming a compatible velocity-controlled robot |
| Simulator | Gazebo with the robot's LiDAR and drive interfaces connected to ROS 2 |

The actual topic names and message types must match the robot model. For an Ackermann robot, a compatible steering interface is needed instead (see step 5). A fixed sensor-to-robot transform is allowed; it does not provide global position. This design assumes a centered, aligned LiDAR with enough field of view to observe the swept footprint, preferably 360 degrees.

### 2. Process the LiDAR scan

For each beam i, calculate its angle and Cartesian position:

```text
theta_i = angle_min + i * angle_increment
x_i = range_i * cos(theta_i)
y_i = range_i * sin(theta_i)
```

Keep finite returns within the sensor's valid range. NaN, missing readings and invalid values are unknown, not open space. A positive infinite reading may represent no return up to range_max only if the LiDAR driver documents that meaning. Otherwise treat it as unknown. Do not remove close valid returns through smoothing.

Approximate observed free space with sectors between neighboring valid beams, shortening the sector boundary to the smaller usable range and subtracting a measurement margin. Do not bridge unknown sectors or large angular gaps. The region is temporary and is rebuilt from the next scan. This approximation assumes continuous walls resolvable by the LiDAR; discretization and scan motion errors must be covered by the safety margin.

### 3. Find gaps and check paths

- Use a forward sector (for example, -90 to +90 degrees) to identify consecutive open beams. An initial gap threshold can be 1 m and should be tuned to the robot and track. Test the clearance for the robot radius R, not just the beam distance.
- Use the center of the widest usable gap as a preferred direction. If no gap meets the threshold, still check short curved paths; a turn may be possible even when a straight ray is blocked.
- Sample feasible path curvatures k, including zero and left/right turns. The curvature limits and rate of change must match the drive system. A constant-curvature path at traveled distance s is:

```text
k = 0:  x(s) = s,             y(s) = 0
k != 0: x(s) = sin(k*s)/k,    y(s) = (1 - cos(k*s))/k
```

- Check the circular footprint along each path at small distance intervals. The swept area must stay in the current observed free space, except for the known currently occupied robot footprint. Unknown space is not accepted. Use sufficiently fine sampling and an extra sampling margin (at least half the distance step for a circular footprint) to avoid skipping a collision. Check the transition from the previous steering command as well, or restrict steering changes to a validated tracking tolerance.
- Record s_free, the verified collision-free distance along each path. Stop the check at the first unsafe sample and use the last verified distance. Reject paths that cannot accommodate braking from the current conservative speed bound.
- Calculate a safe speed for each remaining path using step 4. Prefer paths that allow faster forward travel, point toward the selected gap and require less steering change. For example, rank with normalized terms: 0.45 * safe_speed/5 + 0.30 * min(s_free/H, 1) + 0.15 * alignment + 0.10 * smoothness. H is the checked horizon; alignment and smoothness are in [0,1] and decrease with heading error and curvature change, respectively. If no gap is available, use the forward direction as the preference. A high score never overrides a failed safety check.

### 4. Adaptive speed control

The speed limit must account for control delay, braking distance and turns.

```text
D = max(0, s_free - longitudinal_buffer)
stopping_distance = v*tau + v^2/(2*a_brake)
v_brake = max(0, sqrt((a_brake*tau)^2 + 2*a_brake*D) - a_brake*tau)
v_turn = sqrt(a_lat_max / abs(k))         # infinite for k = 0
v_safe = min(5.0, v_brake, v_turn, drive_speed_limit)
```

Here tau is a conservative total sensing/control/actuation delay, a_brake is a tested achievable deceleration, and a_lat_max is the allowed lateral acceleration. Apply any additional drive limits, such as maximum angular velocity. If a candidate cannot safely handle the current motion while braking or turning, reject it. Limit acceleration and steering changes; never smooth a stop command into an unsafe delayed response.

The navigation node uses no odometry or ground truth. Its current speed bound is maintained from previous commands and conservative assumptions about the simulated drive response. The speed and steering response, delay and braking capability must be validated for the robot model; commanded speed alone is not a guaranteed measurement of actual speed. If no safe bound is available, do not enable high-speed mode.

Example: with tau = 0.15 s and a_brake = 3 m/s², stopping from 5 m/s requires about 4.92 m of verified travel distance, before an additional longitudinal buffer. These values are examples, not measured robot parameters.

### 5. Publish the steering and speed

For a compatible differential-drive or unicycle controller:

```text
cmd.linear.x = v
cmd.angular.z = v * k
```

For an Ackermann drive with wheelbase B, the equivalent steering angle is `atan(B*k)`. Publish the speed and steering angle through the actual vehicle interface and respect the steering angle and steering rate limits.

If no safe path exists, request a stop. A differential-drive robot may perform a slow turn in place only after it has stopped and the full rotation footprint is verified free. An Ackermann robot cannot turn in place; a recovery maneuver would need to be separately validated. If recovery is not safe, remain stopped.

### 6. Control loop

```text
Start stopped and initialize scan subscriber and command publisher.
For each new scan:
    If scan is stale or unusable:
        publish stop; continue
    Build temporary observed free-space region
    Find preferred gap direction
    Generate feasible curved paths
    Check swept footprint, steering transition and braking clearance
    Calculate safe speeds and score the feasible paths
    If no safe path exists:
        publish stop (recover only if verified safe)
    Else:
        select highest-scoring path
        apply acceleration and drive limits without violating safety
        publish speed and steering
    Wait for next scan
Watchdog: publish stop independently if scan updates time out.
```

![Decision-making flowchart](flowchart.png)

## Gazebo validation

The document does not provide a robot model, LiDAR configuration, drive limits or track world file. The parameters must be set using the actual simulation. Start at low speed, tune clearance and braking limits, then increase the maximum allowed speed toward 5 m/s.

| Test | Expected behavior |
| --- | --- |
| Straight section | Accelerate toward 5 m/s when enough space is verified |
| Smooth and sharp turns | Select a safe curved path and reduce speed before entering |
| Different track widths | Maintain footprint clearance without a fixed wall distance |
| Different starting positions and track layouts | Navigate using scans only, with feasible initial poses |
| Missing or invalid scans | Stop through the watchdog or scan validation |
| Multiple consecutive laps | No wall collisions or human intervention during the test |

Lap counting and collision checks can be performed externally for evaluation, without feeding simulator position into the navigation node. The target of multiple laps and 5 m/s is not yet a measured result. A reactive controller cannot guarantee progress on every unknown layout or every initial orientation; sufficient visibility, track clearance, braking and steering capability are required.

## References

- F1TENTH Coursekit, [Lab 4 - Follow the Gap](https://f1tenth-coursekit.readthedocs.io/en/stable/assignments/labs/lab4.html).
- ROS 2, [LaserScan message definition](https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/LaserScan.msg).
- Fox, Burgard and Thrun, [The Dynamic Window Approach to Collision Avoidance](https://publications.ri.cmu.edu/the-dynamic-window-approach-to-collision-avoidance). Used for the braking-admissibility principle, not as a full DWA implementation.
