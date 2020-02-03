### 1. Put "Matcap Generator" prefab to your scene.
 You can put this anywhere you want, but make sure that Matcap Generator's camera render the sphere.
### 2. Set properties of the "Matcap Generator".
 * **Size**: Resolution of the texture. (bigger makes slower.)
 * **Folder Path**: Path that you want to save the texture. the path is relative and the path should be directory.
 * **File Name**: Prefix of the saved one's name. The full name will be "File Name" + "name of the selected property" + "date".
 * **Target Material**: Material that you want to apply matcap texture in realtime. If you selct the material, then "Target Texture Property" will be shown.
 * **Target Texture Property**: From the "Target Material", You can select one texture property to apply the matcap texture.
 * **Save Matcap Texture**: If you click the button, the texture you renders will be saved in the path you wrote.
### 3. Do anything to the material of sphere.
 You can use any shaders, lights, post fx, if you want.