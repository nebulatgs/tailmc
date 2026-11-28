# Tailcat for Minecraft

> [!WARNING]
> This is a quick, mostly AI-generated prototype demonstrating one way to use
> Tailcat. It is not an officially supported Tailscale product, and Tailscale
> has no plans to distribute it. This repository is provided for demonstration
> and amusement only.

A Fabric client mod for Minecraft 1.21.1 that lets you share a single-player
world with a friend over [Tailcat](https://github.com/tailscale/tailcat), with
no port forwarding and no Tailscale install. A bundled Go helper does the
networking (userspace WireGuard, direct NAT traversal, DERP fallback); the Java
side just adds the buttons and launches it.

## Demo

https://github.com/user-attachments/assets/18cb9999-c6bc-482b-b4e8-5d37423a6259

## Use

- **Host:** pause the game, click **Share with Tailcat**, then **Copy Invitation**.
  The world is opened to LAN automatically if it isn't already.
- **Join:** in Multiplayer, click **Connect with Tailcat**, paste the `mcl1_...`
  invitation, and click **Connect**.

Anyone holding the invitation can join until the host clicks **Stop Sharing** or
leaves the world. Only the Minecraft port is exposed, and the joining side
listens on `127.0.0.1` only.

## Build

Requires JDK 21. Prebuilt helpers for Windows, macOS, and Linux (amd64 and
arm64) are checked in, so this is enough:

```sh
./gradlew :mod:build
```

The JAR lands in `mod/build/libs/`. To rebuild the helpers (needs `curl`, `tar`,
and `python3`; downloads Tailscale's Go toolchain), run
`scripts/build-natives.sh` first. In a dev environment you can point
`MCLINK_HELPER` at a locally built helper instead.

### Testing with one account

```sh
MCLINK_DEV_OFFLINE_AUTH=1 ./gradlew :mod:runClient   # host
mkdir -p mod/run-client2
./gradlew :mod:runClient --args='--gameDir ../run-client2 --username Client2'
```

`MCLINK_DEV_OFFLINE_AUTH` turns off online-mode auth while sharing. It only
works in Fabric's dev environment.

## Notes

Helpers are unsigned. Tailcat and Tailscale are BSD-3-Clause; Minecraft remains
subject to Mojang's terms.
