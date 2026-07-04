# CPSLimiter

A standalone, lightweight, and zero-dependency CPS (Clicks Per Second) limiter plugin designed specifically for modern high-performance Minecraft servers running **Canvas** and **Folia**. 

Unlike standard click-limiting plugins that rely on unstable packet wrappers or simple interval resets, **CPSLimiter** implements a highly optimized **Dual-Window Sliding Rate Limit** at the Spigot event layer. This prevents instant macro bursts (autoclickers activated at the last second) while preserving vanilla game balance.

## Features

* **Zero-Dependency & Tiny Footprint**: Runs completely standalone without requiring PacketEvents, ProtocolLib, or other external libraries. (Jar size is ~6KB).
* **Folia & Canvas Supported**: Built from the ground up to support multi-threaded regional tick architectures natively.
* **Dual-Window Sliding Rate Limiter**:
  * **Long-Term Window (1000ms)**: Enforces a steady maximum click rate (e.g., max 12 Left-Clicks / 20 Right-Clicks per second).
  * **Short-Term Burst Window (150ms)**: Instantly blocks rapid macro activation (autoclicker burst starts). A macro player gets capped at 2 hits inside any 150ms window, while legitimate players are 100% unaffected.
* **Shield Durability Protection**: Implements a configurable shield durability damage cooldown (max 5 durability hits per second) to prevent autoclickers from instantly melting shields, while preserving vanilla combat balance for single large-damage hits (e.g., Mace smash attacks).
* **Mining & Block Breaking Balance**: Automatically decrements the active click count when a block is broken (`BlockBreakEvent`), preventing legitimate mining/digging actions from false flagging or hitting the PvP click limits.
* **Silent Enforcement**: Silently cancels extra clicks, block placements, and damage events over the limit without annoying players with kicks or chat spam.

Permissions & Commands
/cpslimiter reload - Reloads the configuration file.
Permission: cpslimiter.admin
Bypassing limits:
Permission: cpslimiter.bypass (Players with this permission are exempt from click limiting).

## Configuration (`config.yml`)

```yaml
# ==========================================
#          CPSLimiter Configuration
# ==========================================

settings:
  # Maximum allowed Left-Click CPS (combat / PvP / clicking air)
  left-click-limit: 12

  # Maximum allowed Right-Click CPS (block placing / interactions)
  right-click-limit: 20

