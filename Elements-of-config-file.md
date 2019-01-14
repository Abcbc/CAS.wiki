# Elements of config file

## Necessary:
### General simulation settings
* sim_name: string. Best be short, with no special chars, used as folder name,
* sim_iterations: int.
* sim_repetitions: int.

### Rules
* OrientationConfirmationRule_fallbackProbability: float.
* AdaptationRule: empty dict.
* NewNodeRule_densityThreshold: float.
* NewNodeRule_meanOrientationThreshold: float.
* NewNodeRule_opMeanThreshold: float.
* NewEdgesRule_createEdgeProbability: float.
* RemoveEdgeRule_absOrientationThreshold: float.
* TakeoverRule_removalProbability: float.
* active_rules: array with names of the rules as returned by their getName() method
* TakeoverRule_minDifference: float.

## Optional
