## NET.worlds.network.NetUpdate
```java
package NET.worlds.network;

import NET.worlds.console.Console;
import NET.worlds.console.Gamma;
import NET.worlds.console.InternetConnectionDialog;
import NET.worlds.console.LoginWizard;
import NET.worlds.console.Main;
import NET.worlds.console.Window;
import NET.worlds.console.WorldsMarkPart;
import NET.worlds.core.IniFile;
import NET.worlds.core.RegKey;
import NET.worlds.core.RegKeyNotFoundException;
import NET.worlds.core.ServerTableManager;
import NET.worlds.core.Std;
import NET.worlds.scape.SendURLAction;
import NET.worlds.scape.World;
import java.io.DataInputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.PrintStream;
import java.text.MessageFormat;
import java.util.Date;
import java.util.StringTokenizer;
import java.util.Vector;

public class NetUpdate implements Runnable, RemoteFileConst {
  static final String VERSIONS = "upgrades.lst";
  
  static final String WORLDVERSIONS = "upgrades.lst";
  
  static final String SERVER = "upgradeServer";
  
  static final String RESTARTCMD = "WorldsPlayer.exe";
  
  static final String WORLDCURVER = "\\ver.txt";
  
  static final String UPGRADER = ".\\bin\\gdkup.exe";
  
  static final String SCRIPTFILE = "updates.lst";
  
  static final String LANGUAGES = "languages.lst";
  
  // ...
```