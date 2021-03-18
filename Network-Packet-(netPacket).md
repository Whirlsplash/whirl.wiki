## NET.worlds.network.netPacket
```java
package NET.worlds.network;

import NET.worlds.console.StatNetMUNode;
import java.io.IOException;

public abstract class netPacket {
  protected ObjID _objID;
  
  protected int _commandType;
  
  public netPacket(ObjID id, int cmd) {
    if (id != null) {
      this._objID = id;
    } else {
      this._objID = new ObjID(1);
    } 
    this._commandType = cmd;
  }
  
  public netPacket() {
    this._objID = new ObjID(1);
  }
  
  public int msgID() {
    return this._commandType;
  }
  
  int packetSize() {
    return 2 + this._objID.packetSize();
  }
  
  public String toString(WorldServer serv) {
    return (new Integer(this._commandType)).toString();
  }
  
  void send(ServerOutputStream o) throws IOException {
    int packetsize = packetSize();
    if (packetsize >= 256 && o.getVersion() <= 24)
      throw new PacketTooLargeException(); 
    StatNetMUNode netStat = StatNetMUNode.getNode();
    netStat.addBytesSent(packetsize);
    netStat.addPacketsSent(1);
    assert this._commandType > 0;
    if (packetsize >= 128 && o.getVersion() > 24) {
      o.writeByte(128 + packetsize / 256);
      o.writeByte(packetsize & 0xFF);
    } else {
      o.writeByte(packetsize);
    } 
    this._objID.send(o);
    o.writeByte(this._commandType);
  }
}
```