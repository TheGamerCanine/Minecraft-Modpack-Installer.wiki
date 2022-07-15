# Increasing the amount of RAM allocated
By default, Minecraft will only dedicate 2GB of RAM to the Java instance. This is usually fine in vanilla Minecraft, but pushing the RAM used by the game can cause lag spikes and crash the client if pushed hard enough. As most modern PCs have upwards of 8GB+ of RAM, increasing the maximum amount allocated to the game should be no problem, although be sure to check the amount of RAM you have installed on your system before allocating more to Minecraft to make sure you aren't going above what's available to you or maxing it out. Some amount of RAM should still be left available for your system to use.
## Step 1
You'll first want to open your Minecraft launcher and click on the Installations tab at the top of your window.
![image](https://user-images.githubusercontent.com/73976060/179152557-bf70f06a-c030-421d-883d-63b30282815c.png)
## Step 2
Next you'll want to find the version of Forge being used by your modpack, in my case it's 1.18.2-forge-40.1.54, then click the three dots next to the installation and click edit.
![image](https://user-images.githubusercontent.com/73976060/179152958-995ac40b-782d-4e6a-b6c8-b156faef58ce.png)
## Step 3
At the very bottom of the "Edit installation" screen, there will be a tab that says "More Options." You'll want to click that and scroll down to where it says "JVM ARGUMENTS." Now at the very beginning of the input box, there should be some text that says "-Xmx2G" which is what determines how much RAM is dedicated to that installation of Minecraft. You can change the 2, which indicates two gigabytes of RAM should be dedicate to the install, to whatever number you want, but I would only recommend going as high as 4 for most use cases.
![image](https://user-images.githubusercontent.com/73976060/179153365-a5a80efa-5dc9-4fc8-9927-c564a7942b50.png)

