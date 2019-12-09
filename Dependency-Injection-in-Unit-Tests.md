The current unit suite implementation assumes that each unit test creates and destroys the Guice context using the JUnit annotation ```@BeforeClass``` and ```@AfterClass```.
In order to guarantee that the assumption above is still valid, any methods that are invoked inside the unit test should avoid to create a new Guice context and reuse what was provided by the single unit test. 
This means that i.e. ```DefaultDataBusBroker``` cannot be declared static because this condition will force the application to create a new Guice context before the unit test will be executed.

## A practical example
> The unit test suite ```UseCaseSuite``` contains a set of unit tests, for sake of simplicity we defined just two unit tests that both use the dependency injection with Guice to grab a reference to our databus for our copybook analysis process.
 
```java
@RunWith(Suite.class)
@SuiteClasses({
  AnalyzeCopybookCaching.class,
  TestVariableStructureIsBuiltWithCopybooks.class
  //other unit tests

})
public class UseCaseSuite {}
```

Both classes defined a new context in the ```@BeforeClass``` and ```@AfterClass``` because both extends ```ConfigurableTest```:

```java
public class ConfigurableTest {
  @BeforeClass
  public static void setUp() {
    LangServerCtx.getGuiceCtx(new TestModule(), new DatabusModule());
  }

  @AfterClass
  public static void tearDown() {
    LangServerCtx.shutdown();
  }
}
```
Each unit test then required a databus provided by the guice context and "injected" in the unit class.

```java
public class AnalyzeCopybookCaching extends ConfigurableTest {
   private final DefaultDataBusBroker databus =
      LangServerCtx.getInjector().getInstance(DefaultDataBusBroker.class);
   //other stuff...
   AnalyseCopybookTask analyseCopybookTask = AnalyseCopybookTask(...)
   analyseCopybookTask .compute(); //the compute method to test - it also need a databus from the guice context
}
```
The ```compute()``` method ask the databus from the guice context:

```java
public class AnalyseCopybookTas {

  //correct - DATABUS is final but not static!
  private final IDataBusBroker DATABUS = LangServerCtx.getInjector().getInstance(DefaultDataBusBroker.class);

  //WRONG - DON'T DO IT! - DATABUS is final but also static
  //private static final IDataBusBroker DATABUS = LangServerCtx.getInjector().getInstance(DefaultDataBusBroker.class);
  //other stuff...

  
  /**
   * - check if copybook name is already present in cache. If present grab the content from the
   * cache and create a new fetcher event with the content populated without involve the workspace
   * manager. involved - if not present - post scan event on the databus -- workspace manager
   * retrieve the content + create fetcher event on databus - populate the cache with retrived
   * content
   *
   * @return SemanticContext populated for copybooks
   */
  @Override
  public CopybookSemanticContext compute() {
    SemanticContext semanticContext;
    
    //don't declare it as static if the guice context is shared with unit test class 
    DATABUS.subscribe(DataEventType.CBLFETCH_EVENT, this);
    
  }
```
So again, declare ```DATABUS``` static will not guarantee that the Guice context defined in the unit test will be used also by the AnalyseCopybookTask class.


