## NET.worlds.network.WorldServer
```java
package NET.worlds.network;

import java.io.IOException;

public class roomIDReqCmd extends netPacket {
  // ...

  private static final int STATE_DEAD = -1;
  
  protected static final int STATE_PRECONNECTED = 0;
  
  private static final int STATE_AUTHPROMPT = 1;
  
  private static final int STATE_AUTHREPLY = 2;
  
  protected static final int STATE_INITIALIZING = 3;
  
  private static final int STATE_CONNECTING = 4;
  
  private static final int STATE_XMIT_PROPREQ = 5;
  
  private static final int STATE_RCV_PROPS = 6;
  
  protected static final int STATE_XMIT_SI = 7;
  
  static final int STATE_RCV_SI_ACK = 8;
  
  static final int STATE_XMIT_AI = 9;
  
  static final int STATE_RCV_AI_ACK = 10;
  
  static final int STATE_XMIT_PROPS = 11;
  
  static final int STATE_MAINLOOP = 12;
  
  private static final int STATE_XMIT_AE = 13;
  
  private static final int STATE_RCV_AE_ACK = 14;
  
  private static final int STATE_XMIT_SE = 15;
  
  static final int STATE_RCV_SE_ACK = 16;
  
  static final int STATE_DETACHING = 17;
  
  static final int STATE_DISCONNECTED = 18;
  
  static final int STATE_SLEEPING = 19;
  
  // ...
}
```