# How to make custom upgraded materials ?
1. Fist of all you need to make your material in Mcblend > Materials > materials.blend
1. Then go to Data.py and in Materials array write the name of original material that will be replaced, and the name of your material that will replace original material. This is how it should look like: "Original Material Name": "My Material Name",
* Keep in mind that "Material that will be replaced" is a keyword to find material, so it can cause some miss replacement