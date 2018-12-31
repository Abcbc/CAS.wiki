# Elements of config file

## Necessary:
### General simulation settings
* sim_name: string. Best be short, with no special chars, used as folder name,
* sim_iterations: int.
* sim_repetitions: int.

### Rules
* OrientationConfirmationRule. dict.
  * fallbackProbability: float.
* AdaptationRule: dict.
* NewNodeRule: dict.
  * densityThreshold: float.
  * meanOrientationThreshold: float.
  * opMeanThreshold: float.
* NewEdgesRule: dict.
  * createEdgeProbability: float.
* RemoveEdgeRule: dict.
  * absOrientationThreshold: float.
* TakeoverRule: dict.
  * removalProbability: float.
  * minDifference: float.

## Optional
