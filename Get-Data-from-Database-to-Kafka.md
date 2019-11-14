# Introduction
We want to read data from a database table to Kafka. Because we want to see that it works we also build a Consumer which subscribes to Kafka and sends the data to the console.

To make it easier to understand we will use a simple example. The data we use is TrainData which has an id (int) and a name (string).

# Constants
The names are self explaining, so we let them speak ;-)
## Database
```
public interface DatabaseConstants {
    String SERVER = "localhost";

    int PORT = 5432;

    String DATABASE_NAME = "bachelor_projekt";

    String USER = "testuser";

    String PASSWORD = "password";

    String CONNECTOR = "jdbc";

    String DATABASE_SYSTEM = "postgresql";
}
```
## Kafka
```
public interface KafkaConstants {
    String KAFKA_BROKERS = "localhost:9092";

    Integer MESSAGE_COUNT = 1000;

    String CLIENT_ID = "client1";

    String TOPIC_NAME = "test";

    String GROUP_ID_CONFIG = "consumerGroup1";

    Integer MAX_NO_MESSAGE_FOUND_COUNT = 100;

    String OFFSET_RESET_LATEST = "latest";

    String OFFSET_RESET_EARLIER = "earliest";

    Integer MAX_POLL_RECORDS = 1;
}
```

# Database 
We need a database with the database name (same as in DatabaseKonstants). The user specified in DatabaseKonstants should have the necessary rights to perform the needed operations.

# Avro Schema and Code Generation
## Create schema
To create a schema for your data you build a .avsc file named like your data. There you specify the namespace, attributes and so on. You do that in JSON format.
```
{
"namespace": 
"connectors.consumer_producer",
 "type": "record",
 "name": "TrainData",
 "fields": [
    {"name": "id", "type": "int"},
    {"name": "name", "type": "string"}
    ]
}
```
## Generate Java class
With the  avro plugin 
```
<!-- for Avro code generation
generate with mvn clean avro:schema
generated stuff lands in cepta -> src -> target -> generated-sources -> avro -->
<plugin>
	<groupId>org.apache.avro</groupId>
	<artifactId>avro-maven-plugin</artifactId>
	<version>1.8.2</version>
	<executions>
		<execution>
			<phase>generate-sources</phase>
			<goals>
				<goal>schema</goal>
			</goals>
			<configuration>
				<sourceDirectory>${project.basedir}/src/main/avro/</sourceDirectory>
				<outputDirectory>${project.basedir}/src/main/java/</outputDirectory>
			</configuration>
		</execution>
	</executions>
</plugin>
```

### Beware!!! 
If you have attributes with the type String you have to replace charsequence in the data class with String.

# Producer
## Serializer
# Consumer
## Deserializer

# See the Magic