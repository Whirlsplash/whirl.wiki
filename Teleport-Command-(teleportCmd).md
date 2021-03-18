## NET.worlds.network.teleportCmd
```java
package NET.worlds.network;

import NET.worlds.scape.Drone;
import NET.worlds.scape.Room;
import java.io.IOException;

public class teleportCmd extends receivedNetPacket {
  public static final byte TELEPORTCMD = 18;
  
  protected int _roomID;
  
  protected byte _exittype;
  
  protected byte _entrytype;
  
  protected short _x;
  
  protected short _y;
  
  protected short _z;
  
  protected short _direction;
  
  // ...
}
```