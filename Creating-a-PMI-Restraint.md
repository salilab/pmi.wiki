# Implementing a Restraint in PMI

PMI is able to utilize IMP Restraints by wrapping them around python classes
so they can be passed to sampling macros.

The PMI restraint class should contain:

```python
self.rs

add_to_model()

get_output()
```