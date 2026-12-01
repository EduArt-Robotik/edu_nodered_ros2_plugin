ARG ROS_DISTRO=jazzy
FROM eduartrobotik/eduart-robot:1.0.2

# Avoid interactuation with installation of some package that needs the locale.
USER root
ENV TZ=Europe/Berlin
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
ENV ROS_DISTRO=jazzy

# Avoids using interactions during building
ENV DEBIAN_FRONTEND=noninteractive

# Use a bash shell so it is possigle to run things like `source` (required for colcon builds)
SHELL ["/bin/bash", "-c"]


# Install Integration Service dependencies
RUN apt-get update \
    && apt-get remove -y \
        nodejs \
        libnode-dev \
        libnode72 \
    && apt-get install -y \
        cmake \
        curl \
        g++ \
        gcc \
        make \
        git \
        libasio-dev \
        libboost-dev \
        libboost-program-options-dev \
        libboost-system-dev \
        libcurl4-openssl-dev \
        libcurlpp-dev \
        libssl-dev \
        libwebsocketpp-dev \
        libyaml-cpp-dev \
        wget \
        python3-colcon-common-extensions \
        python3-vcstool \
    && curl -sL https://deb.nodesource.com/setup_18.x -o nodesource_setup.bash && \
    chmod +x nodesource_setup.bash && \
    bash -c ./nodesource_setup.bash && \
    apt-get install -y \
        nodejs \
        ros-$ROS_DISTRO-turtlesim \
        ros-$ROS_DISTRO-control-msgs \
        ros-$ROS_DISTRO-nav2-msgs \
        ros-$ROS_DISTRO-aruco-opencv-msgs \
        ros-$ROS_DISTRO-zbar-ros-interfaces

# Add custom ROS messages via sources
# Livox ROS2 driver
USER root
RUN apt-get update \
    && apt-get install -y \
        ros-$ROS_DISTRO-pcl-ros

RUN cd /tmp \
    && git clone https://github.com/Livox-SDK/Livox-SDK2.git \
    && cd /tmp/Livox-SDK2/ \
    && sed -i '0,/^#include/ s/^#include.*/&\n#include <cstdint>/' sdk_core/comm/define.h \
    && sed -i '0,/^#include/ s/^#include.*/&\n#include <cstdint>/' sdk_core/logger_handler/file_manager.h \ 
    && mkdir build \
    && cd build/ \
    && cmake .. \
    && make -j$(($(nproc)-1)) \
    && make install

USER $USER
RUN cd /home/$USER/ros/src/ \
    && git clone --branch master https://github.com/Livox-SDK/livox_ros_driver2.git \
    && cd livox_ros_driver2 \
    && cp -r launch_ROS2 launch \
    && cp package_ROS2.xml package.xml \
    && source /opt/ros/$ROS_DISTRO/setup.bash \
    && cd /home/$USER/ros \
    && colcon build --symlink-install --event-handlers console_direct+ --cmake-args -DCMAKE_BUILD_TYPE=Release -DROS_EDITION=ROS2 -DHUMBLE_ROS=humble --packages-select livox_ros_driver2

USER root

# Install Node-RED and node-red-ros2-plugin
RUN source /opt/ros/$ROS_DISTRO/setup.bash \
    && source /home/user/ros/install/setup.bash \
    && npm install -g --unsafe-perm \
        rimraf \
        uuid \
        node-red \
        rclnodejs \
        cron

# Coping and Installing ROS2 Plugin
COPY ./edu_nodered_ros2_plugin /home/user/edu_nodered_ros2_plugin
RUN echo "installing plugins" \
    # instlling dashboad
    && npm install -g node-red-dashboard \
    # Installing
    && cd /home/user/ \
    && npm install -g ./edu_nodered_ros2_plugin

RUN echo "creating storage for flow data" \
    && mkdir -p /data \
    && chmod a+w /data

# Enable overlay execution
WORKDIR /
COPY ./entrypoint.bash .
RUN chmod +x /entrypoint.bash

# CMD [ "node", "/usr/bin/node-red" ]
CMD /usr/bin/node-red
ENTRYPOINT [ "/entrypoint.bash" ]
