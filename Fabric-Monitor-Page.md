The "Fabric Monitor" page enables the invocation of DXL services and sending/receiving DXL events via a graphical interface.

![](images/fabricmonitor.png"><img src="images/fabricmonitor.png)

The fabric monitor page is broken into four distinct sections which are detailed below.

### Services

The "Services" portion (upper-left) of the fabric monitor displays DXL services that are currently available on the DXL fabric. Double-clicking on a service will display details about the service. Expanding a service displays all of the request topics that are associated with the service. 

Clicking on an individual request topic will populate the [Send Message](#send-message) portion of the fabric monitor display.

### Send Message

The "Send Message" portion (upper-right) of the fabric monitor contains a form that is used to publish messages to the DXL fabric. The "Type" field can be used to select the type of message to send (request or event). The "Topic" field is used to specify the topic to publish the message on. The "Payload" field is used to specify the information to send as part of the message. Clicking the "Send Message" button will publish the message to the fabric.

### Subscriptions

The "Subscriptions" portion (lower-left) is used to subscribe to event topics on the DXL fabric. Clicking the "Add" button will add a new subscription entry in the table below and prompt for the topic to subscribe to. The "Minus" button to the right of each topic in the table can be used to remove the subscription.

### Received Messages

The "Received Messages" table (lower-right) displays messages that have been received from the DXL fabric. These messages can be responses to request messages that have been sent via the [Send Message](#send-message) form as well as events that have been subscribed to via the [Subscriptions](#subscriptions) portion of the display. 

Double-clicking on an individual message will display details about the message. The "Filter by Type" toggle buttons can be used to filter the types of messages that are displayed in the table (events, responses, or errors).