The strength of this library it's in the functions inside utils.py  

By using the utils function you can:
* Convert a NFA to a DFA
* Compute the concurrent composition of two DFAs
* Draw a DFA or a NFA, saving a png file with the graphical representation of the automata.

## nfa2dfa
This function takes a NFA as argument and returns the corresponding DFA.
The name of each state of the computed DFA is equal to the set of corresponding states in the NFA.

**Example:**
```python
nfa = NFA(4, finals=[0, 2])
        nfa.set_transition(0, ('b', 1))
        nfa.set_transition(0, ('b', 2))
        nfa.set_transition(1, ('a', 0))
        nfa.set_transition(2, ('a', 2))
        nfa.set_transition(2, (nfa.EPS, 3))
        nfa.set_transition(3, {'b': 3, nfa.EPS: 0})

        dfa = DFA(3, finals=['{0}', '{0, 1, 2, 3}', '{0, 2, 3}'], custom_states=['{0}', '{0, 1, 2, 3}', '{0, 2, 3}'])
        dfa.set_transition('{0}', ('b', '{0, 1, 2, 3}'))
        dfa.set_transition('{0, 1, 2, 3}', {'a': '{0, 2, 3}', 'b': '{0, 1, 2, 3}'})
        dfa.set_transition('{0, 2, 3}', {'a': '{0, 2, 3}', 'b': '{0, 1, 2, 3}'})

        self.assertEqual(nfa2dfa(nfa), dfa) #True
```

## concurrent_composition
This function takes 2 DFAs and returns the concurrent (parallel) composition of the two.
The name of each state of the computed DFA is a pair of the two merged states.

**Example:**
```python
dfa1 = DFA(4, finals=[0])
        dfa1.set_transition(0, ('a', 1))
        dfa1.set_transition(1, ('b', 2))
        dfa1.set_transition(2, ('c', 3))
        dfa1.set_transition(3, {'a': 0, 'b': 3})

        dfa2 = DFA(2, finals=[0, 1])
        dfa2.set_transition(0, ('b', 1))
        dfa2.set_transition(1, {'c': 1, 'd': 0})

        states = [(0, 0), (1, 0), (2, 1), (3, 1), (2, 0), (0, 1), (3, 0), (1, 1)]
        composition = DFA(8, finals=[(0, 0), (0, 1)], custom_states=states)
        composition.set_transition((0, 0), {'a': (1, 0)})
        composition.set_transition((1, 0), {'b': (2, 1)})
        composition.set_transition((2, 1), {'c': (3, 1), 'd': (2, 0)})
        composition.set_transition((3, 1), {'a': (0, 1), 'd': (3, 0)})
        composition.set_transition((0, 1), {'a': (1, 1)})
        composition.set_transition((0, 1), {'d': (0, 0)})
        composition.set_transition((3, 0), {'a': (0, 0), 'b': (3, 1)})
        composition.set_transition((1, 1), {'d': (1, 0)})

        self.assertEqual(composition, concurrent_composition(dfa1, dfa2)) # True
```

## draw_automata
This function simply takes a DFA or a NFA and convert it to a png image with its graphical representation, called 'automata.png'

**Example:**
```python
dfa = DFA(3, finals=[0])
dfa.set_transition(0, ('a', 1))
dfa.set_transition(1, {'b': 2})
dfa.set_transition(2, {'b': 2, 'c': 0})

draw_automata(dfa)
```
**Output:**  
![automata.ong](https://i.ibb.co/92RVh1j/automata.png)

