A message is a string that can be sent to a pipeline on the pipeline page. The first service in the pipeline receives this message and processes it in some way - for example the file name to a dataset file that the service should load.


![send a message](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/send_message.png?raw=true)


The functionality to attach a file will be added in future versions.


## Message Status

The status of a message and other information can be viewed on the page **Messages**. 

The status can be either 'processing', 'finalized', 'error' or unknown. 


![message status](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/messages.png?raw=true)


When a message is still being processed the status will be shown in yellow and will say 'processing', and the tag 'current service' will provide information on which service in the pipeline is currently processing the message. Furthermore, the status information contains the **message ID**, when the message was sent (**Started at**), and which **pipeline** the message was sent to. 

A 'finalized' message will also show when the pipeline has finished processing the message (**Finished at**) and the **Total processing time**.  

**Warning!** Messages and their status are deleted after a certain time (5 hours by default).

## Message Structure

Messages are saved to the database with the following parameters:

* ID
* Pipeline - the Pipeline name that the message was sent to
* Time - the time that the message was sent (timezone aware)
* Message - the actual message string

The **status** of a message is read from the ROXcomposer's **trace.log** file and will be saved to the database which updates every time this file is being read (every time the messages page is being accessed/reloaded automatically).