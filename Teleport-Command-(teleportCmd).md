## NET.worlds.network.teleportCmd
```java
package NET.worlds.network;

import NET.worlds.scape.Drone;
import java.io.IOException;

public class shortLocCmd extends receivedNetPacket {
  public static final byte SHORTLOCCMD = 4;
  
  protected byte _dx;
  
  protected byte _dy;
  
  protected byte _ddirection;
  
  // ...
}
```