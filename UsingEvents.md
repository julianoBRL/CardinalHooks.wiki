On this page we will see how to create and use custom events.

#### Example code:

```
public class DataCreatedEvent extends Cevent{
	
	public class DataCreatedEventObject extends CeventObject {
		private static final long serialVersionUID = 1L;
		public DataCreatedEventObject(Object source) {
			
			super(source);
		}
	}
	
	public interface DataCreatedEventListener extends CeventListener{}
	
	protected void fireDataCreatedEvent(CeventObject evt) {
		super.fireCevent(evt);
	}
	
}
```
<hr>

#### Explanation:

custom events consist of 3 important parts for their correct functioning:

##### Cevent:
Cevent is the event itself, it has 2 functions that are inherited: **addListener** and **removeListener**. <br>
These 2 functions receive as parameters a listener which in the case of the example code above would be a **DataCreatedEventListener**.

##### CeventObject:
CeventObject is the object that will be passed to all listeners, it can be customized to be any type of object.

##### CeventListener:
CeventListener just like the name says. It is possible to receive the CeventObject that was transmitted.<br><br>

Extending the objects above it is possible to create custom events already with the managers and everything configured.

<hr>

#### Future changes:
In future versions, it will be possible to manage events through the following 4 functions that can be called from any part of your program:

```
Cevent.registerEvent(<Event Name: String>,<Enable WebHooks: Boolean>,<Event Type Ex: String.class>);
Cevent.callEvent(<Event Name: String>,<object to be sent of the same type as the event>);
Cevent.registerListener(<Event Name: String>,<New Listener>);
Cevent.unregisterEvent(<Event Name: String>);
```

##### Example code:

```
Cevent.registerEvent("DataCreatedEvent", false, String.class);

Cevent.callEvent("DataCreatedEvent", "I'm being sent to listeners");

Cevent.registerListener("DataCreatedEvent", 

    new Listener() {
	@Override
	public void EventOccurred(String evt) {
		System.out.println("EventOccurred!!!");
	}	
   };

);

Cevent.unregisterEvent("DataCreatedEvent");
```
