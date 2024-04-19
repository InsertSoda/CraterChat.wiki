To get started with modding with CraterChat you need to set up your development environment to use it.
I will be using Cosmic Quilt and its example mod template for this tutorial (Any Quilt-based loaders should work).

1. Add the necessary mavens to your build.gradle:
```
repositories {
    maven {
        name "JitPack"
        url "https://jitpack.io"
    }
    maven {
        name "Minecraft Libraries"
        url "https://libraries.minecraft.net"
    }
}
```
(The JitPack maven should already be present when using the Cosmic Quilt mod template)

2. Add CraterChat and Brigadier as dependencies:
```
internal "com.github.insertsoda:craterchat:<version here>"
internal "com.mojang:brigadier:1.0.18"
```
Replace `<version here>` with any CraterChat version number without the `v` at the front (so `1.0.0` and not `v1.0.0`)

Now you should be ready to go!