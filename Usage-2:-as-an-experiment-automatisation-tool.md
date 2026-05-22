

## Usage 2: as an experiment automatisation tool

**See also this tutorial : [[Usage 2: Automate experiments]]**

The component diagram below explains how a "client code" can use the datacockpit to automate experiments and consult data.

![Component diagram](assets/usage2/usage2_component.png)

Note that for usage 2, it is sufficient to declare this dependencies only in the client projet :


The class diagram below summarises the main classes used

![Package diagram](assets/usage2/usage2_class.png)

This diagram explains why it is sufficient to import the `experiments` package from the maven dependency space. The other packages will be imported transitively. Note that other internal packages of the datacockpit are not shown.

```xml
 <dependency>
    <groupId>ch.heia-fr.isc.data-cockpit</groupId>
    <artifactId>experiments</artifactId>
    <version>XXX</version>
    <scope>compile</scope>
</dependency>
```
