# Experiment Concept

`data-cockpit` uses the concept of an **Experiment** to automate the execution of experiment plans.

Fundamentally, an Experiment is simply a Java object. However, `data-cockpit` introduces several conventions and abstractions to standardise how experiments are defined and executed.

The framework relies on four core concepts:

- Standard Java constructors for parameter injection
- Annotations to describe constructor parameters
- The `Experiment` interface
- DataPoint generation

---

# Parametrising an Experiment

The primary goal of an Experiment is to execute the same logic multiple times with different parameters.

If an experiment has no parameters, its execution is unique, and automating multiple runs becomes much less useful.

For this reason, `data-cockpit` requires that all experiment parameters are provided during object construction.

As a result, the constructor of an Experiment class becomes a central element of the framework.

A typical experiment constructor looks like this:

```java
MyExperiment(String param1, int param2, StringProcessor param3) {
    this.param1 = param1;
    this.param2 = param2;
    this.param3 = param3;
}
```

In other words:

- constructor parameters define the experiment inputs
- constructor fields store the experiment configuration

---

# Annotating Constructor Parameters

To expose the meaning of constructor parameters, `data-cockpit` provides the `@ParamName` annotation.

This annotation allows the framework to associate metadata with parameters, such as:

- a human-readable name
- a default value
- a range of possible values

Consider the following example:

```java
MyConcatExperiment(
        @ParamName(name="Input string")
        String param1,

        @ParamName(
                name="Number of concatenations",
                default_="2"
        )
        int param2
) {
    this.param1 = param1;
    this.param2 = param2;
}
```

This Experiment simply concatenates a string multiple times.

---

## Important Note About `default_`

The `default_` attribute is always defined as a `String`.

This is intentional because `String` is the most generic serialisable type in Java annotations.

Internally, `data-cockpit` automatically converts the value to the correct type using parsers such as:

```java
Integer.parseInt(...)
```

---

# The `Experiment` Interface

At this point:

- we know how to create Experiments as objects
- we know how to expose their parameters

However, once an Experiment has been instantiated, it still needs to be executed.

This execution model is formalised through the `Experiment` interface:

```java
ch.heiafr.isc.datacockpit.tree.experiment_aut.Experiment
```

In the previous example, the implementation could look like this:

```java
@Override
public void run(
        AbstractResultsManager abstractResultsManager,
        AbstractResultsDisplayer abstractResultsDisplayer
) throws WrongExperimentException {

    String result = param1.repeat(param2);
}
```

In this example, the Experiment simply calls:

```java
String.repeat(...)
```

to concatenate a string multiple times.

---

# DataPoint Generation

Notice that the `run(...)` method receives an instance of:

```java
AbstractResultsManager
```

This object is responsible for collecting the [DataPoints]([[Datapoint concept]]) generated during the Experiment execution.

---

## Example

Suppose that the Experiment produces two measurable outputs:

- the concatenated string itself
- the length of the resulting string

The Experiment can expose these results using a `DataPoint`:

```java
@Override
public void run(
        AbstractResultsManager abstractResultsManager,
        AbstractResultsDisplayer abstractResultsDisplayer
) throws WrongExperimentException {

    String result = param1.repeat(param2);

    DataPoint dp = new DataPoint();

    dp.addProperty("Input string", param1);
    dp.addProperty("Input number of time to concat", param2);

    dp.addResultProperty("Output string", result);
    dp.addResultProperty("Output length", result.length());

    abstractResultsManager.addDataPoint(dp);
}
```

---

# Input-space and Output-space Representation

The generated DataPoint can be interpreted as follows.

## Input-space

| Dimension | Value |
| --- | --- |
| `Input string` | `param1` |
| `Input number of time to concat` | `param2` |

## Output-space

| Dimension | Value |
| --- | --- |
| `Output string` | `result` |
| `Output length` | `result.length()` |

---

# Natural Language Interpretation

The generated DataPoint can be expressed as:

> "When the input string is `param1` and the number of concatenations is `param2`, the resulting output string is `result`, and its length is `result.length()`."