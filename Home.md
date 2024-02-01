# Port of the original Tsukihime story to React
The latest release can be played on https://tsukiweb.holofield.fr.

We are testing on https://tsukidev.holofield.fr the latest changes.  
Don't play seriously with it, as it will be unstable.

## 0.2.0 roadmap
- [x] Catch any breaking crash to display a proper error message
- [x] Add Eclipse
- [ ] Title menu BGM
- [ ] Add rel='noreferrer' to TsukiRe url

Need check, may have been fixed already:
- [ ] (27/01/2024) At "6 / Bow in the Sky 1", the game locks and doesn't advance the story
- [ ] (21/01/2024) Day 7 of Ciel route is missing some scenes
- [ ] (16/01/2024) Can't access Ciel sensei lesson 29
- [ ] (15/10/2023) Ciel-sensei's lesson after Arcueid's True End is only accessible if you skip, but not if you read normally.
- [ ] (16/01/2024) Missing gallery CGs
- [ ] (14/01/2024) Broken scene transition on day 5/6 of Ciel route
- [ ] (08/01/2024) Heartbeat sound in the Chaos fight on Day 4 doesn't stop
- [ ] (21/10/2023) Stuck on the line "waa, u, uwaaa" and cannot skip, fast foward or move on with the story

Could not reproduce:
- (08/11/2023) In Japanese there are part where you can't progress to the next line of text or to the next page.  
  May have been fixed by [Set html lang attr from translation locale.](https://github.com/requinDr/tsukiweb-public/commit/45b049ff96dd3d65d4392c82b704f06432404ec9)

## future versions
- [ ] Keyboard navigation
- [ ] Gamepad navigation
- [ ] Play a scene the player has already unlocked in the Scenes menu
- [ ] A long press on mobile should engage fast forward after a few seconds and disable it as soon as the finger leaves the screen
- [ ] Go to next scene button
- [ ] Mark text as read and prevent skipping unread text. An option should be added to allow the fast forward of unread text
- [ ] PWA prompt to load the `.thweb` or `.thfull` selected by the user outside of the PWA

Accessibility related features:
- [ ] Font choice
- [ ] Display music name

Might do:
- [ ] Savedata transfer via QR code or syncing with user files
- [ ] Compress save files
- [ ] CDN

# For archive purpose
## 0.1.3 roadmap
- [x] Game freezes on Hisui's route on the scene after the second "Thump".
- [x] after the line "....... It's really heavy. A terrible feeling as if my body is tied down to this chair." the screen goes black and doesn't advance.
- [x] Fix BGM issues on iPhone with `original` and `tsukibako`  
  Current status: turns out most iPhones don't support `.ogg`, we replaced them with `.mp3`
- [x] Fix navigation shortcuts not working as intended: scroll up on dialogs not showing history, swipe left not showing menu.  
  Current status: scroll up fixed, swipe left issue could not be replicated
- [x] Fix in-game config to the right swipe closing config
- [x] Remove down swipe action to open History


## 0.1.2 roadmap
Released on a different repo
- [x] Fix Endings page responsiveness on phones.
- [x] Fix freezing after Awooo Awooo on day one (scene 46, only with text speed set to instant).
- [x] Fix choice `2. Then, let's hear the details about Arcueid's "enemy".` displayed as `.`
- [x] fix credits not starting.  
  Current status : Source code fixed, waiting for test on dev build.


## 0.1.1 roadmap
Released on a different repo
- [x] Fix Safari crashes on most devices
- [x] Fix audio not playing for some users (recent widespread issue was due to a server configuration, the problem might persist on certain configuration, but we are looking into that)
- [x] Fix audio still playing when going back to the title menu and duplicating [#2](https://github.com/requinDr/tsukihime-port/issues/2#issue-1914641090)
- [x] Have the website mute itself when leaving the browser (experimental)
- [x] Fix endings not unlocking