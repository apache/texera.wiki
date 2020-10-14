## Developer's guide to implement an operator in Texera

In this wiki page, we'll explain the basic concepts in Texera and use examples to show how to implement an operator.

### Basic concepts:

A Texera user constructs a workflow using the frontend, which consists of many operators. Each operator take input data from its previous operator(s), does some computation, and outputs the results to the next operator(s). 

Suppose we have the following sample records, each of which has an ID and a tweet.
```
id		tweet
1		"today is a good day"
2		"weather is bad during the day"
```

In Texera, each row is called a `Tuple`, and each column is called a `Field`.

In this dataset, we have 2 columns, namely `id` of the integer type and `tweet` of the string type. This information is called a `Schema`.
A `schema` contains a list of `attributes`, and each `attribute` has an `name` (name of the column) and a `type` (data type of the column)

```scala
// get the value of a field by column name
tuple1.getField("id") // result: 1
tuple1.getField("tweet") // result: "today is a good day"

// get the value by column index
tuple1.get(0) // result: 1
```


```scala
schema = tuple.getSchema()
schema.getAttributes().get(0) // Attribute("id", AttributeType.Integer)
schema.getAttributes().get(1) // Attribute("tweet", AttributeType.String)
```


### Example: Regular Expression (regex) operator

An regular expression operator matches a regular expression (regex) on each input tuple.
For example, if we search the regex "weather" on the "tweet" attribute, then only tuple with id 2 will remain in the output result.
In other words, the regular expression operator is a kind of `filter()` operation in many programming languages.

To implement a regular expression operator, you will first need to write an `OperatorDescriptor`, or `OpDesc` for short.
The following code is part of `RegexOpDesc`.

```scala
class RegexOpDesc extends FilterOpDesc {

  @JsonProperty(value = "attribute", required = true)
  @JsonPropertyDescription("column to search regex on")
  var attribute: String = _

  @JsonProperty(value = "regex", required = true)
  @JsonPropertyDescription("regular expression")
  var regex: String = _
}
```

The regular expression operator needs to take 2 properties from the user, `attribute` (the name of the column to search regex on), and `regex` (the regular expression itself). 

The `@JsonProperty` annotation will let the system know that this property needs to come from user input, and it will automatically generate the corresponding input form in the frontend. 
Inside `@JsonProperty`, `value = "attribute"` indicates the name of this property, and `required = true` will tell the frontend that this property is required from the user. A detailed description of the property can be written inside `@JsonPropertyDescription` annotation.


This operator descriptor also needs to provide information about this operator, including a user friendly name, operator description, the group it belongs to, and number of input/output ports.
```scala
  override def operatorInfo: OperatorInfo =
    OperatorInfo(
      userFriendlyName = "Regular Expression",
      operatorDescription = "Search a regular expression in a string column",
      operatorGroupName = OperatorGroupConstants.SEARCH_GROUP,
      numInputPorts = 1,
      numOutputPorts = 1
    )
```

Finally, the operator descriptor needs to specify the operator executor corresponds to it. An `OperatorExecutor`, or `OpExec` for short, contains the actual implementation of the transformation logic. For the regular expression operator, it corresponds to `RegexOpExec`. It supplies a function that creates the corresponding operator executor `() => new RegexOpExec(this)`. It is wrapped in an `OneToOneOpExecConfig` object, it is one type of operator executor configuration that should be used in most of the cases. 

```scala
  override def operatorExecutor: OneToOneOpExecConfig = {
    new OneToOneOpExecConfig(this.operatorIdentifier, () => new RegexOpExec(this))
  }
```

The implementation of the regular expression operator executor is rather simple. Since this operator is a kind of `filter()` operation, it extends a pre-defined class `FilterOpExec`. It calls `setFilterFunc` to specify the filter function used by this operator: the `matchRegex` function. In `matchRegex`, we first get the string value of a column, and then test if the value matches the regex.

```scala
class RegexOpExec(val opDesc: RegexOpDesc) extends FilterOpExec {
  val pattern: Pattern = Pattern.compile(opDesc.regex)
  this.setFilterFunc(this.matchRegex)

  def matchRegex(tuple: Tuple): Boolean = {
    val tupleValue = tuple.getField(opDesc.attribute).toString
    return pattern.matcher(tupleValue).find
  }
}
```

Finally, this operator needs to be registered to let the system know it exists. In `OperatorDescriptor` class, we need to add a new entry, which specifies its operator descriptor class, and a unique operator name.

