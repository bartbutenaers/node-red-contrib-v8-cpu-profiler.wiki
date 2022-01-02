This tutorial explains how to visualize a .cpuprofile file in a ***flame graph***, using Chrome Developer Tools:

1. Open the link *"chrome://inspect"* in Chrome, which shows a link to the NodeJs tools:

   ![inspect](https://user-images.githubusercontent.com/14224149/147891415-124b8ccf-14b8-48a9-8eca-ceabb780b0ea.png)

2. Load the .cpuprofile file via the button:

   ![button](https://user-images.githubusercontent.com/14224149/147891441-c10dcf99-dffd-4601-964e-11af4c796f5c.png)

3. Select the loaded profile:

   ![select](https://user-images.githubusercontent.com/14224149/147891458-d56bc6dc-6bc7-48c0-90a0-f4da7554ff76.png)

4. Now the flame graph of the selected profile will be rendered:

   ![flame graph](https://user-images.githubusercontent.com/14224149/147891493-1b2c5b7a-deda-42be-8564-2899927b891c.png)

5. Analyze the flame graph:

   + The bar that spans the entire bottom of the graph is the root function that where everything started.  This will be some Node-RED function, since Node-RED starts everything else (e.g. all nodes).
   + Parent functions are lower on the y-axis (closer to the root function), while nested functions appear higher on the y-axis.
   + The width of each function bar in the graph represents the amount of time it took each function to execute, as a percentage of the total time of the root function.
   + You should have a look at ***functions that are both deeply-nested (high on the y-axis) and time-intensive (wide on the x-axis)!***
