The _AI Brain Graph_ comes packed with four types of nodes:

* _AI Brain State Node_
* _AI Transition Node_
* _AI Action Node_
* _AI Decision Node_

## AI Brain State Nodes

This node represents a single state in the Corgi Engine _AI Brain_.
It comes with two input elements:

* _States In_: a list of entry points from other states transitions
* _Actions_: a list of actions that should be performed when entering the state itself

Additionally it has a single output element:

* _Transitions_: a list of transitions that will let the system exit from this state 

The _Set as starting state_ will set the state as the first one in the Corgi _AI Brain_ states list.

[[https://github.com/marcosecchi/ai-brain-graph-for-corgi/blob/master/images/doc_001.png|alt=brain_state_node]]

## AI Transition Nodes

This node represents a single stransition from a state in the Corgi Engine _AI Brain_: a state can have more than one transition.
It comes with two input elements:

* _Decision_: a single _AI Decision Node_ that will let the AI Brain exit from the actual state
* _Input_: a single connection from the _AI Brain State_

Additionally it has two output elements:

* _True State_: a connection to the state that should be activated when the decision is true
* _False State_: a connection to the state that should be activated when the decision is false

[[https://github.com/marcosecchi/ai-brain-graph-for-corgi/blob/master/images/doc_002.png|alt=transition_node]]

## AI Action Nodes

[[https://github.com/marcosecchi/ai-brain-graph-for-corgi/blob/master/images/doc_003.png|alt=action_node]]

## AI Decision Nodes

[[https://github.com/marcosecchi/ai-brain-graph-for-corgi/blob/master/images/doc_004.png|alt=decision_node]]
