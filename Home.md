# ROXcomposer-GUI tutorial

This page explains how to use the ROXcomposer-GUI. For instructions on how to install its ROXcomposer backend, see [here](https://github.com/droxit/roxcomposer-doc/blob/master/installation.md).

The ROXcomposer is designed to easily create dynamic microservice pipelines. Follow this step by step guide to get the most out of ROXcomposer.

## 1 - Start services
To be able to create a pipeline, you first need to start services you want to add. For this, navigate to the **Services** page using the navigation bar on the left hand side.

![go to the services page](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/services.png?raw=true)


The service page allows you to select an **available service** in the right panel and get a detailed view of its parameters and state.

![services](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/services_page.png?raw=true)


The services you want to add to your pipeline **should be running**. To start or stop a service, simply click on the start / stop button in the headline.

![service headline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/service_headline.png?raw=true)


Here, you can also enable service logging ("watch" a service) or delete it from your services folder.


## 2 - Create new pipeline
Next, you want to create a pipeline containing a few or all of your **running** services. To achieve this, navigate to the **Pipelines** page and click the **add new pipe** button.

![add new pipeline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/add_new_pipe.png?raw=true)


Edit the name of your pipeline here.

![edit pipe name](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/edit_pipe_name.png?raw=true)


Next, you can add a service by searching the available services in the lower left corner.

![add services](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/add_service_to_pipe.png?raw=true)


Currently existing services in current pipeline will be displayed in a column. The top most service is also the first in the pipeline. Now, your pipeline might look like this:

![finished pipeline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/pipelines.png?raw=true)


Notice that you can also start / stop and watch / unwatch your services here.

## 3 - Send messages

Now, the pipeline is all set and ready and you can send a message to it. So, go to the pipeline page, select your pipeline, enter your message in the input field below and click send.

![send message to a pipeline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/send_message.png?raw=true)


## 4 - View message status and logs

Each message will show up in the **Messages** page where you can view its status and other information.

![message status](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/messages.png?raw=true)


If you **enabled service logging**, i.e. you are watching the services, there will be log lines once the message has reached them. You can view them at the **Logs** page. Note however, that the delay service does not implement logging and will not show any log lines even if it is being watched.

![log](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/logs.png?raw=true)