## Collect and visualise datapoints

The simplest usage of the data cockpit is to use it as in-memory data-lake to collect [Data-Points](Datapoint-concept.md) and later visualise them.

This can be done very easily by

1) Creating an datapoint collector (a default implementation is provided : the SmartDataPointCollector)
2) Adding datapoint to this manager
3) Creating a DefaultResultDisplayingGUI
4) Asking this GUI to display the results stored in the collector.

Example code : 

```code
    public static void main(String[] args) {

        SmartDataPointCollector collector = new SmartDataPointCollector();

        DataPoint dp = new DataPoint();
        dp.addProperty("x", 2);
        dp.addResultProperty("y", 4);
        collector.addDataPoint(dp);

        DataPoint dp2 = new DataPoint();
        dp2.addProperty("x", 3);
        dp2.addResultProperty("y", 9);
        collector.addDataPoint(dp2);

        DefaultResultDisplayingGUI resultDisplayingGUI = new DefaultResultDisplayingGUI();

        resultDisplayingGUI.displayResults(collector);

    }
```

This code, if executed, will result in this graphical interface popping-up 

![Initial GUI](assets/usage1/usage1_viz_example1.png)

To have the two datapoint visualised, the property "x" should be assigned to the x axis, and the colour should be defined as CONSTANT as shown below. This will plot y as a function of y 

![Initial GUI](assets/usage1/usage1_viz_example2.png)

## Understand the underlying concepts and architecture

Refer to this page : [[Usage 1: as a data‐lake and visualiser]] for a more formal documentation with __UML diagrams__