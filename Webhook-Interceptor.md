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
