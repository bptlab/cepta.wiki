# Introduction
In the following we want to give a short overview on how we want to use TestNG in this project.
A first look on how TestNG works is given in the wiki page "TestNG Framework". Please make sure you understand the concepts shown there.

# How to test on DataStreams

## Attention
Don't forget to add your test classes to the classes tag in your testng.xml so they are run when you call `mvn test`.

## Set up Environment
To test operations on data streams we need an ExecutionEnvironment that is accessible in every test. We will put that in a _testSetUp()_ method.
```
@BeforeClass(groups = "setUp-global")
public void testSetUp() {
  env = StreamExecutionEnvironment.createLocalEnvironment();

  // set Parallelism to 1 so make sure the test data is transfered in the right order
  env.setParallelism(1);
}
```
The Parallelism has to be set to 1, because you can not be sure about the order of the streamed elements otherwise.

## Create DataStream
To create a data stream with elements of a given _Type_ you can use the following method.
```
DataStream<Type> stream = env.fromElements(el1, el2, el3,...);
```
See more details and other methods like _fromElements()_ or _fromCollection()_ at https://ci.apache.org/projects/flink/flink-docs-stable/api/java/org/apache/flink/streaming/api/environment/StreamExecutionEnvironment.html#fromElements-OUT...-

## Operate on the stream
Now you can operate away on the DataStream with whatever you want to test. If you want you can store it in an extra stream. Otherwise continue with the next step and use the resulting stream of your operations.

## Get data from stream to collection
To test wether our Stream has what we want, its elements will be collected. This happens through putting everything in an Iterator so we can iterate over the elements later and put them into an _ArrayList_ (or other _Collection_).
```
ArrayList testOutputList = new ArrayList<>();

Iterator<String> testOutputIterator = DataStreamUtils.collect(ClassOfOperation.operation(stream)); 

while (testOutputIterator.hasNext()) {
  testOutputList.add(testOutputIterator.next());
}
```
## Compare with expected output
To compare your test output with the expected result just put the expected elements in a _Collection_. Then you have to compare them.
```
Assert.assertTrue(CollectionUtils.isEqualCollection(expectedCollection, testOutputList));
```
_CollectionUtils.isEqualCollection()_ considers the elements and their cardinality in the collections.


# Conventions
## What to test
### Don't test:
- Flink Api
- Kafka
- the Database
- JDBC (the database connector)

But make sure it works nonetheless. For example by testing it manually.

You will probably notice when some of this does not work.

### Do test:
- your own methods implementent in Flink/Java
- Patterns, Filter, ...you wrote/configured yourself

## Components
Put tests in classes depending on what they test (e.g. PatternTests). The class should consist of a noun followed by "Tests".

Test methods should be named "test" followed by what it tests. E.g. "testRisingSeaLevels".

You can and should group tests logically together, so that one can choose by group which functionality should be tested. Name the groups so that it is easy to determine what component is tested by the tests in this group.

If a specific setUp method is needed for a group include it in that. If it is a set up for the whole class, put it in the group "setUp-global".


