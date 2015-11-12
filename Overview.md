The framework consists of two large parts, the python scripting part and the c++ coding part. The c++ files will be compiled into a final plugin whereas the scripts will be distributed as they are.

Everthing in the plugin works via a message queue. If a renderings is started, a tile is drawn or a interactive change in IPR is made, everything is done in the core file called renderQueueWorker.cpp. 