This tutorial explains how to execute a CPU profiling analysis, using Chrome Developer Tools.

You can start profiling an active Node-RED system, but in normal conditions the CPU load will be caused by different nodes in the flow.  In such conditions, the profiling will contain a lot of useless information called ***"noise"*** (which makes it more difficult to pinpoint the real issue.  So the easiest way to get started learning CPU profiling, is by analyzing an empty Node-RED system (e.g. by disabling all tabs/flows) with controllable high CPU usage.  To accomplish that, the following flow can be imported to generate a 'predictable' high CPU load:

![image](https://user-images.githubusercontent.com/14224149/148099711-93945b60-4a22-46e0-b1d9-0fb84f6efcdf.png)
```
[{"id":"5dd5db06e188dadb","type":"function","z":"f3e346780eaa6c3c","name":"Main thread","func":"function blockCpuFor(ms) {\n    var now = new Date().getTime();\n    var result = 0\n    while(true) {\n        result += Math.random() * Math.random();\n        if (new Date().getTime() > now +ms)\n            return;\n    }   \n}\n\nswitch(msg.payload) {\n    case \"start_working\":\n        if (context.timer) {\n            node.error(\"The thread is already working\");\n            return;\n        }\n        else {\n            context.timer = setInterval(function() { \n                blockCpuFor(500);\n            } , 1000);\n            \n            node.status({fill:\"green\", shape:\"dot\", text:\"working...\"});\n        }\n        break;\n    case \"stop_working\":\n        if (!context.timer) {\n            node.error(\"The thread is not yet working\");\n            return;\n        }\n        else {\n            clearInterval(context.timer);\n            context.timer = null;\n            node.status({});\n        }\n}","outputs":0,"noerr":0,"initialize":"node.status({});","finalize":"node.status({});","libs":[{"var":"fs","module":"fs"},{"var":"Sleep","module":"sleep"}],"x":570,"y":540,"wires":[]},{"id":"24cc6c9bee12f5c5","type":"inject","z":"f3e346780eaa6c3c","name":"Start working","props":[{"p":"payload"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"start_working","payloadType":"str","x":370,"y":540,"wires":[["5dd5db06e188dadb"]]},{"id":"327e610a51a83312","type":"inject","z":"f3e346780eaa6c3c","name":"Stop working","props":[{"p":"payload"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"stop_working","payloadType":"str","x":370,"y":580,"wires":[["5dd5db06e188dadb"]]}]
```
In the above flow (inside the Function-node) a function `blockCpuFor` is called every second, which will trigger a high CPU load during 0,5 second.

1. Start the CPU profiling (via the Inject-node in the flow on the readme page).

1. Start the high CPU load (via the Inject-node in the flow above).

1. Wait some time (e.g. a minute) to make sure the CPU profile contains enough statistical data.

1. Stop the CPU profiling again, which will generate the .cpuprofile file.

1. Open the link *"chrome://inspect"* in Chrome, which will navigate to a page containing a link to the NodeJs tools:

   ![inspect](https://user-images.githubusercontent.com/14224149/147891415-124b8ccf-14b8-48a9-8eca-ceabb780b0ea.png)

1. Load the generated .cpuprofile file via the "Load" button:

   ![button](https://user-images.githubusercontent.com/14224149/148125832-3ddf967b-dd13-4312-af93-b6b2a74f64cf.png)

1. Select the loaded profile in the list of (all previously loaded) profiles:

   ![select](https://user-images.githubusercontent.com/14224149/147891458-d56bc6dc-6bc7-48c0-90a0-f4da7554ff76.png)

1. Choose *"chart"* to display a flame graph:

   ![chart](https://user-images.githubusercontent.com/14224149/148103912-be4829f2-b869-4318-b47d-a13843de678e.png)

1. Zoom in on a relevant part of the timeline, by dragging with the mouse:

   ![zoom](https://user-images.githubusercontent.com/14224149/148122279-caeca01c-846c-40d0-a49f-363c5e629aaa.png)

   + The call stack needs to be read from top to bottom: the process starts in the timer function at the top, that calls (via via) the `blockCpuFor` function at the bottom.
      Remark: The function at the top of the chart is the root event handler function, called by the NodeJs event loop.  
   + Parent functions are higher on the chart (i.e. closer to the root function), while nested functions appear lower on the chart.
   + The width of each function bar in the graph represents the amount of time it took each function to execute, as a percentage of the total time of the root function.  So the wider the bar is, the more CPU time is being spend in the corresponding function.
   
   Summarized: You should have a look at ***functions that are both deeply-nested (i.e. lower on the chart) and time-intensive (wide horizontally)!***  In this case it appears indeed that the `blockCpuFor` function calls are consuming all the CPU time...

1. Beside the (flame) chart, other kind of visualisations are offered:

   ![charts](https://user-images.githubusercontent.com/14224149/148123612-53d50a2d-a0f1-4d1c-9283-676f60ddfd95.png)

1. The *"Heavy (bottom up)"* option allows you to sort the functions by CPU usage.  When we sort descending by "Self time", it comes immediately obvious that 93,91% of the CPU time is being consumed by the `blockCpuFor` function calls:

   ![self time ordering](https://user-images.githubusercontent.com/14224149/148123960-d73b0e49-717a-41d6-b695-01ce9d4e7392.png)
   
   About the different timings:
   + The *"self time"* is the (netto) CPU time spend to execute code within this function, but not the CPU time spent in nested functions (called by this function).  This can be usefull in case there is a bottleneck inside the code of a single function.
   + The *"total time"* is the (bruto) CPU time spend to execute code within this function, AND CPU time spent to call the nested functions.  This can be usefull if a function is slow because it calls to many other functions (i.e. there is not 1 single slow function, but the combination of N functions is slow).

   Remarks:
   + It is possible to drill down again (by clicking on the arrow icons), so you get the reverse call stack again (with the root event handler function now at the bottom):

      ![drill down](https://user-images.githubusercontent.com/14224149/148124807-91b92f3d-b37f-4526-80d5-f12508c21719.png)

   + When hoovering above the link at the end of a row, the corresponding ***node id*** will be displayed:

      ![image](https://user-images.githubusercontent.com/14224149/148125200-7adfe3ff-0ad2-40b6-9843-b8bba84aefa9.png)

      That makes it easier to determine which node in the flow is calling the function!