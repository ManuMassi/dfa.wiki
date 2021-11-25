**Basic structure of DFAs and NFAs**  
  
This API represents DFAs and NFAs using **dictionaries**  

After creating a DFA or a NFA using the constructor, a dictionary representing all the states and the transitions will be instantiated.  
This dictionary is an attribute of the class, and it's named *_automata*.  
As you can see it's a private attribute, and that's because you probably won't need to access it directly.  
  
### Example

```python
dfa = {
    0: {'a': 1},
    1: {'a': 2},
    2: {'a': 2, 'b': 3},
    3: {'a': 3, 'b': 0}
 }

nfa = {
    0: {'a': [1]},
    1: {'a': [2]},
    2: {'a': [2, 3]},
    3: {'a': [3], 'b': [0, 1]}
 }
```
The most important attributes that you can access are:
- **_n_states_**: the number of states of the automata -> int
- **_start_**: the initial state -> int
- **_finals_**: the finals states -> set
- **_states_**: the set of states of the automata -> set
- **_alphabet_**: the alphabet of the automata -> set

[Next page - Creating a dfa](https://github.com/ManuMassi/dfa/wiki/Creating-an-automa)
