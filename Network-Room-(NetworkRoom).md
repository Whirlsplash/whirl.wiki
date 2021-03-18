## NET.worlds.network.NetworkRoom
```java
package NET.worlds.network;

import NET.worlds.console.Console;
import NET.worlds.core.IniFile;
import NET.worlds.core.Std;
import NET.worlds.scape.Room;
import NET.worlds.scape.RoomSubscribeInfo;
import NET.worlds.scape.World;

public class NetworkRoom implements NetworkObject, ConnectionWaiter {
  private static final int STATE_DISCONNECTED = 0;
  
  private static final int STATE_CONNECTING = 1;
  
  private static final int STATE_GETTINGROOMID = 2;
  
  private static final int STATE_CONNECTED = 3;
  
  private static final int STATE_SUBSCRIBED = 4;
  
  // ...
}
```