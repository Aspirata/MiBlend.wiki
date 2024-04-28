# World
## Fix World
### What is fix world and what does it do ?

Fix World - is a feature that **fixes the world**

Fix World button does:
1. **Set Alpha hashed** in alpha settings of material, for water it sets alpha blend (Can be changed in Data.py)
2. **Set the right interpolation** for the textures
3. **Connect alpha** of the textures to Principled BSDF
4. For blocks that should emit light it **connects texture to the Principled BSDF's emission**

Optional: 

* Backface Culling (Bool) - This will add to Glass and Doors **backface culling** (Can be changed in Data.py), both on cycles and eevee

* Delete Useless Textures - This will delete all useless textures. **USE IT WITH CAUTION** !

* Emissive Blocks Detection Method - Determines what method will be used to detect emissive blocks
> Automatic - If material emission not equals 0, then material is emissive

> Automatic & Manual - If material emission not equals 0 or material is in Emissive_Materials array, then material is emissive (Set by default in blender 4.0+)

> Manual - if material is in Emissive_Materials array, then material is emissive (Set by default in blender 3.6)

# Environment

## Create Environment

### What is create environment and what does it do ?

Create Environment - is a feature that **creates sky and clouds**

Optional: 

* Create Clouds - This will **add clouds** above the scene
* Create Sky - This will **append the sky** from materials.blend and set it as world material

## Recreate Environment

### What is recreate environment and what does it do ?

Recreate Environment can repair your sky or clouds if they're broken or spawn them again if you accidentally deleted them

Optional: 

* Reset Settings

***

# Materials

## Upgraded Materials
### What is upgraded materials and what does it do ?

Upgraded Materials - is a feature that **replace one material with another** (By default it replaces world's materials, for example stone, with my materials)

### **Why you shouldn't use Upgrade Materials with built-in materials**

I just got no time to make cool material for every block, so they kinda abandoned and have some old stuff that can break your scene. You still can use Upgrade Materials, but i'd recommend you to replace built-in materials with your custom materials

### How to make custom upgraded materials ?
1. Fist of all you need to make your material in Mcblend > Materials > materials.blend
1. Then go to Data.py and in Materials_Array write the name of original material that will be replaced, and the name of your material that will replace original material. This is how it should look like: "Original Material Name": "My Material Name"