## Creating a DFA and a NFA
```python
from dfa import DFA, NFA

my_dfa = DFA(n_states=4, start=0, finals=[2,3])

my_nfa = NFA(n_states=4, start=0, finals=[2,3])
```

## Adding transitions
After creating a DFA or a NFA, you have to add transitions between states.

You can do it using the *set_transition()* method on the DFA or NFA object. <br/>
This method can be used in 3 different ways:
1. **You can pass a tuple in the form *(event, nextNode)*:** <br/>
    ```python
       # Adding a transition that goes from state '0' to state '1' with the event 'a'
       my_dfa.set_transition(state=0, transition=('a', 1)) # For NFAs is the same
    ```
   
2. **You can pass a dictionary in the form *{event0: nextNode0, event1: nextNode1, ...}* and so on** 
    ```python
       # Adding two transitions from state '0' that go to states '1' and '2' with 'a' and 'b'
       my_dfa.set_transition(state=0, transition={'a': 1, 'b': 2}) # For NFAs is the same
    ```
3. **You can use the parameters *event* and *nextNode* to add a single transition in an easy way**
    ```python
       # Adding a transition that goes from state '0' to state '1' with the event 'a'
       my_dfa.set_transition(state=0, event='a', nextState=1) # For NFAs is the same
    ```

## Custom states
You can specify custom names for your states by using the field _**custom_states**_ of the constructor, and pass a list containing the custom states:

```python
dfa = DFA(4, start='state0', finals=['state1'], custom_states=['state0', 'state1']
dfa.set_transition('state0', ('a', 'state1')
```

[Next page - Utils](https://github.com/ManuMassi/dfa/wiki/Utils)
