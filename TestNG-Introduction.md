# WARNING: We no longer use testNG, see jUnit which is very similiar

# Introduction
In the following we want to give a short overview on how we want to use TestNG in this project.
A first look on how TestNG works is given in the wiki page ["TestNG-Framework"](https://github.com/bptlab/cepta/wiki/TestNG-Framework). Please make sure you understand the concepts shown there.

# How to test on DataStreams

## Attention
Don't forget to add your test classes to the classes tag in your testng.xml so they are run when you call `mvn test`.

Sometimes travis could have problems with your test groups - we couldn't figure out yet why. So when your test on travis fail, consider this fact.

## Set up Environment / Mock Data
To test operations on data streams we need some data we can test with. TestNG comes with the feature of DataProviders, which can be used to test methods with different data sets.

As always in flink we need an ExecutionEnvironment to create our DataStreams. After this, we can set up multiple different data sets, which will be all passed to our test separately. The test runs with each data set alone. So when we specify three data sets our test will run three times. 

In our case a dataset is one DataStream. Note that each element of the DataStream is in our context an event.

```

public class DataProviderWindSpeedDataStream {
  @DataProvider(name = "data-provider")
  public static Object[][] dataProviderMethod()
  {
    StreamExecutionEnvironment env;
    env = StreamExecutionEnvironment.createLocalEnvironment();
    // set Parallelism to 1 so make sure the test data is transfered in the right order
    env.setParallelism(1);
    DataStream<Integer> windspeed1 = env.fromElements(5,4,4);
    DataStream<Integer> windspeed2 = env.fromElements( 1,2,3,4,5,4,3,2,1);
    DataStream<Integer> windspeed3 = env.fromElements( 1, 4,4,5,1);
    return new Object[][] { { windspeed1 }, { windspeed2 }, {windspeed3} };
  }
}

```
Parallelism has to be set to 1 because you can not be sure about the order of the streamed elements otherwise.
With parallelism set to 1, you can be sure your events will get to your function in the order you declared your data stream. If parallelism is larger than one, the events are distributed at a non-deterministic order and you can't be sure which event will occur first. 

Note that DataProviders always return Object[][] - for more information see: https://howtodoinjava.com/testng/testng-dataprovider/

You can cast it's elements to DataStreams in the test with `(DataStream<T>)element`
### Multiple DataStreams in one test
To use multiple data streams in one test you can simply add a data provider that returns those streams.

For Example:
`return new Object[][] { {stream1, stream2} };`

To use those streams in the test you accept an `Object[]` as input and access the stream via their index.
E.g. 
```
public void testStuff(Object[] input) throws Exception {
  DataStream<T> data = (DataStream<T>) input[0];
  ...
}
```

## Create DataStream
To create a data stream with elements of a given _Type_ you can use the following method.
```
DataStream<Type> stream = env.fromElements(el1, el2, el3,...);
```
See more details and other methods like _fromElements()_ or _fromCollection()_ at https://ci.apache.org/projects/flink/flink-docs-stable/api/java/org/apache/flink/streaming/api/environment/StreamExecutionEnvironment.html#fromElements-OUT...-

## Let your test use the DataProvider

With your DataProvider ready to go, you need to connect your test with your DataProvider. 

```
public class DetectAgentTests {
  // tests our custom filter agent, which filters all integers larger than 3
  @Test(dataProvider = "data-provider", dataProviderClass = DataProviderWindSpeedDataStream.class)
  public void testStormFilter(DataStream<Integer> windspeed) throws IOException {
  [...]
}
```

After the @Test annotation, you specify the name of the provider and the DataProvider class. 
You can now give your test a parameter, which represents the data the DataProvider sends. 

## Operate on the stream
Now you can operate away on the DataStream with whatever you want to test. If you want you can store it in an extra stream. Otherwise, continue with the next step and use the resulting stream of your operations.

## Get data from stream to collection
To test whether our Stream has what we want, its elements will be collected. This happens through putting everything in an Iterator so we can iterate over the elements later and put them into an _ArrayList_ (or other _Collection_).
```
ArrayList<Integer> testOutputList = new ArrayList<>();

Iterator<Integer> testOutputIterator = DataStreamUtils.collect(StreamingJob.stormFilter(windspeed));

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
- your own methods implemented in Flink/Java
- Patterns, Filter, ...you wrote/configured yourself

## Components
Put tests in classes depending on what they test (e.g. DetectAgentTests). The class should consist of a noun followed by "Tests".

Test methods should be named "test" followed by what it tests. E.g. "testStormFilter".

You can and should group tests logically together so that one can choose by group which functionality should be tested. Name the groups so that it is easy to determine what component is tested by the tests in this group.

An example how to group test would be like this: 

```
@Test(groups = {"include-test-wind"})
  public void testStormFilter() {
  }
```

You can combine these parameters with others like the DataProvider. 

```
@Test(
      groups = {"include-test-wind"},
      dataProvider = "data-provider",
      dataProviderClass = DataProviderWindSpeedDataStream.class)
  public void testStormFilter(DataStream<Integer> windspeed) throws IOException {
  }
```

If a specific setUp method is needed for a group include it in that. If it is a set up for the whole class, put it in the group "setUp-global".

When creating a DataProvider for your test, the DataProvider class should start with "DataProvider" followed by what exact data this DataProvider is providing. E.g. "DataProviderSingleRisingDataStream"

Also consider using existing DataProvider, when they exist to reduce duplicate code. 

