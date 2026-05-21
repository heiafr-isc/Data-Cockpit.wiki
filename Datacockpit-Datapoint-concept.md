# Use `data-cockpit` as an In-Memory Data Lake and Visualiser

The simplest way to use `data-cockpit` is to collect data and then visualise it.

---

# Underlying Concepts

## DataPoint

`data-cockpit` uses the concept of a **DataPoint** to receive and store data.

Conceptually, a DataPoint represents a coordinate in a multi-dimensional space. This space is divided into two subspaces:

- **Input-space**
- **Output-space**

A DataPoint can therefore be represented as two sets of key-value pairs:

- The **keys** represent dimension names
- The **values** represent values along those dimensions

In natural language, a DataPoint can often be interpreted as:

> "When these input conditions are true, these output values are observed."

---

## Examples

### Simple Mathematical Example

Consider the mathematical function:

```math
y = x^2
```

If we evaluate the function at:

```math
x = 2
```

then the result is:

```math
y = 4
```

This evaluation can be represented as a DataPoint.

#### Input-space

| Dimension | Value |
| --- | --- |
| `x` | `2` |

#### Output-space

| Dimension | Value |
| --- | --- |
| `y` | `4` |

#### Compact Representation

```text
{"x": 2} -> {"y": 4}
```

#### Natural Language Representation

> "When `x` is `2`, then `y` is `4`."

---

### More Complex Example

Assume we have a simulation containing multiple elements evolving over time.

A DataPoint can represent the state of one element at a specific timestamp.

#### Input-space

| Dimension | Value |
| --- | --- |
| `element_id` | `2` |
| `timestamp` | `2384` |

#### Output-space

| Dimension | Value |
| --- | --- |
| `element_energy` | `23` |
| `element_x_position` | `4` |
| `element_y_position` | `5` |

#### Compact Representation

```text
{
  "element_id": 2,
  "timestamp": 2384
}
->
{
  "element_energy": 23,
  "element_x_position": 4,
  "element_y_position": 5
}
```

#### Natural Language Representation

> "When `timestamp` is `2384` and `element_id` is `2`, the element energy is `23`, and the element position is `(4, 5)`."

---

# DataPoint Visualisation

A single DataPoint is usually not very interesting to visualise.

However, once multiple DataPoints are collected, meaningful visualisations become possible by plotting output-space metrics against input-space dimensions.

---

## Mathematical Example

Visualise:

```math
y = f(x)
```

This is the classic representation of a function where an output variable depends on an input variable.

---

## Simulation Example

Visualise the position of an element as a function of time.

For example:

- `element_x_position` versus `timestamp`
- `element_energy` versus `timestamp`

This allows the evolution of the simulation state to be explored visually.