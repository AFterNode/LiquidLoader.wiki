## How to setup a plugin development environment

1. Create an project with Gradle or Maven

(Optional) Setup an Minecraft Forge workspace (Use the Minecraft 1.12.2)

2. Download the LiquidLoader from [Releases](https://github.com/AFterNode/LiquidLoader/releases/)

3. Add the LiquidLoader as an dependency of your project

4. Create an plugin main class

```java
package com.yourname.pluginname;

import cn.afternode.liquidloader.Plugin;

public class PluginMain extends Plugin{

}

```

5. Create an plugin.yml
```yaml
name: PluginName
author: YourName
version: PluginVersion
main: com.yourname.pluginname.PluginMain
```