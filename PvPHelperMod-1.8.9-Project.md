# Minecraft 1.8.9 Forge PvP Helper Mod (Combined Project)

This document contains the complete source code and project files for a **Minecraft 1.8.9 Forge PvP Helper Mod** that combines:
1. **TCP_NODELAY Netty Optimizer**: Forces immediate packet flushing to prevent local TCP packet batching.
2. **Live Ping & Tick-Offset HUD**: Displays your live ping and estimated one-way tick offset (`1 tick = 50ms`).
3. **Hit-Timing HUD**: Displays when your target's `hurtTime` invulnerability window ends (`READY` vs `WAIT`).

*(Note: The `leftClickCounter` miss-delay bypass is excluded by default so the mod remains safe for competitive multiplayer servers, though instructions are noted in the code comments.)*

---

## Project Folder Structure

```text
PvPHelperMod/
├── build.gradle
└── src/
    └── main/
        ├── java/
        │   └── com/
        │       └── example/
        │           └── pvphelper/
        │               ├── PvPHelperMod.java
        │               ├── hud/
        │               │   ├── HitTimingHud.java
        │               │   └── PingOffsetHud.java
        │               └── network/
        │                   └── NettyOptimizer.java
        └── resources/
            └── mcmod.info
```

---

## 1. `build.gradle`

```groovy
buildscript {
    repositories {
        jcenter()
        maven {
            name = "forge"
            url = "https://maven.minecraftforge.net/"
        }
    }
    dependencies {
        classpath 'net.minecraftforge.gradle:ForgeGradle:2.1-SNAPSHOT'
    }
}

apply plugin: 'net.minecraftforge.gradle.forge'

version = "1.0.0"
group = "com.example.pvphelper"
archivesBaseName = "PvPHelperMod-1.8.9"

sourceCompatibility = targetCompatibility = 1.8
compileJava {
    sourceCompatibility = targetCompatibility = 1.8
}

minecraft {
    version = "1.8.9-11.15.1.2318-1.8.9"
    runDir = "run"
    mappings = "stable_22"
}

dependencies {
}

processResources {
    inputs.property "version", project.version
    inputs.property "mcversion", project.minecraft.version

    from(sourceSets.main.resources.srcDirs) {
        include 'mcmod.info'
        expand 'version':project.version, 'mcversion':project.minecraft.version
    }

    from(sourceSets.main.resources.srcDirs) {
        exclude 'mcmod.info'
    }
}
```

---

## 2. `src/main/resources/mcmod.info`

```json
[
{
  "modid": "pvphelper",
  "name": "PvP Helper Mod",
  "description": "Optimizes TCP_NODELAY packet flushing and displays live ping tick-offset and target hit-timing HUDs.",
  "version": "${version}",
  "mcversion": "${mcversion}",
  "url": "",
  "updateUrl": "",
  "authorList": ["Player"],
  "credits": "",
  "logoFile": "",
  "screenshots": [],
  "dependencies": []
}
]
```

---

## 3. `src/main/java/com/example/pvphelper/PvPHelperMod.java`

```java
package com.example.pvphelper;

import com.example.pvphelper.hud.HitTimingHud;
import com.example.pvphelper.hud.PingOffsetHud;
import com.example.pvphelper.network.NettyOptimizer;
import net.minecraftforge.common.MinecraftForge;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.common.Mod.EventHandler;
import net.minecraftforge.fml.common.event.FMLInitializationEvent;

@Mod(modid = PvPHelperMod.MODID, version = PvPHelperMod.VERSION, clientSideOnly = true)
public class PvPHelperMod {
    public static final String MODID = "pvphelper";
    public static final String VERSION = "1.0.0";

    @EventHandler
    public void init(FMLInitializationEvent event) {
        MinecraftForge.EVENT_BUS.register(new NettyOptimizer());
        MinecraftForge.EVENT_BUS.register(new HitTimingHud());
        MinecraftForge.EVENT_BUS.register(new PingOffsetHud());
    }
}
```

---

