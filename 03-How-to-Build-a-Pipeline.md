After following the [How to Use a Service](https://github.com/droxit/ROXcomposer-gui/wiki/02-How-to-Use-a-Service) tutorial and connecting your service to the ROXcomposer you can learn here how to build a pipeline with it.

First, make sure that the services you want in your pipe are running and then navigate to the pipelines page.

### Create New Pipeline

To create a new pipeline, click the 'add' button above the pipeline list:

![add new pipe](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-add_new_pipe.png?raw=true)

You should rename your pipeline by clicking on the name (or the edit button):

![rename pipe](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-rename.png?raw=true)

### Add Services to Pipe

Now you will want to actually build the pipeline and add your services to it. To do so search for the services you want to add in the text field below the pipeline (the services you want to add to your pipeline **should be running**):

![add service](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-select_service.png?raw=true) 

To build our labelizer pipeline we select the Labelizer service:

![finished pipe](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-finished.png?raw=true) 

Now the pipeline is ready (you can see its status **'active'** in the header, meaning all services in the pipe are running and the pipe is ready to receive messages. It could be 'inactive', which would mean that some services in the pipeline are not running, thus the pipeline will not be able to receive messages.

For this simple example the pipeline is already finished, you could add more services to your pipe, for example the delay service (which simply waits a few seconds before sending the message to the next service), and add another labelizer:

![pipeline with multiple services](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-more.png?raw=true) 

But this pipeline produces the exact same output as the first.

Also, notice that you can start/stop and watch/unwatch services right there in the pipeline with the buttons in the upper right corner of a single service card:

![start/watch service](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-runwatchdel.png?raw=true) 

Clicking the 'x' button will remove the service from the pipeline. 

### Using the Pipeline

The pipeline is now ready for processing - let's annotate some text! Learn [How to Send a Message](https://github.com/droxit/ROXcomposer-gui/wiki/04-How-to-Send-a-Message) next.
