# Website features

The warehouse website allows operators to create orders manually with buttons and text dialogues, as well as with their own voice. The web is stored on Firebase Hosting.

![Website](../raw/main/website/screenshots/web_general.png)

The following diagram summarizes the modules of the warehouse website in a graphical way:

![Scheme](../raw/main/website/screenshots/cloud%20scheme.png)

## Create voice commands with the speech-to-text API

Orders for robots can be created with the voice using the record button. Audio is converted to text using Google's Speech to text API.

TODO: añadir imagenes de la UI de crear con voz

The operator can select the language in which he is speaking from a drop-down list.

## Translation of orders from any language with Google Translation API

Once the audio has been converted to text, if it is not in English because they have spoken in another language, it is automatically translated using Google Translation API.

## Text processing with AI platform

The text in English is processed through the AI platform of Google Cloud to obtain the information about the order or the instruction that the operator wanted to give the robots with his voice.

## Store orders in the Firebase Realtime Database

Orders are stored in the Firebase Realtime Database so that they can be consulted and retrieved at any time from any device.

The following image shows the map of the warehouse, where each box is a shelf. The number to the left of each shelf represents the number of orders left uncollected by the robots on that shelf, and the number to the right of the dash is the total stock.

![Map](../raw/main/website/screenshots/map.png)

And here we can see a legend with the meaning of each color on the warehouse shelves:

![Legend](../raw/main/website/screenshots/legend.png)

## Creating manual orders for robots

Through a dialog with text inputs, as shown in the image below, the operator can also create orders manually.

![Legend](../raw/main/website/screenshots/manualOrder.png)

## Pending order list

There is also a convenient drop-down view with the different pending orders divided into each of the sections.

![Legend](../raw/main/website/screenshots/list.png)


###### _[BACK HOME](https://github.com/abel-gr/warehouse-robot/wiki)_
