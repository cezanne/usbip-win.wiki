## Handling abortive disconnection

_This feature is not released yet. Only at master branch._

usbip.exe and usbipd.exe can clean up a usbip session when a peer goes away due to network failure or system error.
Abortive disconnection is detected by utilizing TCP KEEPALIVE packet. If you want to set 3 seconds timeout, set a shell variable, KEEPALIVE_TIMEOUT as follows: 

```
CMD> set KEEPALIVE_TIMEOUT=3
CMD> usbip.exe or usbipd.exe ...
```