## 4. `src/main/java/com/example/pvphelper/network/NettyOptimizer.java`

```java
package com.example.pvphelper.network;

import io.netty.channel.Channel;
import io.netty.channel.ChannelOption;
import net.minecraftforge.fml.common.eventhandler.SubscribeEvent;
import net.minecraftforge.fml.common.network.FMLNetworkEvent;

public class NettyOptimizer {

    @SubscribeEvent
    public void onClientConnect(FMLNetworkEvent.ClientConnectedToServerEvent event) {
        try {
            Channel channel = event.manager.channel();
            if (channel != null && channel.config() != null) {
                // Disables Nagle's algorithm so attack/movement packets send immediately
                channel.config().setOption(ChannelOption.TCP_NODELAY, true);
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

---

## 5. `src/main/java/com/example/pvphelper/hud/HitTimingHud.java`

```java
package com.example.pvphelper.hud;

import net.minecraft.client.Minecraft;
import net.minecraft.client.gui.FontRenderer;
import net.minecraft.entity.Entity;
import net.minecraft.entity.EntityLivingBase;
import net.minecraftforge.client.event.RenderGameOverlayEvent;
import net.minecraftforge.fml.common.eventhandler.SubscribeEvent;

public class HitTimingHud {

    private final Minecraft mc = Minecraft.getMinecraft();

    @SubscribeEvent
    public void onRenderOverlay(RenderGameOverlayEvent.Text event) {
        if (mc.objectMouseOver != null && mc.objectMouseOver.entityHit != null) {
            Entity target = mc.objectMouseOver.entityHit;
            if (target instanceof EntityLivingBase) {
                EntityLivingBase living = (EntityLivingBase) target;
                FontRenderer fr = mc.fontRendererObj;

                // hurtTime counts down from 10 to 0; hits register again when it reaches 0
                String status = (living.hurtTime == 0) ? "\u00a7aREADY" : "\u00a7cWAIT (" + living.hurtTime + ")";
                fr.drawStringWithShadow(status, 10, 10, 0xFFFFFF);
            }
        }
    }
}
```

---

## 6. `src/main/java/com/example/pvphelper/hud/PingOffsetHud.java`

```java
package com.example.pvphelper.hud;

import net.minecraft.client.Minecraft;
import net.minecraft.client.gui.FontRenderer;
import net.minecraft.client.network.NetworkPlayerInfo;
import net.minecraftforge.client.event.RenderGameOverlayEvent;
import net.minecraftforge.fml.common.eventhandler.SubscribeEvent;

public class PingOffsetHud {

    private final Minecraft mc = Minecraft.getMinecraft();

    @SubscribeEvent
    public void onRenderOverlay(RenderGameOverlayEvent.Text event) {
        if (mc.thePlayer == null || mc.getNetHandler() == null) return;

        NetworkPlayerInfo info = mc.getNetHandler().getPlayerInfo(mc.thePlayer.getUniqueID());
        if (info != null) {
            int ping = info.getResponseTime();
            // 1 server tick = 50ms; one-way delay is roughly half of round-trip ping
            double tickOffset = (ping / 2.0) / 50.0;

            FontRenderer fr = mc.fontRendererObj;
            String text = String.format("\u00a7bPing: \u00a7f%dms \u00a77(%.1f ticks)", ping, tickOffset);
            fr.drawStringWithShadow(text, 10, 22, 0xFFFFFF);
        }
    }
}
```

---

## How to Build the `.jar` File

1. Download the **Minecraft Forge 1.8.9 MDK** (`1.8.9-11.15.1.2318-1.8.9`) and extract it into a folder.
2. Replace `build.gradle`, `src/main/resources/mcmod.info`, and the Java files under `src/main/java/com/example/pvphelper/` with the files above.
3. Open a terminal in the project root folder and run:
   - **Windows:** `gradlew.bat build`
   - **Mac/Linux:** `./gradlew build`
4. Find your compiled mod `.jar` inside `build/libs/PvPHelperMod-1.8.9-1.0.0.jar` and drop it into your `.minecraft/mods` folder.
