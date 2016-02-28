## PMI Developer's Guide
This page will serve as the proto-PMI development guide.

### All classes should refer to internal IMP and PMI objects using the same nomenclature. 
Model
```python
self.model
```
molecule
```python
self.molecule
```
state
```python
self.state
```
list of states
```python
self.states
```
list of molecules
```python
self.molecules
```

Lists of PMI objects are currently called "object", "stuff", etc...  