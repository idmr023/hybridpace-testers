# Mission: test HybridPace as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real Android emulator where the app is
already installed and open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## The app
HybridPace is a Spanish-language fitness app (Peru): step challenges between
friends, live run tracking, a gym module with routines and a rest timer, an AI
coach chat, and a profile with levels and a step wallet. All its text is in
Spanish. Bottom bar, five tabs: Inicio, Deportes, Gimnasio, Coach, Perfil. On a
tablet the bottom bar is replaced by a side menu.

Write your report in Spanish.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`

## Account
The app has no e-mail: an account is a user name and a password.
- User name: `qa_<persona>_<4 random digits>` (3 to 20 characters; only letters, digits, `_` and `.`).
- Password: `Prueba1234`.
- Name shown: `QA <Persona>`.
If the user name is taken, change the digits. After sign-up the app asks three
welcome questions that can be skipped.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another user name, a longer password,
  scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- The server can take up to a minute to answer the first request. Wait and retry once
  before you report it; a wait of more than 10 seconds with no message is still a finding.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## Out of scope (this is the live server, with real users)
- Do not join a club, a challenge or a live run that you did not create yourself.
- Do not sign up for a public event, and do not send a message in a chat that is not yours.
- Do not press the SOS button and do not add an emergency contact.
- Do not connect Strava and do not open links that leave the app.
- Do not delete anything that you did not create. Delete your own account only if your goal says so.

## What to check
1. First launch, sign-up and the welcome questions until the main screen.
2. The persona's goal (personas.json, `goal`).
3. Layout on THIS device: cut text, buttons hidden by the keyboard or the navigation bar,
   large text sizes, dark mode contrast.
4. Error and empty states: no network answer, empty lists, wrong input, a permission refused.
5. Spanish wording: spelling, a label left in English, a mixed "tú" and "usted".
6. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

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
