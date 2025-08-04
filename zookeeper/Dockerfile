# Use a base image with OpenJDK installed
FROM openjdk:11.0.10

# Set environment variables for ZooKeeper
ENV ZOO_HOME=/usr/local/zookeeper
ENV ZOO_DATA_DIR=/var/lib/zookeeper/data
ENV ZOO_DATA_LOG_DIR=/var/lib/zookeeper/log
ENV ZOO_PORT=2181

# Create necessary directories
RUN mkdir -p $ZOO_DATA_DIR $ZOO_DATA_LOG_DIR

# Download and extract ZooKeeper
ARG ZOOKEEPER_VERSION=3.8.4
RUN curl -o /tmp/zookeeper.tar.gz https://dlcdn.apache.org/zookeeper/zookeeper-${ZOOKEEPER_VERSION}/apache-zookeeper-${ZOOKEEPER_VERSION}-bin.tar.gz
RUN tar -xzf /tmp/zookeeper.tar.gz -C /opt
RUN mv /opt/apache-zookeeper-${ZOOKEEPER_VERSION}-bin $ZOO_HOME
RUN rm /tmp/zookeeper.tar.gz

# Configure ZooKeeper
COPY zoo.cfg $ZOO_HOME/conf/zoo.cfg

# Expose the client port
EXPOSE $ZOO_PORT

# Set the entrypoint to run ZooKeeper
WORKDIR $ZOO_HOME
CMD ["bin/zkServer.sh", "start"]