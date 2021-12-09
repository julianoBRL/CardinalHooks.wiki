This page explains how to create, monitor and enable web hooks in your application.<br><br>
These webhooks use the events seen in the previous chapter, if you haven't, please see how custom events work before viewing this page

#### Example code:

```
@RestController
@RequestMapping("/DataCreatedEvent")
public class DataCreatedEventWebHooks extends DataCreatedEvent implements HooksController<DataCreatedEvent, DataCreatedEventListener> {

}
```
<hr>

#### Explanation:

```
@RestController
@RequestMapping("/DataCreatedEvent")
```
These annotations define the class as a spring boot endpoint and are required.

```
public class DataCreatedEventWebHooks extends DataCreatedEvent implements HooksController<DataCreatedEvent, DataCreatedEventListener>
```
The `extends DateCreatedEvent` is only required to use the **fireDataCreatedEvent** function which is used to trigger the custom event.<br>

`implements HooksController<DataCreatedEvent, DataCreatedEventListener>` starts the controller initializing all endpoints for registration and unregistration of endpoints that will be called after the event that is fired indicated by the `<DataCreatedEvent, DataCreatedEventListener>` these 2 attributes are created during the creation of a custom event.


<hr>

#### Exposed endpoints:

##### register:
The registration endpoint is the POST type endpoint automatically created by the `@RequestMapping("/DataCreatedEvent")` annotation and receives a json in the request body in the following format:

```
{
     "endpoint": "http://localhost:8081/demo",
     "requestType": "POST"
}
```

The **endpoint** is the url that will be called when the webhook is fired and the associated event object will be sent to the webhook it belongs to.
The **requestType** is the type of request that will be made to the endpoint, which can be: (GET,POST,PUT and DELETE).
And as a response the body will show a number that refers to the registered webhook id.

##### unregister:
The unregistration endpoint is the DELETE type endpoint automatically created by the `@RequestMapping("/DataCreatedEvent")` it needs to be sent together with the id parameter that refers to the id of the webhook you want to unregister
