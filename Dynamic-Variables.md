# Dynamic Variables

Original Reference: 
https://github.com/daviscook477/BaseMod/wiki/Dynamic-Variables

Process:
 - Create a new variable class (ref: _variables/CVTestVar_)
 - Add the actual variable (and helper variables) in class _cards/AbstractCoderCard_
 - Cards using dynamic variables must inherit from class _AbstractCoderCard_ instead of _CustomCard_
 - Instantiate dynamic variable in _TheCoderMod:receiveEditCards()_
 - Add to card description in _resources/localization.eng/TheCoder-Card-Strings_ as `!theCoder:TEST_VAR!`

---
