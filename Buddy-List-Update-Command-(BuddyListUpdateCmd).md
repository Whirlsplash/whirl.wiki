## NET.worlds.network.BuddyListUpdateCmd
```java
package NET.worlds.network;

import java.io.IOException;

public class BuddyListUpdateCmd extends netPacket {
  public static final byte BUDDYLISTUPDATECMD = 29;
  
  private String buddy;
  
  private int add;
  
  public BuddyListUpdateCmd(String buddy, int add) {
    super(null, 29);
    this.buddy = buddy;
    this.add = add;
  }
  
  int packetSize() {
    return super.packetSize() + ServerOutputStream.utfLength(this.buddy) + 2;
  }
  
  void send(ServerOutputStream o) throws IOException {
    super.send(o);
    o.writeUTF(this.buddy);
    o.writeByte(this.add);
  }
  
  public String toString(WorldServer serv) {
    return "BUDDYLISTUPDATE  " + this.buddy + " " + this.add;
  }
}
```