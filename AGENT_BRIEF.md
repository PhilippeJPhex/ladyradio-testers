# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## The app: Lady Radio (Florence radio station, Italian only)
The app streams the live radio, offers on-demand episodes (podcasts from RSS
feeds) of every show, the programme schedule, a Fantacalcio (fantasy football)
section and push notifications. There are no accounts and no sign-up.
Main tabs at the bottom: Home, Diretta (live), Frequenze, Contatti.

On first launch a tour opens ("Benvenuto nella nuova app Lady Radio"): Iniziamo /
Salta, then "Segui le tue trasmissioni" (tick shows), "Quali notifiche vuoi?"
(Radiocronache delle partite, Fantacalcio, Avvisi Lady Radio), then a last screen
that shows where to manage everything later.

Phones in the cloud usually play no sound: judge playback from the screen
(Play/Pause button, progress bar moving, mini player at the top). Do not report
"no audio" by itself.

## What to check
1. The first-launch tour: every button visible and reachable (never hidden by the
   home bar or Android's navigation buttons), texts not cut, choices saved.
2. Your persona's goal (personas.json, `goal`).
3. Following a show: the "Segui" / "Segui già" button on a show's page, the bell
   in the schedule and podcast lists, the "Segui" button inside an episode player.
   After following, a "PER TE" section should appear on Home with its episodes.
4. Notifications page: the bell at the top right of Home (next to the profile
   icon) and "Gestisci notifiche" at the bottom of Contatti. Switch categories
   on and off, leave, come back: the choice must be kept.
5. Live tab ("Diretta"): logo, TV/WhatsApp/share buttons, title and Play must fit
   on one screen without scrolling. Start and stop playback.
6. Episode player: open an episode, play it, switch tab, come back to the player:
   the cover must stay large and the mini player must disappear on the player
   itself. Every control must fit on one screen.
7. Layout on THIS device: cut text, overlapping elements, buttons under the
   notch, home bar or navigation buttons, large text sizes, dark mode contrast.
8. Error and empty states: slow or missing network (lists that never load,
   spinners that never stop).
9. Accessibility: when `screen.py` ends with an `accessibility check` line
   (controls with no name, touch targets under 48 dp / 44 pt), look at those
   controls on the screenshot. Report each kind once, minor unless it stops a task.

## Out of scope (do not do)
- Do not send WhatsApp messages, e-mails or calls, do not share to other apps,
  do not open the store pages. Opening the WhatsApp button once to see that it
  reacts is enough: then come back.
- Do not tap sponsor banners or ads.
- If the system asks for notification permission, follow your persona
  (allow, unless your profile says you refuse permissions).

## Language of the report
Write report.md in Italian (titles of the issues too). Keep the file names and the
JSON keys of findings.json as specified below.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
