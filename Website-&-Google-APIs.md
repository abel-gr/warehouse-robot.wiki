A website has been created for this project in order to manage the stock of the warehouse where the swarm operates. Apart from this, you can also create orders for the robots manually or with your own voice.

To make possible some of the functionalities of this website, several _Google Cloud APIs_ have been used. To publish the web we have used the _Firebase Hosting_ service.

🌍 [_The WarehouseWorker Control Web_](https://warehousewaiter.web.app)

# Website features

The website offers a visual representation of the warehouse stock. As mentioned above, it also allows operators to create orders either manually with buttons and text dialogues or with their own voice.

![Website](../raw/master/website/screenshots/web_general.png)

The following diagram summarizes the modules of the warehouse website in a graphical way:

![Scheme](../raw/master/website/screenshots/cloud%20scheme.png)

## _Cloud Functions_

For the execution of the APIs, we decided to host their executions in Cloud Functions thanks to the [Cloud Functions API](https://cloud.google.com/functions/docs/reference/rest). This saved time and resources for the client. And on the other side, it made the coding easier, with this implementation we just needed to make a POST with the help of fetch() to the URL of the cloud function we wanted to execute.

![CloudFunctions](../raw/master/website/screenshots/cloud_functions.png)

## Create voice commands with the _Speech-to-Text API_

![VoicePrompts](../raw/master/website/screenshots/voice_%20prompts.png)

Orders for robots can be created with the voice using the voice prompts section. There you first select the language you are going to talk in because we pass that parameter to the [Speech to Text](https://cloud.google.com/speech-to-text) so it can do a proper transcription. Then you just click the start recording button and when you finish you click the stop one. 

![AudioEx](../raw/master/website/screenshots/audio_example.png)

An audio element will appear so you can listen to what you said. Under it, you have a cancel button in case you are not happy with the result. Next to it you also have the upload button, which will send the audio to the Speech to Text API.
Once the API is done, an alert will appear telling.

## Text processing with _Vertex AI_

The text is processed through the Vertex AI platform of Google Cloud to obtain the information about the order or the instruction that the operator wanted to give the robots with his voice.

![Dataset](../raw/master/website/screenshots/dataset.png)

![Dicc](../raw/master/website/screenshots/dicc.png)

![Tripl](../raw/master/website/screenshots/tripl.png)

![Tripl](../raw/master/website/screenshots/tripl_cod.png)

![Cod](../raw/master/website/screenshots/cod.png)

![Result](../raw/master/website/screenshots/result.png)

![Vertex AI](../raw/master/website/screenshots/model_pred.png)

## Store orders in the _Firebase Realtime Database_

Orders are stored in the [Firebase](https://firebase.google.com/?hl=en) Realtime Database so that they can be consulted and retrieved at any time from any device.

The following image shows the map of the warehouse, where each box is a shelf. The number to the left of each shelf represents the number of orders left uncollected by the robots on that shelf, and the number to the right of the dash is the total stock.

![Map](../raw/master/website/screenshots/map.png)

And here we can see a legend with the meaning of each color on the warehouse shelves:

![Legend](../raw/master/website/screenshots/legend.png)

## Creating manual orders for robots

Through a dialog with text inputs, as shown in the image below, the operator can also create orders manually.

![Legend](../raw/master/website/screenshots/manualOrder.png)

## Pending order list

There is also a convenient drop-down view with the different pending orders divided into each of the sections.

![Legend](../raw/master/website/screenshots/list.png)


###### _[BACK HOME](https://github.com/abel-gr/warehouse-robot/wiki)_
