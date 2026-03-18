# Manual Checkpoint & Restore

This example demonstrates the basic use of CRaC: running the [application](../apps/quarkus-getting-started/) locally, preparing the checkpoint image and restore from that.

<!-- FIXME: Uncomment after April 2026 release, and remove the -XX:CRaCEngine=warp >
<!-- Azul Zulu uses the [Warp Engine](https://foojay.io/today/warp-the-new-crac-engine/) as the default CRaC Engine, avoiding the need for extra permissions. -->

1. Build the application

```sh
mvn -f apps/quarkus-getting-started package
```

2. Start the application, configuring JDK to use `/tmp/cr` for a future checkpoint

```sh
$JAVA_HOME/bin/java -XX:CRaCCheckpointTo=/tmp/cr -XX:CRaCEngine=warp -Dquarkus.package.jar.crac.enabled=true -jar apps/quarkus-getting-started/target/quarkus-app/quarkus-run.jar
```

Wait until the application fully boots, logging message similar to
```
getting-started 1.0.0-SNAPSHOT on JVM (powered by Quarkus 3.31.4) started in X.YYYs
```

3. Warm up the instance
Open another terminal and execute a workload on the instance

```sh
siege -c 1 -r 10000 -b http://localhost:8080/hello
```

4. Execute the checkpoint

```sh
$JAVA_HOME/bin/jcmd quarkus-getting-started JDK.checkpoint
```

The application process is terminated now, and `/tmp/cr` contains the checkpoint image.

5. Restore the application

```sh
$JAVA_HOME/bin/java -XX:CRaCRestoreFrom=/tmp/cr -XX:CRaCEngine=warp
```

6. From another terminal, test that the application works as expected

```sh
curl http://localhost:8080/hello
```
