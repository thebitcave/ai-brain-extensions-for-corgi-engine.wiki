**Note**: To get you started using the AI Brain Graph, you should first follow the [Install instructions](https://github.com/marcosecchi/ai-brain-graph-for-corgi/wiki/Install-Instructions) and check that everything is fine.

## The Tutorial Scene

In _CorgiExtensions > Examples > Tutorial_ you will find a basic scene called _AIBrain_Tutorial_ which is basically the Corgi _RetroAI_ scene with all enemies removed (with the exception of _RetroSwordsman_).

* Open the _Enemies_ group to check the content: you will find the _RestroSwordsman_ prefab and two other gameObjects (stripped out of all AI components).

## Creating the AI Brain Graph

To start working with the graph, you'll need to create an AI Brain Graph:

* In the Project panel, right-click the mouse button and select _Create > The Bit Cave > AI Brain Graph for Corgi_
* Rename the newly created asset _RetroSwordman AIBrain_ (or anything you deem appropriate)
* Double-click on the asset to open the Editor

[[https://github.com/marcosecchi/ai-brain-graph-for-corgi/blob/master/images/tutorial_001.png|alt=empty_graph]]

## The RetroSwordsman AI Brain Structure

Select the _RetroSwordsman_ prefab in scene and look at the _AI Brain_, AI Actions and AI Decision script: we want to replicate the same structure with the AI Brain Graph:

* The _AI Brain_ has two states: _Patrol_ and _Shooting_
* While in _Patrol_ the swordsman will perform an _AIActionPatrol_ action
* While in _Shooting_ the swordsman will perform an _AIActionShoot_ action
* The swordsman will exit the _Patrol_ state if the target is within range (_AIDecisionDetectTargetRadius_)
* The swordsman will exit the _Shooting_ state after a while (_AIDecisionTimeInState_)

To create the AI Brain Graph we will need these nodes:

* Two states
* Two transistions
* Two actions
* Two decisions

### Creating The States

[TBD]
