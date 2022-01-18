# GroupLevelPayoffCalculator 

see https://arxiv.org/abs/2004.11124 for more information

## Enum
- PayOffCalculatorType::GROUP

## Config Values:

| Config Key | Type (Limits) | Definition
| -------- | -------- | -------- |
|cooperationCost | float (>=0) | The cost or investment to cooperate |
|synergyFactor | float (>=0) | The multiplicator used on the total investment of the group |
|punishmentCost| float (>=0) | The cost to punish not cooperating organisms |
|punishmentFineBase| float (>=0) | The fine not cooperating organisms have to pay, if a organism decicdes to punish |
|payoffIndividualism| float [0-1] | Defines the payoff individualism i |