# Routing manager communication flow

## Initial tokens are sent to RoutingManager ![](Slide3.PNG)

## RoutingManager sends initial Routing Tables ![](Slide4.PNG)

### Push BoardReader generates Fragment, sends to designated EventBuilder. EventBuilder sends request to all BoardReaders ![](Slide5.PNG)

### Pull BoardReader sends Fragment completing event and causing new token to be sent to RoutingManager ![](Slide6.PNG)

### Updated tables are sent periodically by RoutingManager using received tokens while data flow proceeds ![](Slide7.PNG)

### All communication paths ![](Slide8.PNG)