```scala
@JsonSubTypes(
  Array(
    new Type(value = classOf[RegexOpDesc], name = "Regex"),
  )
)
abstract class OperatorDescriptor extends Serializable {
}
```

We have gone through the steps to implement a simple regular expression operator. This operator is a type of `filter()` operation. So it's built on top of a set of pre-defined classes, `FilterOpDesc`, `FilterOpExec`, and `FilterOpExecConfig`. 

### Example: Sentiment Analysis operator

A `map()` operation transforms one input tuple to exactly one output tuple. 
Next, we'll briefly explain the `map()` type of operators using the Sentiment Analysis operator as an example.
The sentiment analysis operator uses the Stanford NLP package to analyze the sentiment of a text. 

Given the example dataset above, the output of this operator might look like this:
```
id		tweet					sentiment
1		"today is a good day"			"positive"
2		"weather is bad during the day"		"negative"
```


The following code is the implementaion of `SentimentAnalysisOpDesc` written in Java.

```java
public class SentimentAnalysisOpDesc extends MapOpDesc {

    @JsonProperty(value = "attribute", required = true)
    @JsonPropertyDescription("column to perform sentiment analysis on")
    public String attribute;

    @JsonProperty(value = "result attribute", required = true, defaultValue = "sentiment")
    @JsonPropertyDescription("column name of the sentiment analysis result")
    public String resultAttribute;

    @Override
    public OneToOneOpExecConfig operatorExecutor() {
        return new OneToOneOpExecConfig(operatorIdentifier(), () -> new SentimentAnalysisOpExec(this));
    }

    @Override
    public OperatorInfo operatorInfo() {
        return new OperatorInfo(
                "Sentiment Analysis",
                "analysis the sentiment of a text using machine learning",
                OperatorGroupConstants.ANALYTICS_GROUP(),
                1, 1
        );
    }

    @Override
    public Schema getOutputSchema(Schema[] schemas) {
        if (resultAttribute == null || resultAttribute.trim().isEmpty()) {
            return null;
        }
        return Schema.newBuilder().add(schemas[0]).add(resultAttribute, AttributeType.STRING).build();
    }
}
```

You'll notice that this operator implements a new function, `getOutputSchema`. This is because this operator adds a new column, "sentiment" to the dataset. `getOutputSchema` describes the output schema produced by this operator given an input schema. 

In this implementation, `resultAttribute` is the new column name given by the user (default value is "sentiment"), if the value is empty, we return null to indicate that the output schema cannot be produced. The result schema is all attributes from the input schema, plus a new attribute with type string.
Previously, the regular expression operator does not implement this function because a "filter()" operation does not add or remove any columns. 

The implementation of `SentimentAnalysisOpExec` extends `MapOpExec` and provides a map function. You can check the implementation in the codebase.

### Generic operations
In texera, we have 4 pre-defined operations you can extend your operation on.
  - `filter()`: filters out any input tuple if it doesn't satisfy a condition
  - `map()`: for each input tuple, transforms to exactly one output tuple. 
  - `flatmap()`: for each input tuple, transforms to a list of output tuples. 
  - `aggregate()`: performs an aggregation, such as sum, count, average, etc. 

To implement an operator, you can first check if your operator can be implemented using the 4 pre-defined operations: `filter()`, `map()`, `flatMap()`, and `aggregate()`. You can find these pre-defined operations under `texera/workflow/common/operators`. Your own operator implementation should be in `texera/workflow/operators/youroperator`.

### Low-level OperatorExecutor API
For more complicated operators, they cannot be implemented using these operations, then you need to implement `OperatorExecutor` using the following low-level interface.

```scala
trait IOperatorExecutor {

  def open(): Unit

  def close(): Unit

  def processTuple(tuple: Either[ITuple, InputExhausted], input: Int): Iterator[ITuple]

}
``` 

`open()`, `close()` allows you to initialize and dispose any resources (such as opened files), it will be called once before and after the whole execution by the engine. The important function is `processTuple`, where the processing logic of the operator is implemented. 

`processTuple` takes two parameters: `tuple` and `input`. Since an operator might have multiple inputs, `input: Int` indicates which input operator the current tuple is coming from. `tuple` is either a `Tuple` or an `InputExhausted` signal, indicating all data from an input operator has been exhausted. It returns an `Iterator[Tuple]`, which means zero or more number of output tuples can be produced following this input. `processTuple` will be called every time when a new input tuple arrives, and called once if the input is exhausted per input oeprator. 

