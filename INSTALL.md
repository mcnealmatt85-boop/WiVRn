# Installing this WiVRn fork (Steam Frame + Linux PC)

This guide is for people new to WiVRn. You need two things from the
[latest release](https://github.com/mcnealmatt85-boop/WiVRn/releases/latest):

| File | Goes on |
|---|---|
| `wivrn-fv26.11-frame1rame-client.zip` | your Steam Frame |
| `wivrn-server.flatpak` | your Linux PC |

**Always install both from the same release.** The headset and the PC must run matching versions or they won't connect.

---

## Part 1: The PC (server)

1. **Install Flatpak** if you don't have it. On Arch / CachyOS:
   ```bash
   sudo pacman -S flatpak
   ```
   (Other distros: see [flathub.org/setup](https://flathub.org/setup).)

2. **Add Flathub**, which provides the libraries WiVRn needs:
   ```bash
   flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   ```

3. **Install the server.** In the folder where you downloaded the file (usually `~/Downloads`):
   ```bash
   cd ~/Downloads
   flatpak install --user ./wivrn-server.flatpak
   ```
   Answer **y** to the prompts. The first install downloads a few hundred MB.

4. **Start it:**
   ```bash
   flatpak run io.github.wivrn.wivrn
   ```
   The WiVRn dashboard opens. After you log out and back in, it's also in your app menu.

5. **Firewall:** if your PC has a firewall turned on, allow **TCP and UDP port 9757**.

> **Tip:** VR streaming needs a fast connection. A PC plugged into your router with Ethernet works much better than one on Wi-Fi.

---

## Part 2: The Steam Frame (client)

On the Frame, switch to **Desktop Mode**.

1. **Get an archive tool.** If you don't have one, open **Discover** and install **Ark**.

2. **Download** `wivrn-frame-client.zip` from the release page in the Frame's browser.

3. **Extract it to your home folder.** In **Dolphin** (the file manager, or use ARK), right-click the zip → **Extract** → choose your home folder (`/home/deck` or your user's home).

4. **Add it to Steam.** Open the extracted folder, then the **`bin`** folder. Right-click **`wivrn`** → **Add to Steam**.

5. **Set the compatibility tool.** In Steam:
   - Go to **Library**, then the **Non-Steam** section, and find **wivrn**. It has no picture, which is normal.
   - Click the gear icon → **Properties** → **Compatibility**.
   - Tick **Force the use of a specific Steam Play compatibility tool**, enabling the option to show all tools if asked.
   - Choose **Steam Linux Runtime 4.0 (arm64)**.
   - **Not in the list?** Install it first: in your Steam Library, search for **Steam Linux Runtime 4.0 (arm64)**, install it like a game, then come back and select it.

> Make sure you pick **arm64**. The Frame has an ARM processor, so the amd64 / x86 versions won't work.

---

## Part 3: Connect and play

1. Make sure the **WiVRn dashboard is running** on your PC.
2. On the Frame, launch **wivrn** from your Steam library.
3. It should find your PC automatically. Select it, then enter the **PIN shown on the PC's dashboard**.
4. **Steam games:** the PC's WiVRn dashboard shows a **launch option** to copy into each VR game's Steam **Properties → Launch options**, so the game streams through WiVRn. Then start games from the WiVRn lobby in the headset.

To quit a game, use **Stop** in the WiVRn menu. If a game ignores it, this fork closes it for you after about 10 seconds.

---

## Updating

When a new release comes out, update **both** sides:

- **PC:** download the new `wivrn-server.flatpak`, then run
  `flatpak install --user --reinstall ./wivrn-server.flatpak`.
- **Frame:** download the new `wivrn-frame-client.zip` and extract it **over the old folder** (same place, replace files). Your Steam shortcut and its compatibility setting keep working.

---

## Troubleshooting

| Problem | Try |
|---|---|
| Frame doesn't find the PC | Is the dashboard running? Both on the same network? Firewall port 9757 open? |
| Finds the PC but won't connect | Server and client are from different releases. Update both. |
| `wivrn` won't start on the Frame | Check the compatibility tool is **Steam Linux Runtime 4.0 (arm64)**. |
| Laggy or stuttering picture | Use Ethernet on the PC, lower the bitrate in WiVRn's settings, and keep the Frame near your router. |

This is an unofficial fork. Please report problems here, not to the official WiVRn project.
