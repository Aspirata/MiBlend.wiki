# World
## Fix World
### What is fix world and what does it do ?

Fix World - is a feature that **fixes the world**

Fix World button does:
1. **Set Alpha hashed** in alpha settings of material
2. **Set the right interpolation** for the textures
3. **Connect alpha** of the textures to Principled BSDF
4. For blocks that should emit light it **connects texture to the Principled BSDF's emission**

Optional: 

* Backface Culling (Bool) - This will add to Glass and Doors **backface culling** (Can be changed in Data.py), both on cycles and eevee

* Delete Useless Textures - This will delete all useless textures.

* Lazy Biome Color Fix - This will fix gray grass, leaves, water, etc.

* Use Alpha Blend - This will use alpha blend instead of alpha hashed for some transparent blocks like water (Disabled by default in blender 4.2+)

# Resource Packs

## Resource Packs List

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

* Reset Settings - This will reset settings for the Mcblend Sky group node

***

# Materials

## The main thing of this panel is that it's features are simplified versions of features from other panels (Simplification was done to make the features faster and more universal).

## Upgrade Materials
### What is upgrade materials and what does it do ?

Upgrade Materials - is a feature that **replace one material with another** (By default it replaces world's materials, for example stone, with my materials)

### **Why you shouldn't use Upgrade Materials with built-in materials**

I just got no time to make cool material for every block, so they kinda abandoned and have some old stuff that can break your scene. You still can use Upgrade Materials, but i'd recommend you to replace built-in materials with your custom materials

Edit:
In v0.5.1 all built-in replace materials were hidden, but you still can unhide them by deleting "Dev" from their names

### How to make custom upgraded materials ?
1. Fist of all you need to make your material in Mcblend > Materials > Upgraded Materials.blend
1. Then go to Data.py and in Upgrade_Materials_Array write the name of original material that will be replaced, and the name of your material that will replace original material. This is how it should look like: "Original Material Name": "Your Custom Material Name"