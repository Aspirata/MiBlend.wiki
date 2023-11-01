# How to make custom upgraded materials ?
Fist of all you need to make your material in Mcblend > Materials > materials.blend
Then paste
if "Name of Material that you want to replace" in material.name.lower():
    append_materials("Material that will replace old material", selected_object, i)
Keep in mind that "Material that you want to replace" is a keyword to find material