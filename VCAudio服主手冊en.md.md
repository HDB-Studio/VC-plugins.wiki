
> This guide is written for **server owners and staff teams**. It only explains how to install, configure,
> and use the plugin — every command and what it does.
> It contains **no** licensing, cryptographic, or internal implementation details.
> For technical documentation, please contact the developer directly.
>
> Applies to: VCAudio 1.0.0

中文版：[VCAudio 服主使用手冊](VCAudio服主手冊cn.md)

---

## Contents

1. [What Is VCAudio](#1-what-is-vcaudio)
2. [Before You Install](#2-before-you-install)
3. [Installation and First Activation](#3-installation-and-first-activation)
4. [Licensing Prerequisite Plugin (syc)](#4-licensing-prerequisite-plugin-syc)
5. [Terminology](#5-terminology)
6. [Quick Start: A Speaker Set in Ten Minutes](#6-quick-start-a-speaker-set-in-ten-minutes)
7. [Command Reference](#7-command-reference)
8. [Controller](#8-controller)
9. [Permissions](#9-permissions)
10. [FAQ](#10-faq)
11. [Tuning Cheat Sheet](#11-tuning-cheat-sheet)

---

## 1. What Is VCAudio

VCAudio is a **spatial audio** system: you place speaker blocks in your server, players hear sound when they
come near, and the sound changes with the **size, shape, and materials of the room** (a stone hall echoes a
lot, while a room lined with acoustic foam sounds clean).

**What you can do**

| Feature | Description |
|---------|-------------|
| Spatial audio | Each room (region) is simulated once, producing that room's own sound character |
| Speaker groups | A set of speakers acts as one sound system; different rooms can be different groups that do not interfere with each other |
| Microphone broadcast | Take one player's microphone and play it out of a chosen group's speakers |
| Desktop streaming | Send the sound of the controller PC (e.g. a music player) to a group's speakers |
| Music playback | Put MP3 files on the server and play them to a group's speakers by command or from the controller |
| Remote control | Use the "VC Controller" GUI to adjust volume, EQ, delay, and on/off — no need to be in game |

**Two kinds of blocks**

- **Speaker blocks** (they make sound): low-frequency speaker, high-frequency speaker, full-range speaker
- **Acoustic blocks** (they make no sound; they only change the room acoustics): acoustic foam (absorbs, makes sound cleaner), reflection panel (reflects, makes sound fuller)

---

## 2. Before You Install

| Item | Requirement |
|------|-------------|
| Server | Paper or a fork (Purpur, etc.); Minecraft **1.21 – 1.21.x** |
| Java | **Java 21** |
| Prerequisite plugins | **syc** (licensing prerequisite, shipped with this plugin; **shared by every VC-series plugin**, see chapter 4)<br>**PlasmoVoice** (voice backend; players also need the matching voice mod on their client)<br>**CraftEngine** (provides the custom blocks) |
| Resource pack | The official resource pack is required, otherwise speakers / foam / reflection panels appear as ordinary blocks |
| Controller PC | Windows 10 / 11 (the controller is a portable build; nothing else needs to be installed) |
| License | An **activation key** must be obtained from us |
| Permissions | We recommend granting `vca.admin` and `syc.admin` to your staff team |

> ⚠️ **syc is a required prerequisite plugin, not optional.** Without it, VCAudio will not load at all.

---

## 3. Installation and First Activation

### 3.1 Install the plugins

Put **both the `VCAudio` and `syc` plugin files together** into the server's `plugins/` folder.

> ⚠️ Both must be present. If either one is missing, VCAudio will not load.

### 3.2 Install the resource pack

Distribute the resource pack the same way you normally do (`server.properties` resource-pack settings, or ask players to install it themselves).

### 3.3 Restart the server

Restart the server. On first start VCAudio is in the "**pending activation**" state; the speaker system and the controllers will not start yet.

### 3.4 Get an activation key and activate

1. In game, as an admin, run:

   ```
   /syc status
   ```

   It shows the current license status and an "**environment fingerprint**".

2. Give that **environment fingerprint** to us (or enter it on the **activation web page** we provide) to obtain an **activation key**.

3. Back in game, run:

   ```
   /syc activate <key>
   ```

4. Run `/syc status` again and confirm it shows "**已激活**" (activated).

> 📌 The activation key is bound to your server environment. **If you change the machine or the environment, you need a new key.**

### 3.5 Confirm everything is ready

Once activation succeeds, run `/vca about` and `/vca groups list` to confirm the system has started.

---

## 4. Licensing Prerequisite Plugin (syc)

**syc is not a part of VCAudio — it is a standalone "licensing prerequisite plugin".** The licensing of every
VC-series plugin is managed by it.

Please keep these points in mind:

- syc **must be installed and updated together with VCAudio** (with only one of them present, neither loads)
- **If syc is not activated, no VC-series plugin will work**: VCAudio's speakers, controllers, and music will not start, and commands will only report "not activated"
- One copy of syc per server is enough

### 4.1 Activation procedure

| Step | Action |
|------|--------|
| 1 | Run `/syc status` in game; the screen shows the license status and an "**environment fingerprint**" |
| 2 | Give the environment fingerprint to us (or enter it on the **activation web page** we provide) |
| 3 | Receive an **activation key** |
| 4 | Run `/syc activate <key>` in game |
| 5 | Run `/syc status` once more and confirm it shows "**已激活**" (activated) |

> 💡 It is best to activate **after the machine and network environment are final**. If you move the server or
> change the network afterwards, you will likely have to do it all over again.

### 4.2 When you need to re-activate

The license is bound to your server's **runtime environment**. The following changes can turn an activated
server back into "not activated", requiring a **new key and another `/syc activate`**:

- Moving to another machine (new VPS, new dedicated box, recreated container)
- Changing the network environment (new IP, new subnet, new network card)
- Renaming the host
- Moving the server or `plugins/` to a different folder path
- Reinstalling or heavily updating the operating system
- Changing the VM CPU specification (core count)

> In short: **if "the machine itself" or "where it runs from" changes, you may need to activate again.**

### 4.3 How to check the activation status

```
/syc status
```

| Display | Meaning | What to do |
|---------|---------|------------|
| **已激活** (activated) | Normal | You can start using VCAudio |
| **未激活** (not activated) | No VC-series plugin will work | Re-activate as in 4.1, or send us the screen so we can help |

If you have already activated following the steps but `/syc status` still shows "未激活" (not activated),
please send us **the messages syc printed during server startup** together with the `/syc status` screen.

---

## 5. Terminology

| Term | Meaning |
|------|---------|
| **Group** | One sound system. For example `hall` (main hall) or `church`. All settings are per group |
| **Spatial region** | A **rectangular box** defined by two opposite corners, representing "this room". **A group can have only one region** |
| **Spatial model** | The room's sound character produced by running a "sound simulation" over the region. **Each region has its own; they are not shared** |
| **Select / Enable / Filter** | Three layers of switches: first "select" a model → then "enable" spatial audio → then turn on the "model filter" |
| **Permission flags** | Three per-group authorizations: `admin` (the controller may change spatial settings), `stream` (streaming allowed), `music` (music playback allowed) |
| **`enabled`** | The group's master sound switch. Off = this group is silent, other groups are unaffected |
| **Controller** | The desktop program. **Each group has its own address (port) and password** |

---

## 6. Quick Start: A Speaker Set in Ten Minutes

Using a main hall (`hall`) as the example:

1. **Create a group**
   ```
   /vca groups create hall Main Hall
   ```

2. **Place blocks** (standing where you want them)
   ```
   /vca blocks give full_speaker     # full-range speaker (also: low_speaker / high_speaker)
   /vca blocks give acoustic_foam    # acoustic foam (optional)
   /vca blocks give reflection_panel # reflection panel (optional)
   ```
   Arrange the blocks in the room. Speaker blocks can be rotated to face you with `/vca blocks rotate`.

3. **Add the speakers to the group** (stand in front of a speaker and look at it)
   ```
   /vca groups add hall
   ```
   To use exact coordinates from a distance:
   ```
   /vca groups add hall world 100 64 200
   ```

4. **Register the room's bounds** (in game only)
   ```
   /vca groups region hall pos1   # stand in one corner of the room
   /vca groups region hall pos2   # walk to the opposite corner; registration completes immediately
   ```
   > ⚠️ The height (Y) of both corners must cover the speakers. If you record both corners standing on the
   > floor, **speakers mounted on the ceiling fall outside the box** and will not be found by scans later.

5. **Generate and enable the spatial model**
   ```
   /vca space model hall     # generate the model (the region must be loaded)
   /vca space select hall    # select the model
   /vca space enable true    # enable spatial audio
   /vca space filter true    # turn on the model filter
   ```

6. **Open a controller**
   ```
   /vca groups set hall port 8787
   /vca groups set hall password your-password
   /vca groups controller hall     # check the port and whether it is running
   ```
   In the controller, enter the address (for example `http://SERVER-IP:8787`) and that password → click "Connect".

7. **Start playing sound**
   - Microphone: `/vca groups bind hall <player>` (or "Bind microphone" in the controller)
   - Music: put an MP3 into `plugins/VCAudio/music/` → `/vca music compile <file>` → `/vca music play hall <track-id>`

---

## 7. Command Reference

> Unless stated otherwise, every `/vca` command requires **`vca.admin`**.

### 7.1 `/vca groups` (groups and speakers)

| Command | What it does |
|---------|--------------|
| `/vca groups list` | List all groups |
| `/vca groups info <id>` | Show details of that group (volume, EQ, delay, switches, speaker count, etc.) |
| `/vca groups create <id> [name]` | Create a group (omitting the name uses the id) |
| `/vca groups delete <id>` | Delete a group |
| `/vca groups add <id>` | Add the **block you are looking at** to the group (stand in front of the speaker and run it) |
| `/vca groups add <id> <world> <x> <y> <z>` | Add a speaker by coordinates (**works even if that chunk is not loaded**) |
| `/vca groups addall <id>` | Add **all registered speakers** to the group at once |
| `/vca groups remove <id>` | Remove the block you are looking at from the group |
| `/vca groups bind <id> <player>` | Bind **that player's** microphone to the group (their voice plays from this group's speakers). In game you may omit the player to bind yourself |
| `/vca groups unbind [player]` | Unbind a microphone. **Without a player it unbinds yourself, and ordinary players may use it** |
| `/vca groups set <id> <parameter> <value>` | Change a group setting; see the table below |
| `/vca groups parent <id> <parent-id\|none>` | Set a parent group |
| `/vca groups controller <id>` | Show that group's controller port, password, admin flag, and whether it is running |
| `/vca groups region <id> pos1` | **(in game only)** Record one corner of the room |
| `/vca groups region <id> pos2` | **(in game only)** Walk to the opposite corner and run it to register the region |
| `/vca groups region <id> info` | Show the group's region bounds |
| `/vca groups region <id> delete` | Delete the group's region (and its model) |

**Parameters for `/vca groups set`**

| Parameter | Value | Description |
|-----------|-------|-------------|
| `volume` | `-24` to `24` (dB) | Group master volume; `0` = original |
| `low` / `mid` / `high` | `-24` to `24` (dB) | Low / mid / high frequency gain; `0` = original |
| `delay` | `0` to `500` (ms) | Playback delay (to align several groups of speakers) |
| `enabled` | `true` / `false` | The group's sound switch |
| `port` | `1024` to `65535` (`0` = off) | The group's controller port |
| `password` | any string | The group's controller password |
| `admin` | `true` / `false` | Whether the controller may manage spatial audio |
| `stream` | `true` / `false` | Whether streaming is allowed |
| `music` | `true` / `false` | Whether music playback is allowed |

> Booleans also accept `on` / `off` and `1` / `0`.
> **The group's controller only starts once both `port` and `password` are set.**

### 7.2 `/vca space` (spatial audio models)

| Command | What it does |
|---------|--------------|
| `/vca space list` | List all spatial regions and their state |
| `/vca space model <id>` | Generate the spatial model for that region (**the region's chunks must be loaded**, otherwise it stops with a message) |
| `/vca space select <id>` | Select the model (this "unlocks" enabling) |
| `/vca space enable <true\|false>` | Enable / disable spatial audio (**a model must be selected first**) |
| `/vca space filter <true\|false>` | Whether to apply the model filter during playback (useful for A/B comparisons) |
| `/vca space speakers` | List all registered speakers |
| `/vca space scan` | Scan **every world's** generated chunks to recover speakers that were never registered |
| `/vca space scan <world>` | Scan only that world's generated chunks |
| `/vca space scan <world> <radius>` | Scan only the chunks within that radius around you |

**Gating order (the order settings must be applied in)**

```
Select a model (select) → then Enable spatial audio (enable) → then turn on the model filter (filter)
```

> 📌 If the speaker list is empty or shorter than expected, run `/vca space scan` to recover speaker blocks.

### 7.3 `/vca music` (music playback)

| Command | What it does |
|---------|--------------|
| `/vca music list` | List available MP3 files and compiled tracks |
| `/vca music compile <file>` | Compile an MP3 into a fast playback file |
| `/vca music play <group-id> <track-id>` | Play it on that group's speakers |
| `/vca music pause <group-id>` | Pause |
| `/vca music resume <group-id>` | Resume |
| `/vca music stop <group-id>` | Stop |
| `/vca music status [group-id]` | Show the playback status |

Original MP3 files go in: `plugins/VCAudio/music/`.
The group must be granted `music` first: `/vca groups set <id> music true`.

### 7.4 `/vca blocks` (blocks)

| Command | What it does |
|---------|--------------|
| `/vca blocks` | List the block types registered by this plugin |
| `/vca blocks give <type>` | Get a block. Types: `low_speaker`, `high_speaker`, `full_speaker`, `acoustic_foam`, `reflection_panel` |
| `/vca blocks materials [category]` | Show the acoustic materials table (how much each material absorbs / reflects) |
| `/vca blocks deploy` | Write the block definitions into CraftEngine and make it reload (existing files are kept) |
| `/vca blocks deploy force` | Same, but overwrites the configuration files too |
| `/vca blocks rotate` | Rotate the speaker you are looking at to face you |

### 7.5 Other `/vca` commands

| Command | What it does | Permission |
|---------|--------------|------------|
| `/vca` (no arguments) | Show the command help | Everyone |
| `/vca help` | Show the command help | Everyone |
| `/vca panel` | Open the "sound switches" chest menu; click to toggle spatial audio / the model filter / each group's sound switch | `vca.admin` |
| `/vca reload` | Reload settings, the acoustic materials table, spatial regions, and groups | `vca.admin` |
| `/vca about` | Show plugin information | `vca.admin` |

### 7.6 `/syc` (licensing prerequisite plugin)

| Command | What it does |
|---------|--------------|
| `/syc status` | Show the license status and the environment fingerprint |
| `/syc activate <key>` | Enter the activation key we provided to activate |
| `/syc reload` | Reload settings |
| `/syc help` | Show help |
| `/syc about` | Show plugin information |

> For the full activation procedure and "when you need to re-activate", see chapter 4.

---

## 8. Controller

The controller (**VC Controller**) is a Windows desktop program. Once connected to **one group**, it can control
that group remotely.

**Connecting**

| Field | What to enter |
|-------|---------------|
| Address | `http://SERVER-IP:<group port>` (use `https://…` if your server has encryption configured) |
| Password | The controller password set for that group |

- "Connection history" remembers addresses you have used, for quick switching.
- If the server uses a self-signed certificate, tick "**Allow self-signed certificate**" — **verify the fingerprint with us before ticking it**.
- The status dot and text show whether you are currently connected.

**Sections**

| Section | Contents |
|---------|----------|
| Connection panel | Address / password, history, self-signed certificate, Debug mode, **streaming** switch (optional stereo) |
| Operations | **Add speaker** / **Remove speaker** by coordinates; **Bind microphone** / unbind (enter an online player name) |
| Speaker devices | "**Reload devices**" scans for unregistered speakers inside this group's region; tick them and click "Add to this group" |
| Group cards | That group's **enable switch**, volume, low / mid / high EQ, delay |
| Music playback | Choose the original file → "Compile" → play / pause / resume / stop |
| Spatial audio model | Shows the region list and state (**regions can only be registered in game**) |
| Spatial audio effects | The "Enable spatial audio" and "Model filter" switches (a model must be selected first) |
| Model details | Inspect the spatial filter parameters of each speaker |

> 💡 **"Reload devices" only looks at this group's registered region**: speakers outside the region are neither
> scanned nor listed. If the group has no region yet, the feature tells you to register one in game first.
> To recover speakers outside the region, use `/vca space scan [world]` in game.

---

## 9. Permissions

| Permission node | Default | Purpose |
|-----------------|---------|---------|
| `vca.admin` | OP only | Use the `/vca` admin commands (`/vca help` and `/vca groups unbind` are exceptions) |
| `syc.admin` | OP only | Use the `/syc` commands (activate, check status) |
| `vca.activation.microphone` | **Everyone** | Whether a player can see and use the "VCAudio microphone" in the voice menu. Enabled for everyone by default; revoke it per player with a permissions plugin if needed |

**What ordinary players can do**

- `/vca` or `/vca help`: read the help
- `/vca groups unbind`: **unbind their own** microphone (self only, no `vca.admin` required)

---

## 10. FAQ

**Q: The plugin did not start / commands do nothing?**
A: First check whether `/syc status` shows "已激活" (activated). While it is not activated,
**no VC-series plugin will work** (see chapter 4).

**Q: `/syc status` keeps showing "未激活" (not activated) even though I activated it?**
A: There are two common causes:
1. The server environment changed (new machine, new IP/subnet, host rename, moved `plugins/` path, OS update,
   changed VM core count) → once the environment is final, obtain a key for the **new environment fingerprint**
   and run `/syc activate` again (see 4.2)
2. The environment you activated in differs from the current one → same as above, just activate again

**Q: It worked yesterday, but after a restart today it says "未激活" (not activated)?**
A: This is usually caused by an environment change (see 4.2). Make sure the machine, network, and paths will
not change again, then activate again. If it still misbehaves after re-activating, send us **the messages syc
printed at startup** and the `/syc status` screen.

**Q: Blocks show up as ordinary blocks after placing them?**
A: The resource pack is not loaded properly. Confirm that players have applied the official resource pack.

**Q: I cannot get the blocks (`/vca blocks give` fails)?**
A: Run `/vca blocks deploy` once so CraftEngine loads the block definitions, then try again.

**Q: The controller cannot connect?**
A: Check, in order:
1. Whether the group has `port` and `password` set (see `/vca groups controller <id>`)
2. Whether the server firewall allows that port
3. If you use `https://`, whether "Allow self-signed certificate" needs to be ticked

**Q: I hear no sound?**
A: Check, in order:
1. Whether the group's `enabled` is `true`
2. Whether the group volume and EQ are turned extremely low
3. Whether the group actually has speakers (`/vca groups info <id>` shows the count)
4. Microphone case: whether the bound player is online and their voice mod works
5. Whether you are too far from the speakers (speakers have a working range)

**Q: The speaker list is too short / some speakers are missing?**
A: Run `/vca space scan` to recover them. If they are still missing, check whether those speakers are outside
the registered region — the controller's "Reload devices" only looks inside the region.

**Q: Spatial audio sounds "muddy"?**
A: First compare with `/vca space filter false` to hear the difference with and without the filter. If you want
to keep the spatial feel but sound clearer, fine-tune with `/vca groups set <id> high <dB>` / `low <dB>`, or
use `/vca panel` in game to toggle switches quickly for A/B comparison.

**Q: I want to redo a room's region?**
A: Run `/vca groups region <id> delete` first (this also deletes that region's model), then register
`pos1` / `pos2` again.

---

## 11. Tuning Cheat Sheet

| Symptom | Suggested adjustment |
|---------|----------------------|
| Too loud / too quiet | `/vca groups set <id> volume <dB>` |
| Voices are unclear (muffled) | Raise `high`, lower `low` slightly |
| Sound is too sharp or harsh | Lower `high` |
| Bass is too heavy / boomy | Lower `low` |
| Two speaker sets reach you at different times (echo) | Use `delay` to align the earlier group |
| The room echoes too much | Add more **acoustic foam** |
| Sound is too dry, no sense of space | Add more **reflection panels** |
| A room should have no effects at all | Leave spatial audio off, or do not register a region for that group |

> Changes take effect immediately, so you can tune while listening; in game, `/vca panel` lets you toggle
> switches quickly for A/B comparison.

---

*This guide covers operation and usage only. For technical issues beyond installation, please contact the developer.*
