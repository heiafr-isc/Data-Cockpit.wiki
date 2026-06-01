
 

## DataCockpit architecture introduction

The UML package diagram below shows the general architecture of the Data-Cockpit.
![General architecture](assets/general_architecture/package_v1.4.3.png)

### SwingObjectConfigurationAndEnumerator class

In the version 1.4.3, the ``SwingObjectConfigurationAndEnumerator<X>`` class (noted (1) in the above diagram) in the ``ch.heiafr.isc.datacockpit.tree.gui``
package is the key class. Its role: permit to the user to graphically define one or more objects of type ``X`` by
each time picking one or more constructors of the object, and by providing parameters to these constructors. The construction
is then recursive. 

Once the user has defined how he or she whishes to construct its objects X, the ``SwingObjectConfigurationAndEnumerator<X>`` 
functions as an ``Iterator<X>``. 

### AbstractEnumerator and ExperimentExecutionManager

The `ÀbstractEnumerator` class (noted (2) in the above diagram) takes the responsibility to iterate across all objects of type ``X`` provided by 
the ``SwingObjectConfigurationAndEnumerator``. This is why the later has a reference to the former (shown in the package diagram as "b") 
and upon clicking on the "Run" button, the ``SwingObjectConfigurationAndEnumerator`` effectively delegates the responsibility of doing
"something" with all the objects to the `AbstractEnumerator`. The ``AbstractEnumerator`` typically creates one or more threads
that will "do something" and manages the orchestration of these threads. The exact "something" is not the responsiblity of
the ``AbstractEnumerator``

#### ExperimentExecutionManager

The ``ExperimentExecutionManager`` (noted (3) in the above diagram) extends the ``AbstractEnumerator`` and concretise
the "something" that is "done" with the iterated objects. Also, these objects are are now ``Experiment`` instances and not the ``X``
generic. 

In fact, the thing that is being done by the ``ExperimentExecutionManager`` is calling the `run()` method on every ``Experiment``
that is provided by the iterator.

### ExperimentConfigurationCockpit

The same way the `ExperimentExecutionManager` (3) concretises the ``AbstractEnumerator`` to work with ``Experiment``, the
``ExperimentConfigurationCockpit`` (noted (4)) extends the ``SwingObjectConfigurationAndEnumerator``so that it permits to
create instances of the ``Experiment`` class only. The `ExperimentExecutionManager` is also the one that instanciates the `ExperimentExecutionManager` 
(relation (b)) and that passes it to its super-constructor so that relation (a) is concretized.

### SmartDataPointCollector and DefaultResultDisplayingGUI

Each time the ``ExperimentExecutionManager`` calls the `run()` method of an experiment, it passes an object of
``AbstractResultManager`` (the db..) to the experiment object so that this object can store its results. Thus
the ``ExperimentExecutionManager`` possesses a relation to this db object. This relation is shown on the diagram
as the (c) relation. It is an ``AbstractInOutDataManager`` that implements both ``AbstractResultManager`` and 
``AdvancedDataRetriver`` interfaces. 

Concretely, the ``ExperimentExecutionManager`` instanciates a ``SmartDataPointCollector``  (noted (5) - and see relation (d)) that implements this
``AbstractInOutDataManager`` interface. 

Once all experiment have been iterated over, the db object is passed to a ``ResultDisplayService`` the ``ExperimentExecutionManager``
as access to (relation (e)). The concrete class used to provide a ``ResultDisplayService`` is the ``DefaultResultDisplayingGUI`` (noted 6)
that is instanciated by the ``ExperimentExecutionManager`` (relation (f)).

- A component diagram of the program is available [HERE](https://github.com/heiafr-isc/Data-Cockpit/blob/main/doc/cockpit%20diagramme%20de%20composant%20v1.png)

## Component orientation

The data-cockpit implements to some extent a component-oriented architecture. Two relatively independent components are visible
in the above package diagram:
- The Database component
- The "global_gui" component

These two components could be replaced by other components providing the same interface. 

The version 1.4.3 has started to divide the logic related to the experiments (the ``experiments.entrypoint`` package and the 
class ``ExperimentConfigurationCockpit``) from the one related to the iteration (the ``tree`` package). Both form
independent components with distinct jars, but the presence of the ``ExperimentExecutionManager`` class in the ``tree`` package
makes this division incomplete. Version 2.0.0 will solve this issue.