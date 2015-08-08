AWTomation Framework needs to be registered to the application it aims to control.  To accomplish this, the best way is to insert the following line into the start up code for the main form : 

```java
RemoteService.getInstance().StartRemoteService();
```
This should start the remote service.