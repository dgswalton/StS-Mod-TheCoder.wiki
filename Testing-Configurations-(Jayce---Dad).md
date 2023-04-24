# Testing Configurations (Jayce / Dad)

To switch between testing configurations:
 - Update the steam path
   - Open _pom.xml_ (from the _Maven_ tab, right-click on _The Coder_ and select _Jump to Source_)
   - Uncomment the correct _<Steam.path>_ definition (and comment out the other one)
 - Update the card set to test
   - Open _characters/TheCoder_
   - Search for the line: `int testingSet = 2; // Testing Configuration, 1: Jayce; 2: Dad`
   - Change the index for which set of cards you want to test

---
