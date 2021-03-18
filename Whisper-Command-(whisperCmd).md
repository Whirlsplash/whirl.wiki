## NET.worlds.network.whisperCmd
```java
package NET.worlds.network;

import NET.worlds.console.Console;
import NET.worlds.console.FriendsListPart;
import NET.worlds.console.MuteListPart;
import NET.worlds.scape.WorldScriptManager;
import java.text.MessageFormat;

public class whisperCmd extends textCmd {
  public static final byte WHISPERCMD = 17;
  
  public whisperCmd() {
    this._commandType = 17;
  }
  
  public whisperCmd(String who, String text) {
    super(text);
    WorldScriptManager.getInstance().onConversation(who, text);
    this._commandType = 17;
    this._objID = new ObjID(who);
  }
  
  // ...
}
```