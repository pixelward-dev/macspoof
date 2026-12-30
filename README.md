# MacSpoof

Wi-Fi MAC address changer for RootHide (arm64e) and rootless (arm64) jailbreaks.

## Features

- Set a custom or random Private Wi-Fi Address per network
- Auto New MAC on Reconnect: a new random MAC is applied automatically when Wi-Fi reconnects
- Known Wi-Fi networks list, current network first
- LOG (copy) button for diagnostics

## Install

1. Download the build for your jailbreak from [Releases](https://github.com/pixelward-dev/macspoof/releases/tag/v0.7.1):
   - **RootHide (arm64e):** `MacSpoof-v0.7.1-roothide-arm64e.deb`
   - **Rootless (arm64):** `MacSpoof-v0.7.1-rootless-arm64.deb`
2. Install it with Sileo or Zebra.
3. Respring.
4. Open Settings → MacSpoof and enable the tweak.
5. Optional: enable "Auto New MAC on Reconnect".

If you use Choicy, allow MacSpoof in Settings.

## Usage

- Manual: Settings → MacSpoof → WiFi Networks → pick a network → Random MAC → Save. Check the result under Settings → Wi-Fi → ⓘ → Private Wi-Fi Address.
- Automatic: with "Auto New MAC on Reconnect" on, a new MAC is applied on reconnect. Applying can take a few seconds.

## Changes

### v0.7.1

- MAC-only settings page: identity, jailbreak-hide and pasteboard options removed
- Auto New MAC on Reconnect
- Fixed MAC not applying (network config format)
- Fixed Settings crash with old config
- LOG (copy) diagnostics
- Rootless (arm64) build added alongside the RootHide (arm64e) build

## Requirements

- RootHide (arm64e) or rootless (arm64) jailbreak
- RootHide build tested on iOS 17.0; the rootless build is untested
