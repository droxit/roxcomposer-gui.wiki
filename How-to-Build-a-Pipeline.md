After following the [How to Use a Service]() tutorial and connecting your service to the ROXcomposer, here you can learn how to build a pipeline with it.

First, make sure that the services you want in your pipe are running and then navigate to the pipelines page.

### Create New Pipeline

To create a new pipeline, click the 'add' button above the pipelist:

![add new pipe](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-add_new_pipe.png?raw=true)

You should rename your pipeline by clicking on the name (or the edit button):

![rename pipe](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-rename.png?raw=true)

### Add Services to Pipe

Now you will want to actually build the pipeline and add your services to it. To do so search for the services you want to add in the text field below the pipeline (the services you want to add to your pipeline **should be running**):

![add service](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-select_service.png?raw=true) 

To build our labelizer pipeline we select the Labelizer service:

![finished pipe](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_build_a_pipeline-finished.png?raw=true) 

Now the pipeline is ready (you can see its status 'active' in the header, meaning all services in the pipe are running and the pipe is ready to receive messages. It could be 'inactive', which would mean that some services in the pipeline are not running.

To start or stop a service, simply click on the start / stop button in the headline.

![service headline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/service_headline.png?raw=true)


Notice that you can also start / stop and watch / unwatch your services here.