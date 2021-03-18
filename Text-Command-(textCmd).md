## NET.worlds.network.textCmd
```java
import NET.worlds.scape.Drone;
import NET.worlds.scape.Pilot;
import NET.worlds.scape.PosableDrone;
import java.io.IOException;

public class textCmd extends receivedNetPacket {
  public static final byte TEXTCMD = 14;
  
  protected ObjID _senderID;
  
  protected String _text;
  
  // ...
}
```