### Creating streams

**With collections**<br/>
[Lists](http://docs.oracle.com/javase/8/docs/api/java/util/Set.html) and [Sets](http://docs.oracle.com/javase/8/docs/api/java/util/Set.html)
have new methods: [stream()](http://docs.oracle.com/javase/8/docs/api/java/util/Collection.html#stream--) and [parallelStream()](http://docs.oracle.com/javase/8/docs/api/java/util/Collection.html#parallelStream--)

`
Arrays.asList("x1", "x2", "x3").stream().findFirst().ifPresent(System.out::println);  // x1
`

**No collection**<br/>
Create a stream without a collection with [Stream.of()](http://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#of-T...-)

`
Stream.of("x1", "x2", "x3").findFirst().ifPresent(System.out::println);  // x1
`

### Different types of streams
* Object streams  
* Primitive streams  
    * IntStream  
    * LongStream  
    * DoubleStream  
 
Primitive streams support aggregate operations [sum()](http://docs.oracle.com/javase/8/docs/api/java/util/stream/IntStream.html#sum--) and [average()](http://docs.oracle.com/javase/8/docs/api/java/util/stream/IntStream.html#average--).

IntStream example (replace for-loop)  
`
IntStream.range(1, 4).forEach(System.out::println);
`