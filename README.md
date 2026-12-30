# TailRove has moved

[**Visit the current Mac project**](https://github.com/TailRove/TailRove) · [Download the latest release](https://github.com/TailRove/TailRove/releases/latest) · [Setup guide](https://tailrove.com/#install)

This repository stays online for automatic updates. Version 1.10.3 is the final release at this address. Please use the [organization repository](https://github.com/TailRove/TailRove/issues) for new issues.

- **TailRove 1.8.0 through 1.10.2** — Choose **TailRove → Check for Updates…** to install 1.10.3. Reopen the app and check again for the newest version.
- **TailRove 1.10.3 or later** — The app checks the organization repository automatically.
- **TailRemote Client 1.7.2 or earlier** — Use the [manual installation guide](https://tailrove.com/#install).

---

# TailRove

[Download for Mac](https://tailrove.com/#install) · [What’s new in 1.10.3](CHANGELOG.md) · [Feature tour](https://tailrove.com/) · [GitHub releases](https://github.com/TailRove/TailRove/releases/latest)

Use another Mac as if you were sitting in front of it. TailRove runs on Apple silicon Macs with macOS 14 or later.

1. On the Mac you want to control, open [TailRemote Server](https://github.com/LewisOrton/tailremote). Allow screen recording and control when asked.
2. On the Mac in front of you, open the TailRove download. Drag TailRove to Applications and open it.
3. On the same trusted network, enable Direct Network on the remote Mac. In TailRove, double-click that Mac in **Discover**. Paste its link if asked.

[Connecting from somewhere else?](https://tailrove.com/#install) Already using TailRove? Choose **TailRove → Check for Updates…**.

### Install with Homebrew

For a new installation, you can use [Homebrew](https://brew.sh/) instead of the disk image in step 2. Run this command on the Mac in front of you.

```sh
brew install --cask tailrove/tap/tailrove
```

Open **TailRove** from Applications and continue with step 3. The other Mac still needs TailRemote Server. The [TailRove tap](https://github.com/TailRove/homebrew-tap) includes update and removal instructions.

<details>
<summary>Technical details</summary>

Independent native SwiftUI viewer for Apple Silicon Macs running macOS 14 or later. The viewer supports Tailscale HTTPS and trusted LAN connections, WebRTC for hardware HEVC or H.264 video and input, and AVFoundation for rendering with a Metal fallback. The remote session runs without a browser or WebView. The viewer does not serve a desktop. First-party app code uses Swift with SwiftUI, AppKit and system frameworks. The embedded native WebRTC library includes Objective-C and C++. The release build checks that both Mach-O binaries contain only arm64 code.

</details>

## Install the stable release

<details>
<summary>Upgrading an older installation</summary>

### Moving from TailRemote Client

Disconnect all viewers before updating. Version 1.8.0 introduced the TailRove name and the current update feed. Through 1.9.3, Finder could still show `TailRemote Client.app`. Future updates use the TailRove repository.

**Finder name in 1.9.4** — The first normal launch after updating renames an existing `TailRemote Client.app` to `TailRove.app` in the same Applications folder. The updater still checks the original path before reopening. The rename keeps the bundle identifier, signing identity, settings and pairing files. If the app belongs to another user, the folder is not writable, recovery is incomplete or the new name already exists, TailRove keeps the old filename. Shortcuts that store an absolute path may need updating.

**Still on 1.7.2 or earlier after the repository rename?** The old updater cannot follow the new release feed. Quit the old app, including its menu bar item. Download **TailRove-1.10.2-arm64-notarized.dmg** or the latest stable TailRove image and follow the steps below. Use the same Applications folder. Launch TailRove and verify your saved computers, access permissions and login item before retiring the old copy. Do not run both copies together. Keep your preferences and pairing files. The public bundle identifier stays the same. The signing certificate changes. macOS may still ask you to confirm access.

**Already on TailRove?** Choose **TailRove → Check for Updates…**, then **Install Now** or **Install on Restart**. Versions 1.9.2 and later update directly. Public versions 1.8.0 through 1.9.1 automatically use the transition package, even when skipping releases. The transition verifies and opens the Developer ID viewer in place. macOS may ask you to approve access again. If the launch check fails, reopen the viewer to retry.

</details>

<details>
<summary>Manual download and verification</summary>

1. Choose **Download TailRove for Mac (Apple silicon)** and **SHA-256 · Mac installer** from the [latest stable release](https://github.com/TailRove/TailRove/releases/latest). Run the separate [TailRemote](https://github.com/LewisOrton/tailremote) host on the remote computer.
2. Compare the DMG with the published digest before opening it. From the download directory, run `shasum -a 256 -c TailRove-1.10.3-arm64-notarized.dmg.sha256`, substituting the version you downloaded. The release certificate SHA-256 fingerprint is `BC:4C:55:DC:4A:C0:5F:80:35:79:22:5A:AD:EA:B8:4E:B9:4D:0D:3C:98:25:7A:02:89:ED:93:D9:0D:B8:71:6E`.
3. Copy **TailRove** into Applications. If you already have a local development build, keep it and install the public copy in your personal `~/Applications` folder. Public builds use their own settings, pairing records and macOS permission identity. Eject the disk image.
4. Open TailRove. The app and disk image each carry a Developer ID signature and an Apple notarization ticket. Keep Gatekeeper enabled. Stop if macOS reports damage or malware. The other image, without `-notarized`, serves only the old updater.

Open **TailRove → About TailRove** for matching source, the AGPL license, WebRTC license and bundled third-party notices. The menu bar companion also offers **About TailRove**.

</details>

## Connect

1. Start TailRemote on the computer you want to control. Allow Local Network access on the viewer when macOS asks.
2. Open **Discover**. The viewer checks available hosts from the local TailRemote peer list and nearby TailRemote Bonjour announcements. Only responding TailRemote services appear. Saved computers remain available separately in the sidebar. The viewer merges matching Tailscale HTTPS addresses, skips this Mac, and keeps unrelated computers with the same name separate.
3. Double-click a computer in **Discover** or click its **Connect** button. For manual entry, **Quick Connect** accepts a Tailscale HTTPS link or a bare machine name such as `desk.example.ts.net` on port 7443. **Save Computer** stores a name, Tailscale address and optional LAN address in local preferences. The app encrypts LAN passcodes locally on this Mac.
4. Use the diagonal arrows for full screen and the red power button to disconnect. Hover over any control for its tooltip. By default, Command-Tab, Command-Q, Command-W and Control-Command-F stay local.

In **Discover**, open a computer’s **…** menu and choose **Save as Computer…**. Review the name and address, then click **Save**. The viewer selects the saved entry and learns its LAN address when the Tailscale host reports a matching listener. LAN-only discoveries keep their direct address. Saving an existing destination with the same name selects its existing entry. Use a different name to save a separate entry.

In **Saved Computers**, a green dot means TailRemote responds over **LAN**, **Tail** (Tailscale), or **LAN + Tail**. A gray dot shows **Checking…** during the initial check and **Offline** if neither route responds. Availability indicates that the service responds. You might still need to pair or sign in. While the sidebar is visible, the viewer checks each saved computer about every 25 seconds, when the app becomes active, and when you refresh Discover. The sidebar keeps the last confirmed status while it checks. If a route stops responding, it checks again after six seconds before removing that route or showing **Offline**. These checks never read a passcode or start a session.

In **Saved Computers**, click once to view details or double-click to connect immediately. Both the floating toolbar and window title bar show **LAN** or **Tail** beside the computer name. The route pill shows an ellipsis until WebRTC reports a recognized media path. The adjacent pill shows HDR10 or SDR for the received video. Narrow windows abbreviate HDR10 to HDR. Click the measurements to compare setup and media routes. The Connection details table gives each reading its own row with separate label and value columns. A dash marks an unavailable reading. Hover over a shortened value to see the full text.

In a window, the session controls, computer name, display type and resolution share the native title bar with the three Mac window buttons. The viewer fits the window to the video's aspect ratio when you connect or finish resizing. If screen or minimum window dimensions prevent an exact fit, the viewer preserves the whole desktop with margins.

During a remote session, click the green window button, use the viewer's full-screen button, or press Control-Command-F. All three open a borderless window on the current desktop. The viewer hides the local menu bar and Dock while it has focus. Exiting full screen returns the viewer to the front with keyboard focus on the remote desktop. The green button retains its standard macOS behavior on the connection screen.

### Computer library and Settings

Choose **File → New TailRove Window** or press **Command-N** in the computer library to connect to a second computer. Use **Shift-Command-N** to add a computer. Each viewer owns its connection, keyboard state, preferences and playback. The client blocks duplicate connections to the same destination, including LAN and Tailscale aliases identified by authenticated status. The editor checks for changes made in another window before saving or removing a computer. **Remove and Clear Preferences** also clears viewer, playback, audio and wake settings for the last saved alias. LAN pairings remain in Trusted Networks. Use the sidebar context menu to open a computer in another window or add a favorite. Favorites appear first, followed by the five most recently connected saved computers. Quick Connect does not add addresses to recent history. **Settings → General** clears recent history and enables menu bar access.

A host can announce both routes in one Bonjour record. TailRove checks the resolved private address and listener before showing both. If Tailscale is unavailable, a responding local service can appear separately for LAN pairing. A device ID helps recognize an address change. It cannot authorize a connection or transfer credentials. If a known ID changes or disappears, TailRove stops the connection. Verify the computer before saving a new profile. Hosts that never supplied an ID continue using the original address and network checks.

Discovery checks at most six services concurrently and displays confirmed computers as results arrive. A network change invalidates earlier checks. The viewer keeps verified addresses reserved while closing a session.

Unknown playback values do not erase connection or clipboard settings. If privacy settings are unreadable, open Settings or Computer Settings to keep a backup and apply restrictive values. Review the new values before reconnecting.

**Settings** controls defaults for new sessions. Select a saved computer and click **Settings** to override them. **Use Defaults** removes its overrides. New edits override only the fields you change. The live playback selector changes only playback. Computer Settings lists previously saved overrides. Older full snapshots retain all their values until you reset them. To inherit newer defaults on such computers, select **Use Defaults** and reapply any intentional differences. Entries with the same endpoint share playback, pairing and connection preferences. **Input** offers alternative capture and full-screen shortcuts. Turning off automatic pointer entry still permits click-to-resume. **Privacy** controls text and link transfers in each direction independently. **Manage Trusted Networks** lists encrypted pairings and lets you forget a single pairing.

For **Wake on LAN**, learn the host adapter address while the computer is awake on your network. For a LAN-only computer, enter the hardware address manually. Use **Options → Wake on LAN** from the saved computer. This command sends a magic packet on the original local network. The host, adapter and network must support wake requests. Sending a packet cannot confirm wake-up.

While connected, click the computer name or the LAN/Tail badge on the toolbar. The computer popover shows the server version and update notices. **Wake a computer** appears when the remote TailRemote host advertises eligible offline computers over Tailscale. Select a computer to ask that host to send the packet. The viewer rechecks eligibility before sending.

### Local network preference

On a saved computer, **Wake via TailRemote** asks the local host to choose a path when its directory reports an eligible offline peer. Packet delivery does not confirm that the device woke. Discovery latency and the WebRTC media round trip measure different paths.

If another viewer is active, review the takeover prompt. Reverse control requires separate approval through Tailscale. When a Mac reports no displays, you can approve creation of a 1920 × 1080 virtual desktop. The viewer leaves this desktop available after disconnecting. If setup fails, reconnect to inspect the display list before trying again.

The Discover list refreshes every 25 seconds and updates as Bonjour services appear or disappear. Existing rows stay visible during checks. If a computer stops responding, Discover checks again after six seconds before removing it. Discovery and saved rows share status and service requests across windows for six seconds. Manual refresh and network changes invalidate these results. Pairing and authentication always perform fresh checks. A generic passcode challenge at a manually saved LAN address shows **Unverified** until pairing. The host must identify itself as TailRemote, or return a passcode challenge for a LAN-only TailRemote service. Discovery sends no passcodes. The LAN badge for a dual-route discovery requires a responding local listener verified against the host’s HTTPS status. Hover over the connected computer name to check the active route. Direct Network must be enabled on the host for direct connections. No subnet or port scans run.

Select a saved computer to see both addresses. The viewer learns the local address from the host over Tailscale HTTPS when you first select an older entry or connect. **Edit Computer** accepts a private IPv4 address and an optional port (default 7444). Leave the field blank to track address changes automatically. A manual address must match a local interface and active Direct Network listener reported by the same Tailscale host. The viewer never sends a saved passcode to an unverified edit.

**Connect** prefers an existing pairing on the current network. Choose **Options → Pair with LAN…** to set up or replace a pairing. If a saved computer has no pairing on this network, the viewer uses Tailscale automatically when available. A LAN-only entry prompts for pairing on first connection. **Options → Use Tailscale Only** skips LAN for one connection. Discover uses the same preferences for matching saved computers. Quick Connect and unsaved computers can prompt for pairing during setup. LAN-only computers can advertise their direct service through Bonjour.

On a trusted LAN, a saved computer can connect without contacting Tailscale first. The viewer checks the current subnet, gateway-scoped local pairing, TailRemote listener and local neighbor table. The network interface and a fingerprint of the host hardware address must match the saved destination. If those checks fail, the viewer checks the current addresses over Tailscale HTTPS. The viewer updates automatically learned addresses when the host changes IP. These checks help prevent reuse after a DHCP address change. They do not protect against a hostile network.

**Only pair on a trusted LAN.** TailRemote Direct Network uses plain HTTP for the passcode, session setup, clipboard and file transfers. Anyone monitoring that traffic could read them. Choose **HTTPS + direct media** to encrypt setup while permitting a direct route. **Tailscale only** restricts the media route too. Without a recognizable gateway, the passcode lasts for one session. A gateway fingerprint helps prevent accidental reuse, but cannot authenticate a hostile LAN.

In the pairing window, enter the passcode or paste the full Direct Network link copied from TailRemote on the other Mac. The link must match the displayed IP address and port. The client extracts the passcode locally without opening the link or saving the URL. Treat the link like a password.

Saved computer details separate a responding LAN service from a saved pairing. The check uses record metadata only. Connecting can still require Tailscale verification when the trusted route changes or the passcode cannot be read. Click a toolbar measurement to see any fallback reason, the setup route and the actual media path.

### Local LAN passcodes

After upgrading from Keychain storage, select the saved computer and choose **Options → Pair with LAN…** once on each trusted network. Enter the other Mac’s TailRemote Direct Network passcode. The viewer does not request the macOS login password. It never reads, imports, or deletes the old **TailRemote LAN** Keychain items. The build tool still uses the existing code-signing identity.

After successful authentication the viewer encrypts each pairing using CryptoKit HPKE (P-256, SHA-256, AES-256-GCM). The computer address and gateway/subnet fingerprint bind the encrypted record to its destination and network. The viewer stores the ciphertext, encapsulated key and device-wrapped Secure Enclave key under `~/Library/Application Support/com.mriverodorta.TailRemoteClient/LAN Pairings/` for public builds. Development builds use `local.tailremoteclient.viewer` instead. The directory has mode 0700 and each file has mode 0600. No raw private key or plaintext passcode goes into the app bundle, preferences, or pairing files. A different Mac requires pairing again. If secure storage fails, the viewer reports the error and never falls back to plaintext.

The viewer can use a pairing without a confirmation while this Mac is unlocked. This protects stored data against copying to another Mac. It does not isolate the files from software running as your user on this Mac. Choose **Options → Forget LAN Pairings…** to clear all locally encrypted pairings for the same destination, including aliases. Removing a sidebar entry alone preserves the pairings.

The viewer tries the paired LAN connection first. If WebRTC is still checking network paths after seven seconds and neither video nor controls have started, the viewer can make one more attempt on the same route. This also applies to HTTPS and Tailscale-only setup. The viewer checks that no other viewer took over. Both attempts share the original 15-second wait for video and controls. The viewer reuses the authenticated session without resending your passcode. If LAN setup fails, it tries Tailscale when available. A rejected saved passcode is discarded. After an interruption the client releases input and can try three fresh connections, with delays of one, two and four seconds. Cancel stops recovery. The client rechecks the LAN identity during a session and before HTTP requests. It never replays input. Recovery requires network access and may leave a session on the host until its timeout. Disable automatic reconnection under **Connections** if you prefer manual recovery.

For computers with a Tailscale address, **HTTPS setup · Direct media allowed** uses HTTPS for signaling and clipboard transfers while allowing a direct media route. **Tailscale only** also filters WebRTC candidate addresses in the offer and answer. This requires Tailscale on both Macs. LAN-only entries always require a trusted local network.

### Multiple monitors

In **Single** view, open **Displays → Display settings → Physical resolution** to choose a mode reported by the remote Mac. Confirm the change only if everyone using that Mac can tolerate a temporary resolution change. The host may move windows. Use **Restore original resolution** when available. The viewer checks that it has the only active session. Automatic matching continues to use a virtual screen.

The title bar and full-screen toolbar show numbered monitors when the host has multiple displays. Click a number to switch directly. The resolution moves to the selected monitor. This includes an iPad extending a remote Mac through Sidecar when the host lists it as a display. Reduce Motion disables that animation. Narrow windows use a compact layout. Click the selected monitor or the down arrow to open **Displays**. Live thumbnails show each active desktop. Numbered illustrations identify screens without an active video stream or a usable frame. The selected screen has a checkmark. Hover over a preview for its full name and keyboard shortcut.

The preview grid samples incoming frames locally, up to twice a second per display. In Low Power Mode or when the renderer reports dropped frames, the limit falls to one thumbnail every two seconds. In **Single**, only the displayed stream can supply a live preview. In **Combined** and **Separate Windows**, each active stream supplies its own preview. The viewer starts no additional streams, requests no extra frames and writes no thumbnail files. Moving to another menu page or closing Displays stops sampling. TailRove discards the live display cards and keeps only confirmed desktop previews in session memory.

- A drawing tablet uses native pen input when the server advertises support. Pen strokes stay on their starting display. Earlier hosts use the existing mouse controls.
- On Mac servers from 2.5.1, right-click the keyboard icon and choose **Switch Korean / English · 한/영**. With a Korean input source, the Lang1 key also sends the Korean toggle. Other input sources keep the original mapping.
- **Control-Command-1 through 9** select a monitor by number. **Control-Command-0** resumes automatic matching. These shortcuts work during keyboard capture. Numbered display buttons and shortcuts keep keyboard and gesture capture active. In Separate Windows, capture follows the window you select. When a single video stream changes displays, the viewer releases held keys and mouse buttons and discards input until it confirms the new picture. Grab Audio stays with the session.
- **Workspace settings → Start on** saves the starting physical display for that computer. It uses the host’s display ID, so two monitors can share a name or resolution. If the preferred display is missing at connection time, the viewer opens the main display and keeps the preference. Picking a numbered monitor changes only the current session.
- **Workspace settings → Arrangement → Arrange** lets you drag the monitor tiles to match your desk. The viewer saves this diagram locally. It never rearranges the remote Mac’s screens. TailRemote Server 2.4.0 reports monitor names and sizes but omits desktop coordinates.
- For the **actual Mac arrangement**, open **Settings → Access** on the remote Mac. Choose an approved viewer and enable **Share screen positions**. This shares monitor coordinates over Tailscale during a matching session. The viewer checks positions before opening extra streams, including on automatic restore. Without permission or a reply, the manual arrangement stays available. Changing the approved viewer resets all its permissions.

### Simultaneous viewing

Connect to a Mac with two or more physical displays and click the arrow beside the monitor numbers. An iPad extending the Mac through Sidecar counts as a physical screen when the server lists it that way.

- **Combined** fits all physical displays into one window or full screen. The layout uses the shared positions, your local diagram or a horizontal row. Overlapping screens move apart. Click inside a screen to control it. The bandwidth reading combines the streams. Other readings describe the original stream.
- **Separate Windows** opens a native window for each screen. The app uses additional local displays when available and tiles windows when they fit. Each window can go full screen. Use the monitor numbers or Control-Command-1 through 9 to bring a window forward. The power button in an extra window closes that display. Disconnecting the original viewer closes the whole group.
- **Single** keeps the chosen window’s display. In Combined, select a preview to target Playback and Remote Spaces without closing other streams. Choose **Single** from the layout menu to view that screen alone, or use its keyboard shortcut. Control-Command-0 returns to one screen and resumes automatic display matching.

**Drag windows between screens.** In Combined or Separate Windows, hold a window’s title bar and drag it into the other remote desktop. Keep both viewer windows visible. On the remote Mac, run the updated TailRove, allow Accessibility, turn on **Settings → Access → Move windows on this Mac**, and enable **Allow workspace restore and cross-display dragging** for the approved viewer. The clients use the existing Tailscale control connection even when video travels over LAN. Grab Audio can stay off. The remote client handles only TailRemote’s mouse events during the approved multi-display session. Without this connection, each drag stays on its original screen. The server needs no changes.

The client uses one WebRTC stream per screen on the same authenticated host connection. Switching between Combined and Separate Windows reuses those streams. All streams share the network policy. Each display has its own playback mode. If a secondary stream fails, the client pauses its input and attempts a bounded reconnect. A removed display closes its pane. If only one stream remains, the viewer returns to Single. The viewer restores a remembered layout when the host has compatible screens.

**Optimize multiple displays for motion** is on by default. For large desktops totaling over eight megapixels, the viewer requests smaller streams to reduce encoder load. For two screens, the maximum video dimensions are 2304 × 2304 per screen. The host chooses an aspect-preserving size within those bounds. This does not change the display settings or move windows. The viewer asks the server to change the video size in place. Entering or leaving simultaneous viewing can briefly reconnect the main stream if the server does not confirm the change. Single view restores full resolution. For sharper text, choose **Single** and turn off motion optimization in **Workspace settings → Streaming settings** before opening both screens again. The choice is saved per computer.

Each additional screen has its own WebRTC network and processing threads. Opening another screen can take a few seconds. The first screen can keep receiving frames during setup. Automatic requests up to 60 FPS per display during simultaneous viewing. The host may encode fewer frames when multiple displays are active. Compare the host, decoded and displayed frame rates in diagnostics while both displays are moving. Try **Smooth** for video with recurring network pauses, or select one screen to reduce the load on the host.

Multiple streams use more network bandwidth and decoding power. Both layouts pause automatic virtual display matching. Switching layouts suspends handoff during negotiation and preserves the saved playback choice. Multi-display Grab Audio requires separate approval. The optional remote client manages windows during an approved extended desktop session. Standard playback uses one audio stream across the windows and leaves the remote speakers unchanged. No changes to TailRemote Server are required.

### Add, resize or remove a virtual display

**Settings → Display → Virtual display refresh rate** applies when creating or resizing a virtual screen. Choose monitor matching, 60 Hz or 120 Hz. The host determines the actual refresh rate. Check Connection details after the change.

Open **Displays** with the arrow beside the resolution.

- **Match main display** uses the remote Mac’s main screen size and Retina scaling by default. Choose **Match local monitor**, a preset or **Custom** to override it. Custom dimensions are desktop points. **Retina** doubles both pixel dimensions, so 1920 × 1080 points becomes 3840 × 2160 pixels. The resolution menu shows the desktop size. The toolbar reports the video size, which can be lower with motion optimization.
- Click the **Add virtual display** tile, choose a resolution and confirm with **Add Virtual Display** to create a desktop while staying in **Single**. The current physical display stays in view. Select the new number to view the virtual desktop. This uses one video stream and leaves Grab Audio alone.
- To resize an existing virtual display, select its preview, open **Display settings**, choose a size and click **Apply Resolution**. The display stays in place in Single, Combined or Separate Windows. The client waits for a fresh video frame before sending input to the resized desktop. It remembers the last successful choice for this computer. Choose **Match main display** again to follow the remote main display.
- Hover over the virtual preview and click the **×** in its upper-left corner. Choose **Remove** to confirm or **Cancel** to keep it. The main viewer also offers removal in **Workspace settings**. If you are viewing the virtual desktop, the client switches back to a physical display first. In **Combined** or **Separate Windows**, removal also closes the extra stream. macOS may move windows to the remaining display.
- Removal also works for a TailRemote virtual display left behind by an earlier session. The client checks for other sessions, a physical display and a matching virtual display before removal. It leaves shared displays and temporary modes alone. Automatic cleanup only removes a display the current session created.

### Extend a Mac with one display

A remote Mac with only its built-in panel can supply a second, independent desktop. Use the existing TailRemote Server on that Mac. The remote client companion is optional.

1. Move the viewer to the local monitor where you want the remote Mac’s main screen. For two full-screen windows, take this window full screen first.
2. Open the arrow beside the resolution and choose **Separate Windows**. This can create the virtual display directly. The viewer prefers another external monitor for the extra window. The virtual desktop starts at your selected resolution. With **Match display size in full screen** enabled, the first full-screen view matches the local monitor, including Retina scaling. Leaving full screen keeps that resolution. Moving the window to a monitor with a different size or scale updates the virtual desktop after you finish dragging. This applies only to a virtual desktop created by this connection. **Apply Resolution** overrides automatic sizing until you enter full screen again. Automatic changes keep your manual preset for new desktops separate from the resolution saved with the workspace. The original window shows the remote physical screen at its own aspect ratio. It may have margins if your monitors differ.
3. Choose **Combined** to see both desktops in one window. Separate Windows tiles both windows when space permits.
4. Choose **Single** on the main window or close the extra window. The second desktop stays available on the remote Mac. Select **Combined** or **Separate Windows** to see it again. **Automatic** ends the extension and resumes full-screen matching.

### Remember a workspace

In the main viewer, open the arrow beside the displays and choose **Workspace settings**. Each computer has three independent preferences. All start enabled.

- **Keep virtual display until disconnect** closes the second video stream when you return to the main screen. Windows on the hidden desktop remain there. Turn this off to remove the hidden desktop and bring its windows back immediately.
- **Remember display layout** reopens the last successful **Combined** or **Separate Windows** layout on reconnect, including after you quit the viewer. Temporarily showing only the main screen keeps the saved layout while the extension exists. Newly saved layouts record physical display identifiers. If the set changes, the viewer starts in Single. Separate Windows remembers local monitor assignments, relative window frames and full-screen state. With display matching enabled, the viewer saves the matched virtual resolution for this computer, even if you leave full screen before disconnecting. On reconnect, it creates the virtual desktop at the matching resolution before restoring windows or starting the second stream. If you change monitors or Retina scaling, the viewer uses the current monitor size. Without the saved monitor or a replacement, it uses your configured resolution. The viewer falls back to available screens when assignments no longer fit.
- **Restore window positions on reconnect** returns still-open windows to the virtual desktop when the client recreates it. On normal disconnect, the remote client records their frames and moves them to the physical display before the viewer removes its temporary screen. If your new monitor has a different size, the client adjusts the frames to fit.

Window restoration requires TailRove on the remote Mac. Grant Accessibility, enable **Settings → Access → Move windows on this Mac**, and enable **Allow workspace restore and cross-display dragging** for the approved viewer. The clients use the existing Tailscale control channel even when video uses LAN. Leave Grab Audio off if you only need windows. Without the companion, the viewer still supports retaining the screen and remembering the layout. macOS handles window placement.

The viewer reports unconfirmed saves. The remote client verifies final frames and reports moved, unchanged and skipped windows. The remote client keeps window references and frames in memory. It never reads window titles or contents for restoration. Closing a window, quitting the remote client, disabling window management or changing the approved viewer can invalidate the saved positions. The client never relaunches closed apps. macOS can prevent movement of full-screen windows or windows in other Spaces.

The viewer keeps an existing host virtual display at its current size unless you explicitly resize it. It restores that display’s original mode when you disconnect, provided the display is unchanged and no other viewer is using it. Motion optimization can reduce the second stream’s video dimensions while the main stream stays native. The same audio and display matching limits apply as with multiple physical screens. The app waits for cleanup on normal quit. A network outage, force quit or another viewer can prevent removal. Check the host’s displays before reusing a leftover virtual display.

### Full-screen display matching

By default, windowed sessions use the remote Mac's original display. Click the resolution to select a display from the current list. The viewer refreshes this list during the session. Manual selection suspends matching for this session. Select **Automatic** to resume. Turn off matching in **Display** to keep the original size even in full screen. In full screen, the client compares that display with the local screen containing the viewer, including Retina scaling. If they match, the client keeps the original display. Otherwise it switches the live session to a matching TailRemote virtual display. This extends the remote desktop. By default, windows stay on the original display.

On exit, the client switches back to the original display. It removes the virtual display it created or restores the previous virtual resolution on the host. It also attempts cleanup on disconnect and normal quit. The client avoids resizing physical displays or changing a virtual display shared with other sessions. If matching fails, the viewer keeps the original view and shows a notice. If the connection fails during cleanup, the remote Mac can retain a virtual display. Use **Displays → Workspace settings → Remove Virtual Display** to remove an unused virtual display after reconnecting.

For one display, both the title bar and the floating full-screen toolbar show **Physical** or **Virtual** beside the incoming video resolution. Narrow windows use the display icon. At the smallest sizes, hover over the route and resolution to see the computer name and display type. The indicator follows the display selected by the host, even when both displays have the same pixel dimensions. On macOS 26 and later the floating toolbar uses Liquid Glass. Earlier versions use a translucent material. Reduce Transparency gives the toolbar a solid background.

In full screen, move the pointer to the top edge. The toolbar slides in immediately below the remote menu bar without resizing the video. Select **Pin toolbar** next to Disconnect to keep the toolbar visible. Select **Unpin toolbar** to restore automatic hiding when you move below it or click outside. Each viewer window starts unpinned and remembers its own choice through full-screen changes until you close that window. The remote desktop receives clicks beside the toolbar.

During display changes the client releases input and waits for a new frame after the host confirms the selection. If the new picture does not arrive, select another display or reconnect. Shared displays remain in place. The client checks ownership again on disconnect before retrying cleanup.

### Session toolbar menus

The same three buttons appear in the window title bar and the floating full-screen toolbar. Hover over an icon to see its name.

| Button | Menu | Controls |
|---|---|---|
| Sliders | Display preferences | Remember settings, fit the stream to the window, reduce covered bandwidth and allow HDR |
| Eye | Viewing options | Actual pixels, reset to fit, pin the toolbar and show compact statistics |
| Speedometer | This stream | Quality profile, custom frame rate, bitrate cap and retrying a failed rate change |

Open **Displays** and select the numbered preview. Choose **Interactive**, **Balanced** or **Smooth** under **Playback**. **Remote Spaces** controls the same display. In Separate Windows, use each window’s own menu. Turn on **Display settings → Remember on this display** to keep the choice after disconnecting. Hosts without a display list keep one playback preference under **This stream**.

The **Display** picker also selects the stream for quality and diagnostics. Viewing options apply to the current viewer window. Click the performance readings to see connection details, charts and benchmarks. In the narrowest windows a chart icon and FPS reading open the same details.

### Video performance

Choose **Settings → Display → Streaming** for new connections or set a per-computer override. On compatible hosts, **This stream** on the toolbar changes one active stream for the session. Targets are upper limits. Screen activity, capture, encoding, the network and local presentation determine the delivered rate.

| Profile | Requested FPS | Bitrate cap per stream |
|---|---:|---:|
| Automatic | Up to 120 on a single screen | Up to 40 Mbps |
| Data Saver | 30 | 5 Mbps |
| Low Data | 30 | 3 Mbps |
| Balanced | 60 | 15 Mbps |
| High Quality | 60 | 25 Mbps |
| Ultra | 120 | 50 Mbps |
| Custom | 30, 60, 90 or 120 | 1–50 Mbps |

Low Data also requests a 1080p capture limit in Single view. Hosts that cannot confirm resizing keep the current picture size. Temporary failures retry with increasing delays. Single-view window limits do not carry over to other displays. **Display preferences** on the toolbar can fit capture to the window's backing pixels. These options resize the stream without changing the remote desktop mode.

**Remember on this display** saves the current stream profile, playback, HDR preference and bandwidth options for this computer and display ID. Temporary settings survive automatic reconnects and clear when you disconnect. Color changes can trigger a brief reconnect on an idle single display. **Reduce bandwidth when covered** waits for full occlusion before applying the background target. Keep the global hidden-viewer limit enabled to use it.

**Viewing options** offers 1:1 pixels in Single and Separate Windows, a compact overlay and toolbar pinning. Option-scroll pans locally. Control-Option-Command-0 resets to Fit. Pinch remains remote.

**Diagnostics and benchmark** records 30 seconds of samples even if you close Connection details. Repeat the same activity on each route. The previous complete, consistent summary stays in memory for comparison. Changing the route, display, profile or resolution marks a mixed run. The client marks a run incomplete when coverage falls below 24 seconds or 80% of elapsed time. Active averages exclude quiet desktops. Time-weighted decoded FPS includes measured pauses. Missing intervals appear separately. Preview the report before copying it to this Mac. It excludes names, addresses, session IDs, files, clipboard content and original error messages. Server notices are informational. Manage server updates on the remote Mac.

Automatic considers both screens’ refresh rates. It reduces limits during sustained loss, jitter, increased round-trip time or processing pressure and raises them gradually after recovery. Hosts without refresh data start at 60 FPS. A rejected custom offer can retry with the previous 60 FPS settings. Playback buffering remains a separate choice.

With **Reduce bandwidth when viewers are hidden** enabled, hiding the app or minimizing a viewer lowers the requested rate to 30 FPS and at most 3 Mbps after two samples. Restoring the viewer requests a fresh picture and restores its normal target. The connection and audio settings stay in place.

Both toolbars update the following readings approximately once per second. For example, **3456 × 2234 | 3.7 ms | 60 FPS | 6 ms RTT | 11.2 Mbps**.

- **ms** shows average decoding time per frame on the viewing Mac. It excludes network delay.
- **FPS** counts frames decoded per second. The host may send fewer frames, especially for a still desktop.
- **ms RTT** shows the latest round-trip time on the selected WebRTC media path. The same measurement can appear across several updates.
- **Mbps** shows the combined receive and send rate on that path, including active audio and control traffic. This measures actual WebRTC traffic, excluding link overhead and separate HTTP requests. It does not measure network capacity.

A dash means a measurement is unavailable. Until WebRTC identifies the media route the badge shows an ellipsis. Its tooltip distinguishes session setup from media. The viewer resets the bandwidth interval when the network path changes. An interval without decoded frames shows **— ms | 0 FPS**.

In **Single**, open **Workspace settings → Streaming settings** and enable **Adapt secondary streams under sustained load** to try automatic quality changes with motion optimization. It starts off. **Preserve detail** can exempt one secondary display. The client looks for sustained differences between decoding and presentation. It waits at least 45 seconds between changes. The viewer uses live stream resizing when the server confirms support. Otherwise it briefly reconnects only the affected secondary stream. Dragging, held keys, pending paste and Grab Audio suspend this adjustment.

Click any measurement for the last 60 samples of latency, decoded frame rate or throughput. The panel shows the requested limits, remote refresh rate, encoder, average encoding time, host HDR and direct or relayed Tailscale path when reported. It also shows the server version when available, stream color, codec, host average, jitter, loss, freezes, decoder and presentation statistics, and audio status. The graph uses elapsed time. Delivery gap reports the 95th percentile and longest interval between WebRTC frame callbacks in milliseconds. Scheduled gap measures the intervals the viewer requests from AVFoundation after buffering. It cannot measure physical screen refreshes. The raw gaps include idle periods. Diagnostics mark confirmed idle screens and the first sample after idle. Select a display to compare native and delivered pixels, host, decoded and displayed FPS, and per-stream bandwidth. The main panel also shows the combined throughput. The WebRTC freeze counter measures interruptions before the presentation buffer. The renderer identifies AVFoundation or the Metal fallback. Displayed FPS requires macOS 14.4 or newer and the native display renderer. Missing data appears as a dash. The host average and current one-second samples use different measurement intervals.

**Use HDR on compatible displays** is on by default. The viewer requests HEVC Main10 when the host advertises HDR on the selected display and the target monitor supports extended dynamic range at connection time. Disable it globally or per computer, then reconnect to apply. H.264 always uses SDR. The HDR badge reflects actual 10-bit PQ video with BT.2020 primaries. A virtual display can stay SDR while another stream uses HDR10. AVFoundation handles presentation when you move a window between monitors. The viewer checks hardware Main10 decoding before requesting HDR. Data Saver and Low Data use SDR. An idle single physical display can reconnect after a change remains stable for two seconds. Input capture, transfers, active audio, virtual display management and multiple streams can defer the change. Reconnect manually to apply it sooner. Diagnostics show the requested color and the color received, the playback clock, startup retries and whether the server reports pen and device ID support. Reports omit the ID.

**Automatic** prefers hardware HEVC when the host advertises H.265 and the Mac supports it. A failed HEVC startup can retry H.264. Select **H.264** to skip HEVC. The **HEVC** preference also permits fallback. **Interactive** presents frames as soon as possible. **Balanced** can buffer up to 50 ms. **Smooth** allows up to 115 ms for video playback. The viewer compares frame arrival times with the source timestamps, holds a reserve across recurring bursts and reduces it as delivery stabilizes. These limits cover the viewer’s added delay. Switching from Smooth drains the existing queue gradually. While audible tracks share a WebRTC stream, the viewer lets WebRTC synchronize playback and drains its extra video queue. The selected mode resumes after you mute or stop playback. On hosts with separate streams, extra buffering can put video behind audio. No profile can supply frames that the host does not send.

The client acknowledges the first decoded picture and requests keyframes before escalating a stall. A takeover, direction change or lock notification stops automatic reconnection. Choose **Try Again** to reconnect manually.

When the video goes quiet, the viewer checks whether the server is still encoding frames. A stationary desktop can remain idle. If encoding continues without incoming video, or the session disappears from successive status checks, the viewer suspends input and releases keyboard capture before recovery. Playback changes grow or drain the presentation buffer gradually. Missing status replies alone do not force a reconnect. When a visible AVFoundation renderer stops presenting advancing video, the viewer pauses input and flushes the renderer before attempting a reconnect.

The viewer passes native VideoToolbox pixel buffers directly to AVFoundation for presentation. This avoids converting each frame to planar I420. WebRTC's Metal renderer handles unsupported buffers or presentation errors.

### Audio and optional remote features

TailRemote Server alone provides the desktop, input, clipboard, supported display changes and WebRTC audio. No remote viewer is required. The **speaker** on both toolbars mutes or unmutes this stream on the viewing Mac. It never changes the remote speakers. Use the normal macOS volume keys or Control Center for playback volume. Keyboard capture leaves those keys on the viewing Mac. The viewer has no separate volume slider. Playback starts muted for new computers. On a server-only connection, the speaker starts and stops transmission without changing the remote speakers. Audio negotiation requests a receive-only Opus track and never sends microphone input.

**Grab Audio** appears only when a compatible TailRove on the remote Mac confirms access to a supported output. On that Mac, open **Settings → Access**, select the authorized viewer and enable **Allow Grab Audio**. For simultaneous viewing also enable **Allow Grab Audio across multiple displays**. The second permission starts off. Only the primary stream carries audio. Moving windows and controlling audio have independent settings. Turn off **Allow Grab Audio** to disable only speaker control. Choose **Nobody** to revoke all viewer permissions. Both Macs currently need their local TailRemote address and Tailscale for this option, even during LAN streaming.

When Grab Audio is available, the speaker stays disabled until you click the **headphones** on either toolbar. The blue background means this Mac has control. The speaker button can silence local playback without releasing control. Click the headphones again to stop local playback and restore the remote output, even if you muted playback here. Release negotiates an inactive WebRTC audio track with the existing server. The viewer compares packet counts for the same audio streams. If WebRTC removes or resets its counters, the status reports inactive negotiation with packet flow unconfirmed. Grabbing again reuses the same session. Muting while grabbed keeps the audio stream available for immediate unmute. The remote volume level never changes. The viewer remembers your playback choice per computer. A session that ended with Grab Audio muted starts on the remote Mac to avoid silently muting both Macs. Audio control affects everyone using that output. The remote client listens on UDP 37446 on its Tailscale IPv4 interface only. It accepts control from the selected peer during one matching live session or an explicitly approved, exact group of sessions. An unrelated session prevents renewal. Audio stays on WebRTC. The client restores output on release, normal quit or after four seconds without renewal. While the client owns mute, a second copy of the same executable waits on a private pipe without a GUI or network access. If the remote client crashes, this process tries to restore the original device after checking its identifier. If the device disconnects or both processes stop, check mute manually. Diagnostics distinguish remote output restoration from WebRTC stream shutdown. The remote audio listener waits for socket activity and checks its interface after network changes. A release confirmation requires an acknowledgement from the remote helper. Older helpers can release audio without acknowledging it.

### Window management on the remote Mac

Install the same TailRove app in Applications on the remote Mac alongside the TailRemote host. On the remote Mac, open **Settings → Access → Window Management**. Enable **Move windows on this Mac** and grant the client Accessibility access. Select **Settings → General → Open at login** to keep it available after login. The menu bar icon shows its status. You can close the viewer window while it runs. Quitting stops window management.

While window management is enabled, the client responds to display, app, Space and wake events. Foreground changes trigger checks of recently active apps. Periodic checks reconcile the complete list. A timeout retains earlier observations without moving a window from stale data. It keeps the latest physical window positions and sizes in memory. This includes windows macOS automatically moves when a previously used display reconnects. For automatic full-screen matching, the client checks the local host's own Tailscale status URL. It looks for a single stream with a resolution unique to the virtual display. It moves movable app windows from the physical screens, keeping their original frames in memory. Maximized windows expand or shrink to fill the virtual desktop below its menu bar. The client restores the saved sizes and positions when the stream switches back, the virtual display disappears, or window management stops. Window management alone does not open a network listener. It does not read window titles or save a list of windows to disk.

macOS and individual apps can restrict movement of minimized windows, native full-screen windows, dialogs and windows on other Spaces. Windows opened after the switch use macOS's normal placement rules. A forced quit loses the in-memory positions.

Regular typing and mouse input always go to the remote desktop. Click the **keyboard icon** in the window title bar or full-screen toolbar to send shortcuts to the remote Mac. You can also press **Control-Option-Shift-G** in either mode. The keyboard icon turns blue while capture is active. Command-Tab switches remote apps, Command-Q quits the remote app, and Control-Command-F toggles the remote app's full screen. Hold Command while pressing Tab to keep the remote switcher open.

### Copy and paste

Use **Command-C** and **Command-V** to copy plain text and links between Macs in either direction. This works in a window and in full screen, with or without shortcut capture. To paste locally, switch to a local app first. Allow a moment for the remote host to report the copy. A newer local copy takes priority over a delayed remote update.

All panes for the same computer share the last copy operation. After copying a remote file, pasting in another pane keeps the remote copy intact instead of inserting old local text.

The viewer accepts remote text after Command-C or Command-X. It reads and sends local text only on a remote Command-V. Copying and pasting within the remote Mac keeps the original remote clipboard formats. Overlapping copy notifications trigger one fresh text read after a short delay. Clipboard updates expire three seconds after the shortcut. The cross-Mac limit is 2 MiB of UTF-8 text. The client excludes concealed and transient local pasteboard items. Enable **Include formatting when pasting text** under **Settings → Privacy** to send HTML alongside the text when both fit. Plain text remains the fallback. TailRemote Server 2.5.0 returns plain text for remote text copies.

#### Files and images

Enable **Allow file and image transfers with confirmation** in Privacy or Computer Settings, then reconnect. Each transfer requires confirmation. LAN setup uses unencrypted HTTP for file contents and names. Choose **Require HTTPS for clipboard and file requests** to verify the active LAN session through its saved Tailscale address. Requests stop when verification fails. The LAN passcode and session setup still travel over HTTP. Choose HTTPS setup to protect them too.

- Drag files or folders from Finder onto the desired remote display. Review the detected app, Finder folder, Desktop or Downloads destination. For apps, the host may drop or paste the files. The viewer checks the target again after uploading. Check a pending drop before repeating it. The viewer skips hidden items and rejects links and packages. Compress packages first.
- With local paste enabled, copy files or a screenshot locally and press **Command-V** in the viewer. Confirm the transfer. Press **Command-V** again in the destination app after the remote clipboard is ready. This prevents delayed input from reaching a different app.
- With remote copy enabled, select files in remote Finder and press **Command-C**. Choose a local folder when prompted. The server supplies up to 16 nonempty files per copy. Save remote screenshots as files first. Compress remote folders before copying.
- The client checks each selection again and makes a private temporary copy of one upload at a time. Keep enough space on the Mac for the largest file. If a source changes, select it again. The client checks the local session for each item and periodically verifies the remote session during batches. Downloads check temporary storage separately when you choose an external volume.
- Cancel in the progress sheet to stop the remaining transfer. Completed files stay in place. Retry restarts only the failed item. An ambiguous upload failure requires checking the destination first. Downloads never replace existing files or open automatically. TailRove checks the staged copy and adds the macOS quarantine marker before the file appears under its final name. If a volume cannot preserve the marker or save the file without replacing another item, choose a local folder.

### Hide and restore all remote windows

Press **Control-Option-Shift-Command-Escape** (Hyper–Escape) to hide TailRove and work on the local Mac. Press it again from another app to restore the windows. This works in a window, in full screen, and with Combined or Separate Windows. The client keeps the sessions and virtual displays connected. AppKit preserves the windows and their positions on the same displays. Hiding releases held keys and mouse buttons. The focused viewer can resume an active capture when you return. Audio settings stay unchanged.

Under **Settings → Input → Hide or show all remote windows**, click the shortcut and press a new combination. Use a modifier with a key, or a function key. Press Escape alone to cancel. The **…** menu restores the default or disables the shortcut. If a shortcut is unavailable, try another combination. Avoid shortcuts you use in other apps. The client registers this shortcut globally only while a remote viewer is open or awaiting restoration. During capture, the viewer also recognizes its F20 Hyper mapping. Other apps control their own Hyper mappings while the viewer is hidden.

You can also use **Window → Hide All Remote Windows** and reopen the client from the Dock. Hiding applies to the entire client, including its Settings window. It does not lock the remote Mac.

### Shortcut capture

Shortcut capture requires permission for **TailRove** under **Privacy & Security → Device Control and Data Access** (called **Accessibility** on older macOS versions) on the viewing Mac. This permission is separate from the TailRemote host's permissions. If macOS requests permission, grant it and try again.

When migrating from ad hoc signing or replacing the signing identity, grant access once for the new identity. If the switch is already on but the client still asks for permission, select the viewer and remove that entry with **−**. Leave **TailRemote** alone. Click **+**, press Command-Shift-G and select the installed viewer (`TailRove.app` for public builds or `TailRove Dev.app` for local development). Adding the app without first removing the old entry can leave the old approval in place.

The client installs a temporary keyboard event filter only during opt-in capture in the focused viewer window. It forwards key presses and releases without recording text. In this setup, Raycast maps Caps Lock to F20. During capture, F20 acts as Control-Option-Shift-Command for remote Hyper shortcuts. To send a literal F20 instead, choose **Settings → Input → F20 during capture → Send F20**. Release and resume capture to apply the new mapping. The “Limited capture” message means macOS only allowed filtering after hardware-level shortcuts. macOS, Secure Input and utilities that handle keys earlier may reserve some combinations.

After you enable capture, moving the pointer outside the viewer window or switching away pauses it. You can still use the title bar without leaving the window. Move the pointer back over the remote desktop to focus it and resume capture automatically. The viewer skips automatic focus during a drag or when another window covers the pointer. Clicking the remote desktop also resumes capture if macOS keeps focus elsewhere.

Press **Control-Option-Shift-G** again or click the highlighted keyboard icon in the toolbar to turn off capture and automatic resume. Then Control-Command-F exits the viewer's full screen. You can always exit with the toolbar. Entering or leaving full screen or disconnecting clears capture. Use the keyboard button to start again.

TailRemote refuses connections from a computer to itself. For a connection error, check that the remote host is awake, its address is current, and its screen and input permissions are enabled.

### Remote Spaces and trackpad gestures

The viewer follows cursor shapes reported by the host. Pinch over a remote application that supports magnification. Back and forward mouse buttons use the native remote input channel. Disable them under **Settings → Input → Mouse** if your mouse driver assigns its own actions.

In a window or full screen, enable keyboard capture with the keyboard button or **Control-Option-Shift-G**. Point at the remote desktop you want to control. In Combined, the pointer selects the pane. In Separate Windows, capture follows explicit numbered display selections. Switching to another app or window normally pauses capture.

- Swipe horizontally with the three- or four-finger gesture configured for switching Spaces on your Mac. One completed gesture sends one **Control-Left** or **Control-Right** shortcut.
- Swipe up for **Mission Control** or down for **App Exposé**. These send **Control-Up** and **Control-Down**. App Exposé shows the active app’s windows.
- In the display menu, **Remote Spaces** offers the same four actions without capture, including in windowed mode. These buttons move the remote pointer to the center of the selected display.

**Numbered desktop shortcuts.** Run an updated copy of TailRove on both Macs. On the remote Mac, open **Settings → Access**, select the approved viewer and enable **Share desktop order and active Space**. The viewer reads desktop positions and the current selection through the private Tailscale connection on UDP 37447, even when video uses LAN. This permission operates independently of the audio and window controls. It receives no window names or desktop screenshots through this setting.

Open **Displays** and select a screen. When that screen has multiple desktops, the row below **Remote Spaces** highlights the current desktop. Select a number to switch. The numbers follow that screen’s desktop order. Full-screen apps have no numbered buttons. TailRove uses the existing Control-Arrow shortcuts and checks each step, including steps past full-screen apps. Keep the menu open until the switch finishes. TailRove stops if the order changes or the remote Mac cannot confirm a move.

**Small desktop previews.** The active desktop reuses the selected display’s decoded preview up to once a second while the menu is open. Under load or in Low Power Mode it can update less often. An inactive desktop shows its last confirmed view from this session. Hover for its status. Desktops without a preview have numbered placeholders. The viewer never switches desktops to collect images. The default behavior adds no video streams or capture permissions. Changing the desktop order, losing confirmation or disconnecting clears the stored views.

**Optional remote previews.** To see desktops before visiting them, open **Settings → Access** on the remote Mac. Choose the approved Mac, enable **Share desktop order and active Space**, then separately enable **Share inactive desktop previews**. Allow Screen Recording for TailRove and reopen it if macOS asks. This grants access to images of inactive desktops that may contain private information. Turn the option off to revoke sharing. The remote Mac verifies the viewer, live session and selected display before sharing. This works with the existing TailRemote Server.

Only the open preview grid requests images. Each poll requests one batch, at most once a second. The remote client captures up to four inactive desktops in rotation, reduces them to at most 116 × 72 pixels and sends JPEGs over the approved Tailscale connection. New captures stop after the time budget or in Low Power Mode or serious thermal conditions. A pending batch can finish after the menu closes. The viewer discards the remote images on close. No thumbnail files or additional video streams are created. Hover for **Remote preview**, **Last viewed** or **No preview yet**. Inactive apps can stop drawing, and macOS may omit content. This experimental capture method runs only on macOS 26 and 27, with separate Spaces required on multiple displays. If unavailable, the viewer keeps the default behavior.

Desktop discovery uses a read-only, undocumented macOS interface that can change between versions. The row stays hidden with one desktop, an older companion, missing approval or an unverified list. The four standard controls remain available without the companion.

For independent desktops, enable **Displays have separate Spaces** on the remote Mac and add a second desktop to each display in Mission Control. Check the remote Mac’s Mission Control keyboard shortcuts if an action does nothing. The four standard actions require no additional client or server configuration.

**Settings → Input → Trackpad** lets you keep swipes local or reverse horizontal direction. Release and resume capture after a change. The client uses a temporary session event filter during capture. It recognizes macOS desktop swipe events using undocumented event fields that can change with macOS. It does not change system gesture preferences. macOS must generate the gesture. Swipes reserved by other utilities, disabled in Trackpad settings or handled directly by a mouse driver might stay local. For a programmable mouse, assign Control and the corresponding arrow key to the thumb gesture. Regular two-finger scrolling stays separate.

## Shared code

[TailRoveCore](Packages/TailRoveCore) is the shared Swift package for the Mac and mobile viewers. It contains service discovery checks, host and display models, network validation, signaling, video timing, HEVC parsing and input encoding. The Mac target handles SwiftUI, WebRTC, rendering, credentials, permission checks, the updater and companion services. The package does not bundle the server.

## Build locally

Use a Swift 6 toolchain and current macOS SDK. The app compiles in Swift 6 mode with warnings treated as errors. This build was tested with Swift 6.4 and the Command Line Tools on macOS 27. Quit a previous build before replacing it.

Run `scripts/local-signing.sh --setup` once per Mac. This creates a dedicated self-signed code-signing identity in your login Keychain. The private key is non-exportable after import. Only Apple's codesign tool receives preauthorized key access. Keychain may request confirmation the first time it signs. The setup does not install a trusted root or change system trust settings. Keep the identity in the Keychain. Losing or replacing it requires a fresh approval. For a deliberate identity change, move the previous app aside before building.

Run `scripts/build.sh --test-only` to check the app without signing or installing it. It tests SwiftUI layout, two-peer loopback, hardware pairing and both Swift build configurations. GitHub runs the same command for pull requests and manual workflow runs. Hosted runners without a Secure Enclave skip the hardware pairing check.

To check your own pushes locally, review `scripts/pre-push`. In a trusted clone with the default hooks directory and no existing pre-push hook, install it once with `cp -n scripts/pre-push .git/hooks/pre-push`. If you already use a hook, integrate these checks with it. A new clone needs its own installation. Review any future changes before updating your installed copy.

The hook checks each distinct branch or tag tip in the push from a clean snapshot. It ignores uncommitted edits and deletions of refs. A failed check stops the push. The hook removes temporary sources, WebRTC downloads, build products and module caches after each check. It runs code from the commits you push, so review unfamiliar code first. No GitHub runner needs access to your Mac. GitHub Pages still deploys automatically when the site changes on main.

For every subsequent build, run:

```sh
scripts/build.sh
```

A local development build creates `.build/TailRove Dev.app` and installs a verified copy at `/Applications/TailRove Dev.app`. Search for **TailRove Dev** in Raycast. The development icon uses teal and blue. The public **TailRove** app keeps its orange and coral icon. The installer recognizes older development copies named `TailRove.app` or `TailRemote Client.app` by their local signing identity. It registers the new copy with macOS without launching it. If the viewer is open, quit and reopen it to use the update.

The build verifies the pinned [WebRTC M158 archive](https://github.com/stasel/WebRTC/releases/tag/158.0.0), runs protocol checks and a synthetic two-peer video and input test, generates the icon and signs the app locally. The build removes temporary archives and compiler modules on exit. Supply `WEBRTC_ARCHIVE` with a local archive path to build offline. For an interactive window test, `scripts/build.sh --test-only --check-visibility` opens two temporary viewer windows, tests regular and full-screen layouts, and checks focus, placement and stream continuity. It uses two local displays when available. The optional `scripts/build.sh --check-host` also checks the local TailRemote host's HTTPS status and same-device detection.

The build signs WebRTC and the viewer with the same Keychain identity. Before installing, it checks the bundle identifier, certificate and previous app's designated requirement. A missing or ambiguous signing identity stops the build. This keeps the viewer's macOS privacy identity stable across ordinary rebuilds. The local signature is for this Mac only. Local development builds have no Developer ID signature or notarization.

### Software updates

Development builds accept signed local updates and skip public release checks. The following GitHub update instructions apply to public builds.

**TailRove → Check for Updates…** checks the [latest stable GitHub release](https://github.com/TailRove/TailRove/releases/latest). With automatic checks enabled, the viewer checks after a version change and refreshes offers every hour while running. If GitHub is unreachable, the viewer retries on its next hourly check. Staged updates stay in place until you cancel or quit. Turn off **Settings → General → Check GitHub for updates hourly** to use manual checks only. These requests contact GitHub with a generic app user agent, without credentials, saved computer names, addresses, passcodes or clipboard data. GitHub can see the public IP address of the request. The viewer downloads an image only after you choose an install option.

A new eligible release adds **Update** to the sidebar. The dialog shows both versions, a short summary, a link to GitHub and the download size. Close the dialog during a check or choose **Cancel** to stop a download. Closing the dialog alone leaves the operation running.

- **Install Now** verifies the update, quits the viewer and reopens it. Disconnect active viewer sessions first. Quitting also stops any local window and audio helpers.
- **Install on Restart** verifies the update now and applies it on the next normal quit. Closing a window can leave the app running in the menu bar. Use **Quit TailRove** to finish. Force Quit can discard the staged update.
- **Settings → General → Install Signed Update…** lets you choose a newer app bundle signed with the same identity. The client verifies the app and stages it for the next normal quit.
- **Later** dismisses the offer. After staging, use **Update ready** to cancel the update or quit and reopen immediately.

The updater needs write access to the installed app in `/Applications` or, for public builds, `~/Applications`. It accepts a stable `vMAJOR.MINOR.PATCH` tag with one matching `TailRove-MAJOR.MINOR.PATCH-arm64-notarized.dmg` and a GitHub SHA-256 digest. Stable builds ignore prereleases. A candidate such as `1.0.0-rc.1` checks the 30 most recent GitHub releases for later numbered candidates of the same version and its final `1.0.0` release. No build accepts drafts. The viewer checks the size and digest, authenticates the disk image against the installed signing certificate before mounting it read-only, then checks the app signature, nested code, bundle ID, macOS requirement, release version and build time. The viewer checks again on installation. If you use your own signing identity, continue to build from source. The updater will reject packages from another signer.

#### Preparing signed releases

For releases without new features, increment only the patch number (for example, 1.8.0 → 1.8.1). This includes fixes and performance improvements. Use a minor version for new features and a major version for incompatible changes unless the maintainer specifies a version. Keep changes under **Unreleased** until publication.

**Apple Developer ID for direct Mac downloads**

Use a [Developer ID Application certificate](https://developer.apple.com/help/account/certificates/create-developer-id-certificates/) with its private key in the login Keychain. Keep the team ID and credentials outside the repository. Set `TAILROVE_TEAM_ID` to the ten-character team ID. If several valid Developer ID Application identities match, set `TAILROVE_DEVELOPER_SHA1` to the intended identity fingerprint. A missing or ambiguous identity stops the build. This path never falls back to local signing.

Prepare a [notarytool Keychain profile](https://developer.apple.com/documentation/security/customizing-the-notarization-workflow) once with `xcrun notarytool store-credentials TailRove-Notary`. For Apple ID authentication, leave the API key path empty and enter the Apple ID, team ID and app-specific password at the prompts. To use an existing profile, set `TAILROVE_NOTARY_PROFILE` to its name.

Set `VERSION` to the intended candidate or release version. Run from the repository root on Apple silicon.

The installer uses the AI-generated Midnight Ribbon artwork in `Brand/MidnightRibbon.png` and a native Applications link. The packaging step downloads two hash-pinned Python wheels for Finder metadata into a temporary directory. It needs Python 3 with pip and does not install packages globally or ship them with the viewer. The disk image keeps the license, third-party notices and source link in `.background`. Use Finder’s Go to Folder command to open `/Volumes/TailRove/.background` while the image is mounted.

```sh
scripts/build.sh --developer-id "$VERSION"
scripts/release-image.sh --developer-id "$VERSION"
scripts/notarize.sh "$VERSION"
```

The build signs WebRTC and the public app with hardened runtime and secure timestamps. The base build contains no CloudKit provisioning profile or entitlements. Enabling iCloud in a future distribution build requires separate provisioning and validation.

The second command submits the signed app to Apple in a temporary ZIP, staples the ticket to the app and verifies the staged copy before signing the Midnight Ribbon DMG. An app that already has a valid ticket skips submission. The third command checks the app inside the image, submits the signed DMG separately, staples the image and verifies both tickets. These steps require Gatekeeper acceptance and the app distribution check. They test the updater on disposable copies before and after DMG stapling. They leave installed viewers alone.

Private receipts live in `.build/developer-id/<version>/app-notary/` for the app and its parent directory for the DMG. After a timeout, repeat the interrupted command with the same files. Keep the ZIP and DMG unchanged while pending. The script removes the ZIP after app verification. If submission stops before recording an ID, check Apple’s submission history before retrying. Only use the final DMG and its post-stapling SHA-256 file in `verified/`. None of these commands publishes a release.

**Permanent migration release**

Keep [1.10.3 on the original feed](https://github.com/mriverodorta/TailRove/releases/tag/v1.10.3) as its last stable release. The 1.8.0–1.10.2 viewers reject redirects and check the original owner and asset names. Keep both signed installers and their checksums there. Never rename or delete that repository. For this version only, draft the same tested tag and files there with `TAILROVE_MIGRATION_FEED=1 scripts/draft-mac-release.sh "$VERSION" "$NOTES"`. Publish the organization release first. The installed 1.10.3 viewer uses only the organization feed and checks immediately after a version change. Later releases belong only in TailRove/TailRove.

**Stable release packaging**

Keep the original **TailRemote Client Release Signing** identity and its encrypted backup. Never commit credentials or export files. The 1.10.3 migration needs both DMGs and their checksums. The release tooling continues to verify both packages, but older updaters only use the permanent migration release. Keep the GitHub filenames unchanged. Labels are independent of the URLs. Versions 1.9.2 through 1.10.1 require the exact `-arm64-notarized.dmg` filename. Starting with 1.10.2 the updater also accepts an exact `TailRove-<version>.dmg` GitHub asset if the standard one is absent.

1. Run `scripts/signing-transition.sh "$VERSION"` after notarization. The original signer seals a one-shot app around the exact stapled DMG. Signed metadata pins the SHA-256 digest, identifier, Developer ID chain, team, leaf, build and version. Only the transition executable can authorize this change. The final viewer uses the old signer solely to recognize its backup during cleanup.
2. Run `scripts/prepare-transition-test.sh "$VERSION" "$KIT"` with a fresh absolute destination. Then run `bash "$KIT/test.sh"` on each test Mac. The kit compiles the updater from each original Git tag and uses the released disk images. It simulates the GitHub metadata and checks the real signatures, installation, rollback, launch and cleanup. Keep the kit private and remove it after verification.
3. Tag the tested commit. Use `scripts/draft-mac-release.sh "$VERSION" "$NOTES"` with the matching release notes. This checks both signatures, both notarization tickets, checksums and embedded bytes. Compare all four draft asset digests before making the release latest. Link manual downloads only to the notarized DMG.
4. After publication, verify the live transition with `scripts/test-hosted-upgrade.sh 1.9.1 "$VERSION"`. For two Developer ID builds use `scripts/test-hosted-upgrade.sh --developer-id OLD_VERSION NEW_VERSION`. The exact certificate remains pinned. Future certificate rotations require their own reviewed migration.
5. After publishing the website installer, update the version and SHA-256 in the [Homebrew cask](https://github.com/TailRove/homebrew-tap/blob/main/Casks/tailrove.rb). Verify the website DMG against the signed release before updating the tap. Run `brew style Casks/tailrove.rb` in the tap, then check the published cask with `brew audit --strict --cask tailrove/tap/tailrove` and `brew livecheck --cask tailrove/tap/tailrove`. Test installation and removal in an isolated Homebrew prefix.

#### Private development updates

Run `scripts/package.sh` after a successful build. It creates `.build/TailRove.zip` and a SHA-256 checksum. The script verifies the unpacked bundle and checks that the verifier rejects an altered copy. Keep these locally signed builds private.

Transfer the archive over a trusted channel. Compare its SHA-256 digest with the original, then unpack it. On a Mac running a previous build with the same signing identity, open **Settings → General → Install Signed Update…** and select the unpacked app. The viewer checks its own signing requirement, nested code, bundle identity and build time before staging a private copy. Public releases also require a newer release version. Choose **Quit and Reopen** or close the panel to install on your next normal quit. An independently generated identity with the same name does not match. Build from source on that Mac instead. This manual option works without a public release.

Settings → General shows the running build number. The current installer starts a short, non-interactive check of the signed replacement and its WebRTC dependency. If this check fails, it swaps the previous installation back. For a subsequent GUI launch failure, the previous signed copy remains in a hidden .TailRove-Recovery-<build> folder inside Applications until the new build finishes launching. Use Finder’s Go to Folder to locate it. Earlier installers do not provide this protection. Pass an older signed app path to scripts/package.sh to test rollback on a disposable copy. Pass two older paths in descending build order to test consecutive installs. The next confirmed launch removes only signed predecessors in the recovery chain.

## Scope and verification

The client supports physical and virtual displays, optional window management, keyboard and pointer control, and receive-only audio. Clipboard sharing supports text and links by default. [File and image transfers](#files-and-images) require opt-in and confirmation.

Live Mac-to-Mac tests over LAN and Tailscale covered 3456 × 2234 video, display switching, resolution restoration, session takeover and hidden viewers. Both connections accepted 30, 60, 90 and 120 FPS targets. Neither sustained 120 FPS in these tests. The tests do not cover every keyboard layout or network condition.

The viewer uses advertised capabilities and explicit replies instead of relying on a version number. See the TailRemote 2.5.0 [stream controls](https://github.com/LewisOrton/tailremote/blob/v2.5.0/macos/Sources/TailRemote/HostControllerRoutes.swift), [display color handling](https://github.com/LewisOrton/tailremote/blob/v2.5.0/macos/Sources/TailRemote/Media/MediaColor.swift) and [audio and video identifiers](https://github.com/LewisOrton/tailremote/blob/v2.5.0/tailrtc/src/sdp_answer.c).

Protocol references for TailRemote 2.4.0 include the [session exchange](https://github.com/LewisOrton/tailremote/blob/v2.4.0/web/session.js), [input messages](https://github.com/LewisOrton/tailremote/blob/v2.4.0/web/input-sender.js) and [native receiver tests](https://github.com/LewisOrton/tailremote/tree/v2.4.0/macos/Tests/MediaTransportTests). The client depends on these version-specific interfaces. Host upgrades can change them.

## License and acknowledgments

Copyright © 2026 mriverodorta. TailRove is available under the [GNU Affero General Public License, version 3 only](LICENSE), without warranty. This independent viewer uses the public protocol of [TailRemote](https://github.com/LewisOrton/tailremote), also licensed under AGPLv3. The viewer does not bundle the TailRemote host. The embedded [WebRTC framework](https://github.com/stasel/WebRTC/tree/158.0.0) retains its [own notices](https://github.com/stasel/WebRTC/blob/158.0.0/LICENSE.md). The release disk image and app include the [complete third-party notices](Licensing/Third%20Party%20Notices.txt). The disk image also links to the matching source and build scripts.
