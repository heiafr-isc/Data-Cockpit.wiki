# General usage as a component

## Usage 1: as a data-lake and visualiser

**See also this tutorial : [[Usage 1: Collect and visualise datapoints]]**

The component diagram below explains how a "client component" can use the datacockpit different components

![Component diagram](assets/usage1/usage1_component.png)

The package diagram below describes how the code is organised (also as maven artefacts).

![Package diagram](assets/usage1/usage1_package.png)

Note that for usage 1, it is sufficient to declare these dependencies only in the client projet :

```xml
<dependency>
    <groupId>ch.heia-fr.isc.data-cockpit</groupId>
    <artifactId>database</artifactId>
    <version>XXX</version>
    <scope>compile</scope>
</dependency>

<dependency>
    <groupId>ch.heia-fr.isc.data-cockpit</groupId>
    <artifactId>visualizer</artifactId>
    <version>XXX</version>
    <scope>compile</scope>
</dependency>
```


The class diagram below summarises the main classes used

![Package diagram](assets/usage1/usage1_class.png)

The sequence diagram below schematises a typical "usage 1" use-case

![Package diagram](assets/usage1/usage1_sequence.png)



