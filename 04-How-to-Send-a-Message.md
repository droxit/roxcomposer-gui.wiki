Once you have a pipeline ready for processing after [Building the Pipeline](https://github.com/droxit/ROXcomposer-gui/wiki/03-How-to-Build-a-Pipeline), you will want to actually send data and see what happens to it.

### Where to Send

To send information to your pipeline navigate to the pipeline.

![your finished pipeline](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/How_to_send_a_message-open_pipeline.png)

Now, because we implemented the labelizer ourselves we know that it expects the input data to be json formatted:

```
{
    "document": "some string that should be labeled"
}
```

This is not a restriction that applies to every service, keep in mind that the message could be any string. \
If you are handling large amount of data the message might be a filepath to the file that should be processed, or a url to a webpage. \
You can get creative in how your pipeline communicates - you can even interrupt the native message handling by calling the ... function and implementing it yourself  **!!!Sebastian fragen!!!**.

Now let's send the message "I like tomatoes" and see what happens with it in our labelizer

![send the message](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/How_to_send_a_message-send.png)

### Monitoring

To observe what happens with information inside a service we have **logging**. \
The labelizer produces logs at two points in the pipeline: once when the message is received, to state what the message was, and once at dispatch to show what happened to the message:

```python
self.logger.info("received message: {} ".format(msg))
```
and
```python
self.logger.info("dispatching message: {}".format(dispach_msg))
```

You could of course log any number of intermittent steps.

To view these logs, navigate to the logs page:

![logs](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_send_a_message-logs.png)

Now we can observe what happened to the message: it receives the labels "fruit" and "red". If an error had occurred we could also see it here.


### Message Status

Lastly, you can see the status of a message in the messages page. Each message will have its own card here indicating whether it is being processed, has already been finalized or exited with an error.

![message status](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_send_a_message-messages.png)

With this you can observe at which point in the pipeline the processing is currently happening or if your message has been lost in limbo because the last service it visited failed to process it correctly. You can also see how long the processing took so far and when the message was sent originally.

To view this additional information simply click on the message card and an information window will unfold beneath it:

![message status](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/how_to_send_a_message-messages2.png)


### Further Information

Congratulations! You have completed the tutorial on how to use the ROXcomposer and wrote your first service! \
See [How to Contribute]() if you would like to add functionality or report a bug. 
