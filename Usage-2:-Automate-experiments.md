## Automate experiments

The second, more advanced usage of the data-cockpit, consists of using it to carry automatically an experiment plan, and to collect the data associated with all these experiments. Read the [[Experiment concept]] page for more conceptual information about experiments.

The code below presents how to automate the evaluation of the function f(x) = x^2 for x = 1,2,..,15

```java
package xxx.yyy;

import ch.heiafr.isc.datacockpit.experiments.entrypoint.ExperimentConfigurationCockpit;
import ch.heiafr.isc.datacockpit.general_libraries.results.AbstractResultsDisplayer;
import ch.heiafr.isc.datacockpit.general_libraries.results.AbstractResultsManager;
import ch.heiafr.isc.datacockpit.general_libraries.results.DataPoint;
import ch.heiafr.isc.datacockpit.tree.clazzes.ParamName;
import ch.heiafr.isc.datacockpit.tree.experiment_aut.Experiment;
import ch.heiafr.isc.datacockpit.tree.experiment_aut.WrongExperimentException;

public class SquareFunctionExperiment implements Experiment {

    private final double x;

    public SquareFunctionExperiment(
            @ParamName(name="x", default_="1:15") double x
    ) {
        this.x = x;
    }

    @Override
    public void run(AbstractResultsManager abstractResultsManager, AbstractResultsDisplayer abstractResultsDisplayer) throws WrongExperimentException {
        DataPoint dp = new DataPoint();
        dp.addProperty("x", x);
        dp.addResultProperty("y", x*x);
        abstractResultsManager.addDataPoint(dp);
    }

    public static void main(String[] args) throws WrongExperimentException {
        ExperimentConfigurationCockpit.main(new String[]{"-p","xxx;ch"});
    }
}
```

This code requires this only dependency (in the maven dependency coordinates) to be registered : 

```xml
<dependency>
    <groupId>ch.heia-fr.isc.data-cockpit</groupId>
    <artifactId>experiments</artifactId>
    <version>XXX</version>
    <scope>compile</scope>
</dependency>
```

Executing this code will first display this dialog :

![Initial dialog](assets/usage2/usage2_viz_example01.png)

After clicking on "Create new" this second interface (the real "Cockpit") appears : 

![Cockpit GUI](assets/usage2/usage2_viz_example02.png)

When right clicking on Experiment, one can choose among few Experiments available. The SquareFunctionExperiment is listed. Its unique constructor can be selected. When everything is "green", one can click "Run" and this results in another interface to appear (see [[Usage 1: Collect and visualise datapoints]])

![Cockpit GUI](assets/usage2/usage2_viz_example1.png)

### Important to remark

- Since the experiment SquareFunctionExperiment is in package "xxx.yyy", it is important to include "xxx" as the `-p` parameter when launching the Cockpit gui. The `-p` parameter will exclude any class whose full name doesn't start with one of the prefix given. Multiple prefixes can be given, they have to separated by `;`.

- The `1:15` string is automatically interpreted by the Cockpit as a range, with integers, from 1 to 15. There are other expressions to defines [Range expressions]([[Range expressions]]).


## Understand the underlying concepts and architecture

Refer to the page [[Usage 1: as a data‐lake and visualiser]] for a more formal documentation with __UML diagrams__ for a deeper understanding of the software architecture 