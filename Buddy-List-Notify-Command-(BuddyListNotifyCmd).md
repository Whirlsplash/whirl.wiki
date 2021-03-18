## NET.worlds.network.BuddyListNotifyCmd
```java
package NET.worlds.network;

import NET.worlds.console.FriendsListPart;
import java.io.IOException;

public class BuddyListNotifyCmd extends receivedNetPacket {
  public static final byte BUDDYLISTNOTIFYCMD = 30;
  
  protected String buddyName;
  
  protected int loggedOn;
  
  // ...
}
```