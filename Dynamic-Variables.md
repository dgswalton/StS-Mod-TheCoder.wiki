# Dynamic Variables

Original Reference: 
https://github.com/daviscook477/BaseMod/wiki/Dynamic-Variables

Process:
 - Create a new variable class (ref: variables/CVTestVar)
 - Add the actual variable (and helper variables) in class cards/AbstractCoderCard
 - Cards using dynamic variables must inherit from class AbstractCoderCard instead of CustomCard
 - Instantiate dynamic variable in TheCoderMod:receiveEditCards()
 - Add to card description in resources/localization.eng/TheCoder-Card-Strings as !theCoder:TEST_VAR!

---
