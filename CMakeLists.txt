set(CMAKE_CXX_STANDARD 14)
cmake_minimum_required(VERSION 3.5)
project(skeletonmsgs_nu)

# find_package(catkin REQUIRED COMPONENTS
#   geometry_msgs
#   message_generation
#   std_msgs
#   )

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)

find_package(geometry_msgs REQUIRED)
# find_package(message_generation REQUIRED)
find_package(std_msgs REQUIRED)

rosidl_generate_interfaces(
  ${PROJECT_NAME}
  "msg/Skeleton.msg"
  "msg/SkeletonJoint.msg"
  "msg/Skeletons.msg"
  DEPENDENCIES std_msgs
  DEPENDENCIES geometry_msgs
)

# add_message_files(FILES
#   Skeleton.msg
#   SkeletonJoint.msg
#   Skeletons.msg
#   )

# generate_messages(
#   DEPENDENCIES
#   geometry_msgs
#   std_msgs
#   )

# catkin_package(CATKIN_DEPENDS
#   geometry_msgs
#   message_runtime
#   std_msgs
#   )
ament_export_dependencies(rosidl_default_runtime)
ament_package()