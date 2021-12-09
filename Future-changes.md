In future versions, it will be possible to manage events and webhooks through the following 4 functions that can be called from any part of your program:

```
EventManager.registerEvent(<Event Name: String>,<Event Type Ex: String.class>);
EventManager.callEvent(<Event Name: String>,<object to be sent of the same type as the event>);
EventManager.registerListener(<Event Name: String>,<New Listener>);
EventManager.unregisterEvent(<Event Name: String>);

WebhookManager.registerHook(<Webhook Name: String>,<Event Name: String>);
WebhookManager.unregisterHook(<Webhook Name: String>);
```

##### Example code:

```
EventManager.registerEvent("DataCreatedEvent", String.class);

EventManager.callEvent("DataCreatedEvent", "I'm being sent to listeners");

EventManager.registerListener("DataCreatedEvent", 

    new Listener() {
	@Override
	public void EventOccurred(String evt) {
		System.out.println("EventOccurred!!!");
	}	
   };

);

EventManager.unregisterEvent("DataCreatedEvent");

WebhookManager.registerHook("DataCreatedHook","DataCreatedEvent");
WebhookManager.unregisterHook("DataCreatedHook");
```

Through these 4 functions both webhooks and events will be easier to implement and manage.