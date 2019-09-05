After running several years, the GC log file size of Kafka maybe becomes very large as blow.
```
-rw-r--r-- 1 root     root    16G Sep  3 14:44 /var/log/kafka/kafkaServer-gc.log
```

This is because of Contrail using Kafka version 0.9.0.1 and even in R5.1 it also uses the same version for Kafka. And there is a bug in this version. Please check the following link. [Kafka default -Xloggc settings should include GC log rotation flags](https://issues.apache.org/jira/browse/KAFKA-3754)


We can modify the \.\/kafka/bin/kafka-run-class.sh file by adding three rotation parameters.
```
# GC options`
GC_FILE_SUFFIX='-gc.log'`
GC_LOG_FILE_NAME=''`
if [ "x$GC_LOG_ENABLED" = "xtrue" ]; then`
  GC_LOG_FILE_NAME=$DAEMON_NAME$GC_FILE_SUFFIX`
  KAFKA_GC_LOG_OPTS="-Xloggc:$LOG_DIR/$GC_LOG_FILE_NAME -verbose:gc -XX:+PrintGCDetails 
                      -XX:+PrintGCDateStamps -XX:+PrintGCTimeStamps
                      -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 -XX:GCLogFileSize=100M" <<<  
fi
``` 

Then we restart the kafka service on each node to get rid of this issue.

 