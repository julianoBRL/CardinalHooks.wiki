This page explains how to receive what's being registered, unregistered, events/webhooks that are being called among others.<br>

### Explanation

`@WebhookInterceptor` This annotation is required to register the class as an Interceptor.<br>
`implements Winterceptor` This implementation is required to have access to the methods when they are fired.<br>

<hr>

### Example code

```
@WebhookInterceptor
public class DemoInterceptor implements Winterceptor {

	@Override
	public void onRegister(WebHook evt) {}

	@Override
	public void onUnregister(String id, String event) {}

	@Override
	public void onEventTriggered(String eventname, Object evt) {}

	@Override
	public void onSendingMensage(WebHook webhook, Object msg) {}

	@Override
	public void onCallerSuccess(WebHook webhook) {}

	@Override
	public void onCallerFail(WebHook webhook) {}

}
```


<hr>

### Methods explanation
<br>

|      Methods       | Description       |
|:--------------------------:|:---------:|
`onRegister(WebHook evt)`| Called when a webhook is being/trying to register.<br>
`void onUnregister(String id, String event)`| Called when a webhook is being/trying to unregister.<br>
`onEventTriggered(String eventname, Object evt)`| Called when an event that has a registered webhook is called.<br>
`onSendingMensage(WebHook webhook, Object msg)`| Called when a webhook is being activated and the object is being sent.<br>
`onCallerSuccess(WebHook webhook)`| Called when a webhook is successfully activated and returns status 200.<br>
`onCallerFail(WebHook webhook)`| Called when a webhook is called and fails returning status other than 200-299 range.