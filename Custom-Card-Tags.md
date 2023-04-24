# Custom Card Tags

Original Reference: 
https://github.com/daviscook477/BaseMod/wiki/Card-Tags

Process:
 - Add custom card tag to the file _helpers/TheCoderCardTags_
 - In the card class you want to tag, add (in the appropriate areas):
   - `import theCoder.helpers.TheCoderCardTags;`
   - `tags.add(TheCoderCardTags.TEST_TAG);`
   - (To check for existence of the tag) `if (hasTag(TheCoderCardTags.TEST_TAG)) { DO STUFF }`

---
