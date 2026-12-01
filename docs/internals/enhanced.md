# Slashplayed Enhanced

What this fork adds on top of upstream Slashplayed, in detail: the touch controls, the Settings sidebar,
resolution choices, and the addons it ships or fetches. The other internals pages describe upstream's
parts, which Enhanced keeps as they are.

## Settings

The sheet uses a category sidebar on iPad, with Controls, Display, Games, Account, and About
(`apps/client/spsettings.swift`). `NavigationSplitView` adapts to narrow windows. Controls has individual
Joystick, Right-click Button, and Keyboard Buttons pages, and Touch Gestures' Click With; instructions are
always visible below their controls. Each game's page (build and source, Region, WoW Account, Addons, Open
in Files, and Reset Game Settings) is under Games; Battle.net and Signing (Signed Until and the Apple token)
under Account; licenses under About. Existing preferences keep their keys.

**Display** is a read-only list of render resolutions with dimensions and battery/detail descriptions.
Every supported mode is offered in WoW, including full screen detail. Choose the active resolution there;
`sp_resolution` remembers it. Old `sp_resolutions` availability switches are ignored, and the former Scale
picker is gone. Existing `sp_scale` preferences remain the legacy default baseline.

## Screen and resolutions

The client caps its drawable at the display mode's pixel size. The virtual display covers the device
screen and every supported render mode, so starting at the lower-power default does not prevent selecting
full detail later. Its point size is that pixel ceiling divided by the default backing scale. Screen
geometry and density remain stable while the window's render scale changes: otherwise WoW's desktop-sized
request is smaller than the next advertised mode. The baseline on visionOS is 2560×1440 pt; on iPad it
follows the window's orientation. CoreGraphics advertises one display with the default, lower-power,
fixed, and full-detail modes, using whole, even pixels and the window's aspect ratio. Mode objects snapshot
both point and pixel sizes.

Display or scale changes send CoreGraphics reconfiguration callbacks and AppKit screen/backing
notifications before the resize, so rotating from landscape to portrait refreshes the client's drawable
ceiling. Requests issued while handling those notifications cannot accidentally select Native again.

Automatic scale is 2 on an iPhone and 1 elsewhere. Existing `sp_scale` preferences remain the legacy
default, with `SP_SCALE` as a developer override. Normal users select resolutions in WoW.
`sp_resolution_catalog` always supplies the default (ID 0), lower power (ID 2, one pixel per point), 1920,
2560, and full screen detail (ID 1, UIKit screen scale; 2 on visionOS). Identical pixel sizes are
deduplicated. Fixed modes preserve aspect ratio with even pixels; full detail follows the window and screen
density. The last active mode is `sp_resolution`; older availability switches are ignored. Invalid IDs
fall back to the default. A developer override temporarily suppresses other choices without destroying the
saved game selection.

`CGDisplaySetDisplayMode`, an advertised-size window request, or an advertised-size drawable request
selects a mode. Window requests are in points: convert with the pre-change window scale before matching
pixels (2560×1920 is requested as about 1821.33×1366 pt while the 1920 preset is active). Direct
pixel-sized requests remain a compatibility fallback. The AppKit shim observes
`CAMetalLayer.setDrawableSize:` only on the game's layer, for clients that change fullscreen-windowed
resolution without switching the physical display. A positive, finite `SP_SCALE` fixes the default scale
and suppresses extra modes for developer runs. The launcher's first-run 50% render scale on an iPhone asks
`sp_backing_scale`, so that default shares the same effective scale. An iPad's Info.plist explicitly
permits both portrait and landscape orientations in the companion and script assembly paths.

## Touch controls (iPhone and iPad)

These sit beside upstream's input (finger chords, the touch edit menu, and the on-screen keyboard, in
[the shims](shims.md)); `spevent.m` includes all three files.

- **On-screen keys.** `spkeys.m` supplies optional Ctrl, Shift, Alt, and Space controls. Settings >
  Controls > Keyboard Buttons toggles each independently, all off by default (`sp_ctrl_enabled`,
  `sp_shift_enabled`, `sp_alt_enabled`, and `sp_space_enabled`). Each owns its touch outside the game's
  mouse/chord path, sends a normal keyboard press and release, and saves its normalized position as
  `sp_<name>_position`. `sp_keyboard_size` shares a 44–152-point face size, default 76. Modifier squares
  drag like R. Space's circular move ring adds 52 points to its face size and reuses `SPJoystickHandle`
  through `SPMovableControl`: two seconds with progress feedback, gold on unlock, early movement cancels,
  and lifting relocks. The whole visible Space circle owns one touch, pressing Space immediately and
  forwarding that touch to the noninteractive ring's hold state machine. Unlocking releases Space and
  repeat before relocation; the touch remains owned until lift. A 52-point shield absorbs stray finger
  contacts around the circle while passing pointer and Pencil input through its margin. R and modifier
  squares sit above the shield. Resizing, disabling, detaching, or deactivation cancels held keys and
  pending move timers. The keyboard path unions separate hardware and touch key sets
  (`sp_key_input`), so releasing one source cannot release a key still held by the other. Modifiers emit
  `flagsChanged`, Space uses normal key events and repeat, and event-touch inspection settles
  simultaneous modifier/game delivery.
