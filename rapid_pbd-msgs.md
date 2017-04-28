```
Program
  string name
  Step[] sequence
  
Step
  Action[] actions

Action
  string type = ['actuate gripper', 'move to joint goal', 'move to cartesian goal', 'detect tabletop objects', 'find custom landmarks', 'detect tags']
  string actuator_group = 'right_arm', 'torso', 'left_gripper', 'head'
  
  # Goal configurations
  gripper_command
  joint_trajectory # To send a joint goal, either specify a full trajectory or just endpoints
  Pose ee_pose
  Landmark landmark # The landmark with which to parameterize the ee_pose
  custom landmark name # Which custom landmark to find

  # Trajectory configurations
  control type = 'default position', 'high speed', 'high precision', 'guarded'
  
Landmark
  string type = ['AR tag', 'tabletop box', 'custom landmark']
  string custom_landmark_name
  string tag_id
  Vector3 box_dims
```