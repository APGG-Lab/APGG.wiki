# PayoffCalculator

Calculates the payoff for a group every round. Currently the system assumes a public goods game with punishment, later version aim to replace this assumption with a more flexible system.

At the moment this is the only available variant:
-[DefaultPayoffCalculator](DefaultPayoffCalculator)

## Enum
Used to differentiate the types of organisms.
- Faction::Cooperator = 0,
- Faction::Defector
- Faction::Moralist
- Faction::Immoralist

- PayoffCalculatorType::Default = 0
- PayoffCalculatorType::Group
- PayoffCalculatorType::Asymmetric


At the moment you can use these two PayoffCalculator variants:

- [DefaultPayoffCalculator](DefaultPayoffCalculator)
- [GroupLevelPayoffCalculator](GroupLevelPayoffCalculator)
- [AsymmetricPayoffCalculator](AsymmetricPayoffCalculator)


## Config Values:

| Config Key | Type (Limits) | Definition
| -------- | -------- | -------- |
|cooperationCost | float (>=0) | The cost or investment to cooperate |
|synergyFactor | float (>=0) | The multiplicator used on the total investment of the group |
|punishmentCost| float (>=0) | The cost to punish not cooperating organisms |
|punishmentFineBase| float (>=0) | The fine not cooperating organisms have to pay, if a organism decicdes to punish |