## NET.worlds.network.netData
```java
package NET.worlds.network;

import java.io.DataInputStream;
import java.io.IOException;
import java.io.UTFDataFormatException;

class netData {
  private byte[] _data;
  
  private int _packetSize;
  
  private int _offset;
  
  public netData(DataInputStream in) {
    try {
      this._packetSize = in.readUnsignedByte();
      this._data = new byte[256];
      in.readFully(this._data, 1, this._packetSize - 1);
      this._data[0] = (byte)this._packetSize;
    } catch (Exception e) {
      this._data = null;
      this._packetSize = 0;
    } 
    this._offset = 1;
  }
  
  public final int packetSize() {
    return this._packetSize;
  }
  
  public final boolean isEmpty() {
    return (this._offset >= this._packetSize);
  }
  
  public final byte getByte() {
    assert this._offset < this._packetSize;
    return this._data[this._offset++];
  }
  
  public final short getShort() {
    assert this._offset < this._packetSize;
    assert this._offset + 1 < this._packetSize;
    short retVal = (short)(this._data[this._offset] << 8 | this._data[this._offset + 1] & 0xFF);
    this._offset += 2;
    return retVal;
  }
  
  public String getUTFString(int utflen) {
    char[] str = new char[utflen];
    int count = 0;
    int strlen = 0;
    try {
      while (count < utflen) {
        int char2, char3, c = getByte() & 0xFF;
        switch (c >> 4) {
          case 0:
          case 1:
          case 2:
          case 3:
          case 4:
          case 5:
          case 6:
          case 7:
            count++;
            str[strlen++] = (char)c;
            continue;
          case 12:
          case 13:
            count += 2;
            if (count > utflen)
              throw new UTFDataFormatException(); 
            char2 = getByte() & 0xFF;
            if ((char2 & 0xC0) != 128)
              throw new UTFDataFormatException(); 
            str[strlen++] = (char)((c & 0x1F) << 6 | char2 & 0x3F);
            continue;
          case 14:
            count += 3;
            if (count > utflen)
              throw new UTFDataFormatException(); 
            char2 = getByte() & 0xFF;
            char3 = getByte() & 0xFF;
            if ((char2 & 0xC0) != 128 || (char3 & 0xC0) != 128)
              throw new UTFDataFormatException(); 
            str[strlen++] = 
              (char)((c & 0xF) << 12 | (char2 & 0x3F) << 6 | (char3 & 0x3F) << 0);
            break;
        } 
        throw new UTFDataFormatException();
      } 
    } catch (IOException e) {
      System.err.println("Exception: " + e.getMessage());
      e.printStackTrace();
      assert false;
    } 
    return new String(str, 0, strlen);
  }
}
```