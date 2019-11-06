If you are working on a game made with Corgi Engine, chances are you are going to create new _AI Decisions_ and _AI Actions_: the AI Brain Graph is completely extensible, so you can create your own nodes.

Basically, each node acts as a component generator for the corresponding action or decision, so you'll just have to pass the correct attributes.

# Creating AI Action Nodes

To create your own action nodes, you will have to extend the _AIActionNode_ class and override a single method, called _AddActionComponent_: this component returns an instance of the Corgi _AIAction_ you want to add with this node.

As an example, please take a look at the _AIActionJumpNode_ that corresponds to the _AIActionJump_:

```
using MoreMountains.CorgiEngine;
using MoreMountains.Tools;
using UnityEngine;

namespace TheBitCave.CorgiExensions.AI
{
    /// <summary>
    /// A node representing a Corgi <see cref="MoreMountains.CorgiEngine.AIActionJump"/> action.
    /// </summary>
    [CreateNodeMenu("AI/Action/Jump")]
    public class AIActionJumpNode : AIActionNode
    {
        public int numberOfJumps = 1;

        public override AIAction AddActionComponent(GameObject go)
        {
            var action = go.AddComponent<AIActionJump>();
            action.Label = label;
            action.NumberOfJumps = numberOfJumps;
            return action;
        }
    }
}
```

Please note the `[CreateNodeMenu("AI/Action/Jump")]` that adds this node to the graph contextual menu.





