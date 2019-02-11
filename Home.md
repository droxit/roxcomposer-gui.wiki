## Welcome to the ROXcomposer GUI Wiki!

This page explains how to use the ROXcomposer GUI, for instructions on how to install the ROXcomposer see [here](https://github.com/droxit/roxcomposer-doc/blob/master/installation.md).

The ROXcomposer is designed to create your own microservice pipelines easily and dynamically. Follow this step by step guide to learn how to get the most out of the ROXcomposer.



### 1 - Start Services
To be able to create a pipeline you first need to start the services you want to add on the ROXcomposer. For this, navigate to the **Services** page through the left hand navigation bar. ![Go to services page](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/services.png?raw=true)

In the service page select one of the **available services** in the right panel to get a detailed view of its parameters and state. 
![services](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/services_page.png?raw=true)

For this tutorial, the delay service has been selected:


![delay service detail view](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/service_detail.png?raw=true)


Here you can **start** the service on the ROXcomposer, **watch** it to enable **logging** or **edit its parameters**.

To edit the parameters of a service simply click on them, make your changes and then press the save button in the lower right corner.


![edit service parameters](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/edit_service_detail.png?raw=true)


The services that you want to add to your pipeline **must be running**. To start or stop a service simply click on the start/stop button in the headline:


![service headline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/service_headline.png?raw=true)


Here you can also set the watched status of a service (enable logging) or delete it from your services folder.

### 2 - Create a new pipeline
Next, you want to create a pipeline with your **running** services. Navigate to the **Pipelines** page and click the **add new pipe** button:


![add a new pipeline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/add_new_pipe.png?raw=true)


Here, change the name of your pipeline.


![edit the pipe name](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/edit_pipe_name.png?raw=true)


Next, you can add services by searching the available services through the lower left corner:


![add services](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/add_service_to_pipe.png?raw=true)


The services will be displayed in a column, the topmost service being the first in the pipeline, the lowest one being the last. Now, your pipeline might look like this:


![a finished pipeline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/add_service_to_pipe.png?raw=true)


Notice that you can also start/stop and watch/unwatch your services here.

### 3 - Send messages

Now that the pipeline is all set and ready you can send your messages to the pipeline, for that go to the pipeline page, select your pipeline, enter your message in the input field below your pipeline and hit send:


![send a message to the pipeline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/send_message.png?raw=true)

### 4 - View the message status and log

The message will show up in the **Messages** page where you can view its status and other information.


![message status](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/messages.png?raw=true)


If you have **enabled logging** for your services (if you are watching the services) there will be log lines once the message has reached them. You can view the log under the **Log** page. Note however, that the delay service does not implement logging and will not show any log lines even if it is being watched.


![log](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/logs.png?raw=true)