# syntax=docker/dockerfile:1.3-labs
ARG base_image=azul/zulu-openjdk:25-jdk-crac-latest

FROM $base_image AS builder
RUN apt-get update && apt-get install -y maven
COPY apps/gs-spring-boot gs-spring-boot
RUN mvn -f gs-spring-boot package

FROM $base_image AS checkpoint
RUN apt-get update && apt-get install -y siege
COPY --from=builder gs-spring-boot/target/spring-boot-complete-0.0.1-SNAPSHOT.jar /opt/spring-boot.jar
# FIXME: Remove after a release with Warp as the default engine
ENV JDK_JAVA_OPTIONS=-XX:CRaCEngine=warp
RUN <<EOF
#!/bin/sh
set -e -x
mkfifo pipe
java -XX:CRaCCheckpointTo=/var/crac-image -XX:CPUFeatures=generic -jar /opt/spring-boot.jar > pipe 2>&1 &
PID=$!
 # Wait until the application boots
grep -m1 "Started Application in " < pipe
siege -c 1 -r 10000 -b http://localhost:8080
jcmd 0 JDK.checkpoint
wait $PID || true
EOF

FROM $base_image
COPY --from=checkpoint /opt/spring-boot.jar /opt/spring-boot.jar
COPY --from=checkpoint /var/crac-image /var/crac-image
# FIXME: Remove after a release with Warp as the default engine
ENV JDK_JAVA_OPTIONS=-XX:CRaCEngine=warp
ENTRYPOINT [ "java", "-XX:CRaCRestoreFrom=/var/crac-image", "-XX:CRaCEngine=warp" ]
