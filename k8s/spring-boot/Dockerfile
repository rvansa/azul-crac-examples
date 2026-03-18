# syntax=docker/dockerfile:1.3-labs
ARG base_image=azul/zulu-openjdk:25-jdk-crac-latest

FROM $base_image AS builder
RUN apt-get update && apt-get install -y maven
COPY apps/gs-spring-boot gs-spring-boot
RUN mvn -f gs-spring-boot package

FROM $base_image
RUN apt-get update && apt-get install -y ncat
# FIXME: Remove after a release with Warp as the default engine
ENV JDK_JAVA_OPTIONS=-XX:CRaCEngine=warp
ENV CRAC_FILES_DIR=/var/crac/image
COPY --from=builder gs-spring-boot/target/spring-boot-complete-0.0.1-SNAPSHOT.jar /opt/spring-boot.jar

# This script is going to be used in the checkpointing job
COPY <<'EOF' /checkpoint.sh
#!/bin/sh

mkdir -p $CRAC_FILES_DIR
rm $CRAC_FILES_DIR/* || true

# After receiving connection on port 1111 trigger the checkpoint
# (using numeric address to avoid IPv6 problems)
(nc -v -l -p 1111 && jcmd 0 JDK.checkpoint) &

# This can't exec java because the pod would be marked as failed when it exits
# with exit code 137 after checkpoint
java -XX:CRaCCheckpointTo=$CRAC_FILES_DIR -XX:CPUFeatures=generic -jar /opt/spring-boot.jar &
PID=$!
trap "kill $PID" SIGINT SIGTERM
wait $PID || true
EOF

COPY <<'EOF' /restore-or-start.sh
#!/bin/sh

if [ -z "$(ls -A $CRAC_FILES_DIR 2> /dev/null)" ]; then
  echo "No checkpoint found, starting the application normally..."
  exec java -jar /opt/spring-boot.jar
else
  echo "Checkpoint is present, restoring the application..."
  exec java -XX:CRaCRestoreFrom=$CRAC_FILES_DIR
fi
EOF

ENTRYPOINT [ "bash" ]
CMD [ "/restore-or-start.sh" ]