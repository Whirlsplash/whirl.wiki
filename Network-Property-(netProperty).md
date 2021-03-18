## NET.worlds.network.netProperty
```java
package NET.worlds.network;

import java.io.IOException;

public class netProperty {
  protected int _propID;
  
  protected String _value;
  
  public netProperty() {
    this._propID = 0;
  }
  
  public netProperty(int p) {
    this._propID = p;
  }
  
  public netProperty(int p, String val) {
    assert val != null;
    this._propID = p;
    this._value = val;
  }
  
  public int property() {
    return this._propID;
  }
  
  public String value() {
    return this._value;
  }
  
  int packetSize() {
    if (this._value != null)
      return 2 + ServerOutputStream.utfLength(this._value); 
    return 0;
  }
  
  void parseNetData(ServerInputStream data) throws IOException {
    this._propID = data.readUnsignedByte();
    this._value = data.readUTF();
  }
  
  void send(ServerOutputStream o) throws IOException {
    o.writeByte(this._propID);
    o.writeUTF(this._value);
  }
  
  public String toString() {
    return String.valueOf(netCmds.getPropName(this._propID)) + "=" + this._value;
  }
}
```