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
* TakeoverRule_minDifference: float.
* active_rules: array with names of the rules as returned by their getName() method
* OrientationConfirmationRule_weight: float. Weight for this rule to be chosen.
* AdaptationRule_weight: float. Weight for this rule to be chosen.
* NewNodeRule_weight: float. Weight for this rule to be chosen.
* NewEdgesRule_weight: float. Weight for this rule to be chosen.
* RemoveEdgeRule_weight: float. Weight for this rule to be chosen.
* TakeoverRule_weight: float. Weight for this rule to be chosen.

### Miscellaneous
* logging_enabled: boolean. Enables or disables detailed graph logging. Enable to reproduce experiments, disable to save storage

## Optional
