**XaiAC**

XaiAC is a client-side fabric anticheat mod that can be used as an alternative or in addition to a server-side anticheat (such as grim). The fabric mod loads a dll into the JVM (or .so / .dylib on linux / macos). This dll is obfuscated and contains a secret key that has to be used to decrypt server side messages. 

This architecture allows more advanced checks than what "classic" client-side anticheat mods can do (like InertiaAC). In addition to checking mods / resource packs, the native library can also check for other native libraries and check classes during runtime. Popular injection clients like Doomsday or Vape edit this bytecode on injection. The bytecode of important minecraft classes gets snapshotted after the fabric mixin phase, any hash change causes a flag. 

Self integrity checks are also in place. All xaiac fabric method hashes are hardcoded into the native library, no changes possible (prevents tests/mod_mixin_attack_detection/). The .text section of the native lib also gets hash-checked repeatedly.

Anti-Debug measures are in place (preventing dynamic key extraction).

When connecting a new server that has the server-side mod/plugin installed, the server sends a handshake packet containing the server-specific config (which can be set in config/xaiacserver.json). The fabric mod routes the packet to the native lib, which decrypts it and returns the mod/texture pack config. After all checks run, the native library answers to the server by JNI calling the fabric mod with the response (encrypted with a session key). This answer gets decrypted  and the server acts on the verdict (options to ban / kick / log per check). 

The Server has the option to send a Recheck packet, preventing the User from just killing the anticheat (unloading the dll). Default every 1 minute.
When the client detects a new flag (texture pack gets loaded, cheats injected), a report packet is instantly sent, allowing the server to act instantly.
A client failing to respond to a Challenge / Recheck packet gets kicked after a configurable amount of time (10 seconds default, <2 seconds is probably fine).

The client-mod is kept closed-source (secret keys), the server-side is open-source.