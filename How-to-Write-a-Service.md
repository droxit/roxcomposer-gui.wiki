This tutorial will teach you how to write your own service. We will implement a labelizer that receives documents and labels it with a topic (e.g. "I like tomatoes" might receive the labels "fruit" and "red"). 

### BaseService

To begin with, each service derives from `BaseService` and needs to implement the `on_message` method.

```python3
from roxcomposer import base_service


class YourService(base_service.BaseService):
    def __init__(self, params=None):
        super().__init__(params)

    def on_message(self, msg, msg_id):
        return self.dispatch(msg)

```

The constructor's `params` object is important to initialize the service with its proper parameters. It is implemented as a dictionary containing all necessary information to run the service. That's mainly port and IP address on which the service should be reached. You can easily set this parameters using the GUI. See [How to Use a Service]() for details.

With the `on_message()` function, you are able to define what should happen to a received message before dispatching it to the following services in the pipeline. The `msg` parameter is simply a string containing any information you like, whereas `msg_id` contains its unique identifier. 

### Let's Write a Labelizer!

Now, let's write our Labelizer service, which labels an incoming message. For this example, we assume it is a JSON-formatted string that contains the parameter `document`. Note however, that the message is simply a string and can have any structure you would prefer.  

First, it is nice to set some default parameters if none were provided. Parameters include the name (which is a unique identifier), the ip and port on which the service will be running, and some logging information like the file the log should be written to, and the logging level at which logs should be written to the file.

```python3
from roxcomposer import base_service


class Labelizer(base_service.BaseService):
    def __init__(self, params=None):
        self.filepath = "labeled_words.json"
        if params is None:
            params = {
                "ip": "127.0.0.1",
                "port": 4010,
                "name": "labelizer",
                "logging": {
                    "filename": "pipeline.log",
                    "level": "DEBUG"
                }
            }
        super().__init__(params)
        if 'filepath' in params:
            self.filepath = params['filepath']

    def on_message(self, msg, msg_id):
        pass
```

Nice, now the Labelizer will have some default parameters to fall back to, if the user fails to provide them!
If you are working with the GUI, however, this will not be necessary as the services are retrieved locally from the "service JSONs" that contain these parameters. Upon creation of a new service you will have to add such a json in the GUI ([Create a service](https://github.com/droxit/ROXcomposer-gui/wiki/Services#2---create-new-service)) and provide these parameters.

Also note that the Labelizer has a filepath parameter that leads to the file where our labels and their associated words are listed.

### Message Handling

Of course we need to do something with the message we receive. Here, we assume that the message has the following structure (but it could be a string containing anything):
```
{
    "document": "I like tomatoes"
}
```

Then, the `on_message` method might look like this:

```python3
    def on_message(self, msg, msg_id):
        label_data = self.get_label_data() # get the labels and their associated terms
        dispatch_msg = msg
        self.logger.info("received message: {} ".format(msg))

        try:
            dispach_msg = json.loads(msg) # create a json object from the message string
            document = dispach_msg["document"] # read the document that should be labeled
            dispach_msg["labels"] = []
            
            # check all labels, if any term matches: label the document 
            for item in label_data: 
                term = label_data[item]["term"]
                label = label_data[item]["label"]
                if term in document:
                    dispach_msg["labels"].append(label)

            dispach_msg = json.dumps(dispach_msg) # convert back to string

        except json.decoder.JSONDecodeError:
            self.logger.error("could not read incoming message as json: {}".format(msg))

        self.logger.info("dispatching message: {}".format(dispach_msg))
        return self.dispatch(dispach_msg)
```

Now we have labeled the document with appropriate topics (hopefully) and have provided some logs in case something goes wrong, to see what the received message looks like, and to see how the document was labeled.

Here is the `get_label_data` function that the `on_message` function uses:

```python3
    def get_label_data(self):
        try:
            with open(self.filepath) as f:
                label_data = json.load(f)
                f.close()
                return label_data
        except FileNotFoundError:
            self.logger.error("could not find file {}".format(self.filepath))
```

### Add to Library

The last step is to add our Labelizer to the python ROXcomposer library (`python/site-packages/roxcomposer/tests/classes`) so that the ROXcomposer can find it.


### Full Code


```python3
import json
from roxcomposer import base_service


class Labelizer(base_service.BaseService):
    def __init__(self, params=None):
        self.filepath = "labeled_words.json"
        if params is None:
            params = {
                "ip": "127.0.0.1",
                "port": 4010,
                "name": "labelizer",
                "logging": {
                    "filename": "pipeline.log",
                    "level": "DEBUG"
                }
            }
        super().__init__(params)
        if 'filepath' in params:
            self.filepath = params['filepath']

        self.msg = ''
        self.listen()

    def on_message(self, msg, msg_id):
        self.msg = msg
        self.logger.info("received message: {} ".format(msg))

        label_data = self.get_label_data() # get the labels and their associated terms
        dispatch_msg = msg

        try:
            dispach_msg = json.loads(msg) # create a json object from the message string
            document = dispach_msg["document"] # read the document that should be labeled
            dispach_msg["labels"] = []
            
            # check all labels, if any term matches: label the document 
            for item in label_data: 
                term = label_data[item]["term"]
                label = label_data[item]["label"]
                if term in document:
                    dispach_msg["labels"].append(label)

            dispach_msg = json.dumps(dispach_msg) # convert back to string

        except json.decoder.JSONDecodeError:
            self.logger.error("could not read incoming message as json: {}".format(msg))

        self.logger.info("dispatching message: {}".format(dispach_msg))
        return self.dispatch(dispach_msg)


    def get_label_data(self):
        try:
            with open(self.filepath) as f:
                label_data = json.load(f)
                f.close()
                return label_data
        except FileNotFoundError:
            self.logger.error("could not find file {}".format(self.filepath))
```