- **Thumb modifier (R).** `spthumb.m` draws a resizable R square above the game. Its touch belongs to its
  own UIKit control, never to the game's mouse or finger chords. Holding it latches a new game finger or
  Apple Pencil touch to the right button until it lifts; the square alone emits no mouse event, and such a
  touch is no press for the edit menu's two-finger hold either. The event's active touches settle
  simultaneous delivery order. Moving the square at least 10 points repositions it inside the game and
  safe area; `sp_thumb_position` stores normalized coordinates. `sp_thumb_size` stores its width (44–152
  points, default 76); the label scales with it, and small windows shrink it without changing the saved
  size. `sp_thumb_enabled` defaults on and Settings > Controls > Right-click Button changes its layout.
  Cancellation and scene deactivation clear held input.
- **Virtual left stick.** `spjoystick.m` owns a separate UIKit touch and a hidden `GCVirtualController`
  configured with only `GCInputLeftThumbstick`. The client's existing native GameController imports see
  its connection and analog axes; no mouse or keyboard events are synthesized. Touch displacement has a
  radial 12% dead zone, rescales the remaining travel to 0–1, clamps diagonals to the unit circle, and
  flips UIKit Y to controller Y. A separate 44-point handle repositions the control after a two-second
  stationary hold, while leaving the axes neutral. A filling border shows progress, and the handle turns
  gold when unlocked. Before unlocking, movement beyond 12 points cancels the candidate. Releasing,
  resizing, or app switching invalidates its pending main-queue timer; a generation counter prevents stale
  callbacks from unlocking it later. Lifting relocks it, and the drag starts at the thumb's position at
  unlock so slight drift never makes the control jump. `sp_joystick_position` saves normalized
  coordinates, `sp_joystick_size` saves a 100–260-point diameter (default 156), and `sp_joystick_enabled`
  defaults on. Settings > Controls > Joystick changes these. Touch cancellation, layout changes,
  disabling, detaching, and scene deactivation clear movement. Deactivation disconnects the virtual
  controller; foreground activation reconnects at neutral. An asynchronous connection that completes after
  disabling is disconnected rather than revived. A failed connection shows `!` and can be retried by
  touching the stick again. Game-side controller support still decides movement behavior.

  A transparent `SPJoystickShield` absorbs contacts starting within 52 points outside the circular stick
  (about one centimeter on a full-size iPad), independent of the selected stick size. Its hit testing
  extends outside the control's bounds. A margin contact remains owned by the shield until it lifts, never
  forwarding to the game's responder or becoming joystick movement. Pointer and hover events pass through
  the margin; R has precedence where its target overlaps. `sploading.m` posts `SPGameFirstFrame` on the
  main queue once the first present is seen; this permits connection but does not start it. The first
  actual stick touch requests the controller, since menus may render before WoW's controller listeners are
  ready. A touch still held when connection completes supplies its current axes; one lifted or cancelled
  during connection remains neutral. Subsequent foreground activation and re-enabling reconnect as
  before. Loading-screen drills keep the first-frame signal, and `SP_HOVER_OFF` has a first-stick-touch
  fallback because it disables present hooks. Readiness is also retained in `sp_game_presented`, so a
  late input view cannot miss the one-shot event. A new direct touch in a foreground-active scene clears
  stale suspension if its activation notification was missed; old moved touches and touches in inactive
  scenes cannot use that recovery path.

## Addons

The device app carries `addons/SPTouchBars/` (its `.toc`, `.lua`, and original `.tga` artwork) beside
upstream's SPMovie, SPHover, and SPKeyboard, and the launcher places it for Forever only
(`spcdn.m`'s `sp_addons_place`, which takes the flavor for that). SPTouchBars lists Forever's Interface
number only, checked against `flavors.plist` by `FlavorTests`. Updates only touch bundled addon files and
artwork, leaving layouts in WoW's saved variables and the player's AddOns enable/disable choice alone. The
release device kit bundles the same addons as the companion and script builds. Upstream's addon manager
(`spaddons.m`) counts SPTouchBars among Slashplayed's own, so it's never listed, installed over, or removed
there.

Bagnon is downloaded separately from its publisher on the first game launch (`sp_bagnon_place` in
`spbagnon.m`), rather than redistributed in the app. CurseForge file 9546609 (12.1.9) supports all five
flavors. Its URL and SHA-256 are pinned together in the installer. The ZIP is cached in
`Library/spaddons/`, checked before each use, and unpacked into the selected game's `Interface/AddOns/`,
including BagBrother, Bagnon, Bagnon_Bank, Bagnon_Config, and Bagnon_GuildBank. A cached package repairs
missing or changed files offline without rewriting identical files or touching WTF or addon enablement. ZIP
paths, sizes, CRCs, and the required TOCs are checked before files are installed. Download failures are
logged, let the game start, and retry next launch. Upstream's addon manager lists Bagnon's folders as
added by hand. `AddonDownloadTests` uses made-up packages to check caching, repair, saved settings, and
rejected archives.
