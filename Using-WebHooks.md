This page explains how to create, monitor and enable web hooks in your application.<br><br>

### Enabling webhooks:

``@EnableWebhooks``

To enable webhooks in your program the above annotation must be present along with the `@SpringBootApplication` annotation.

This annotation initializes the webhook systems and exposes 2 endpoints that are used to register and unsubscribe webhooks

<hr>

### Events:

Events must be registered before they can be used and must have an object that they will transmit.<br>
My recommendation is that they should be started together with the program via the `@bean` annotation<br> and be destroyed together with the application with the `@PreDestroy` annotation. 

	@Bean
	protected void InitializeEvents() throws EventNotExists, EventNameExists {
		EventManager.registerEvent(<EVENT NAME: String>, <OBJECT: class>);
	}

	@PreDestroy
	protected void UninitializeEvents() throws EventNotExists, EventNameExists {
		EventManager.unregisterEvent(<EVENT NAME: String>);
	}

<hr>

### Register endpoint:
     endpoint: /wehooks
     type: POST
     Request Body:
         {
            "endpoint": "<URL>",
            "requestType": "<GET|POST|PUT|DELETE>",
            "eventName": "<EVENT NAME>"
        }
     Response:
        {
           "status": "Done",
           "id": "<REGISTRED WEBHOOK ID>"
        }

<hr>

### Unregister endpoint:
     endpoint: /wehooks
     type: DELETE
     Request parameters:
         id=<REGISTRED WEBHOOK ID>
         event=<EVENT NAME>
     Response:
        {
           "status": "Deleted",
           "id": "<REGISTRED WEBHOOK ID>",
           "event": "<EVENT NAME>"
        }

