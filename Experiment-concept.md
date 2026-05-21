## Experiment concept

The `data-cockpit` uses the concept of `Experiment` to automate the execution of experiment plans. 

Fundamentally, an experiment is nothing else than a java object. But the data-cockpit uses four concepts to create and interact with such objects:
- the generic java constructor to receive parameters
- annotations to annotate a constructor and its parameters
- the Experiment interface
- datapoints generation

### Parametrising the experiment

The whole point of the datapoint is to run lot of experiments with different parameters. If an experiment has no parameter, its execution is unique and automating executions makes, in theory, little sense.

The data-cockpit mandates that experiment objects receive all their parameters are the object construction. This means that the constructor of an experiment class is crucial. Typically, an experiment class constructor will always ressembles to this:

```java
MyExperiment(String param1, int param2, StringProcessor param3) {
  this.param1 = param1;
  this.param2 = param2;
  this.param3 = param3;
}
```

in other words, we receive parameters and we write them down.

### Annotating constructors

To expose the meaning of a parameter, the data-cockpit define an annotation : `ParamName`. This annotation allows to give a name to a parameter, but also a default value, or range of values.

This is an example of annonated experiment, a one that will simply concat a string multiple times (2 times by default) :


```java
    MyConcatExperiment(
            @ParamName(name="A string") String param1,
            @ParamName(name="A number of time to concat", default_="2") int param2
    ) {
        this.param1 = param1;
        this.param2 = param2;
    }
```

note that the type of "default_" is always a String, because it is the most generic type in Java. The cockpit will use Integer.parseInt() internally to turn it into an int.

### The `ch.heiafr.isc.datacockpit.tree.experiment_aut.Experiment` interface

Ok, so far we know that we can create experiments as objects, and annotate their constructors to better expose their parameters. But once an experiment has been constructed... it must be conducted. The data-cockpit formalise this by introducing the  Experiment interface. 

In our previous example, this translates into this code :

```java
    @Override
    public void run(AbstractResultsManager abstractResultsManager, AbstractResultsDisplayer abstractResultsDisplayer) throws WrongExperimentException {
        String result = param1.repeat(param2);
    }
```

so the experiment is simply to call `String.repeat` on a string, which will concat the string multiple times.

### Datapoints generation concept

Notice that the run method takes two parameters. The first one is a `ch.heiafr.isc.datacockpit.general_libraries.results. AbstractResultsManager` that can collect the [datapoints]([[Datapoint concept]]) that the Experiment will generate.

In our above example, consider that we extract two results from the experiment:
- the contatenated string itself
- the length of the resulting string

this results in the following code :

```java
    @Override
    public void run(AbstractResultsManager abstractResultsManager, AbstractResultsDisplayer abstractResultsDisplayer) throws WrongExperimentException {
        String result = param1.repeat(param2);
        
        DataPoint dp = new DataPoint();
        dp.addProperty("Input string", param1);
        dp.addProperty("Input number of time to concat", param2);
        dp.addResultProperty("Output string", result);
        dp.addResultProperty("Output length", result.length());
        abstractResultsManager.addDataPoint(dp);
    }
```



