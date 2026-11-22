# Prompt Log

Prompts and Codex replies for Phane, a flashcard study app built with React Native and Expo. The entries cover project setup, the [specification](SPEC.md), implementation, testing, the [code review](REVIEW.md), and the “Explain React Native” chat.

Text prompts and final replies are transcribed from the completed chats. Trailing whitespace was normalized, and local file paths and network details were adapted for GitHub. Delegated task summaries are labeled where the exact prompt wording was unavailable. Review replies describe the project as it stood at the time.

## Explain React Native

### React Native basics

**User prompt**

```text
Explain react native to me
```

**Codex reply**

**React Native lets you build iPhone and Android apps from a shared JavaScript or TypeScript codebase.** You use React to describe what should appear on the screen, and React Native turns that description into interface elements on each phone. [React Native core components](https://reactnative.dev/docs/intro-react-native-components)

The easiest way to understand it is through a tap counter:

```jsx
import { useState } from 'react';
import { View, Text, Button } from 'react-native';

export default function App() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Tap count: {count}</Text>
      <Button title="Tap me" onPress={() => setCount(count + 1)} />
    </View>
  );
}
```

- **React handles the behavior.** `useState` remembers the count. When you tap the button, `setCount` changes it, and React updates the displayed number.
- **React Native provides the mobile building blocks.** `View` groups elements, `Text` displays words and numbers, and `Button` receives taps. The tags are written in JSX, a syntax for describing the interface inside JavaScript. [React fundamentals](https://reactnative.dev/docs/intro-react)

The practical benefit is that you can share screens and app logic between iOS and Android. You can still customize parts for each platform. For example, a shopping app can share its product list and cart logic while using a different checkout control on each phone. [Platform-specific code](https://reactnative.dev/docs/platform-specific-code)

**Where Expo fits in:** Expo gives you tools for creating, previewing, and building React Native apps. You can paste the counter into Expo Snack and try it from your browser. [Expo Snack](https://snack.expo.dev/)

### How `useState` works

**User prompt**

```text
explain usestate
```

**Codex reply**

`useState` lets a React component **remember a value between renders** and update the screen when that value changes.

In the tap counter from before:

```jsx
const [count, setCount] = useState(0)
```

- `0` is the starting value.
- `count` is the value for the current render.
- `setCount` is the function you call to update it.

When you tap this button, React takes the previous count, adds `1`, and renders the component again with the new number.

```jsx
<Text>Tap count: {count}</Text>
<Button title="Tap me" onPress={() => setCount(previous => previous + 1)} />
```

So the screen shows `0` at first, then `1` after one tap, then `2` after the next. You can use the same pattern to remember what someone typed into a search box or whether a menu is open.

## Project setup

### Install the Expo plugin

**User prompt**

```text
codex plugin add expo@openai-curated
```

**Codex reply**

Installed `expo@openai-curated` and verified it’s enabled.

### Create the Expo app and GitHub repository

**User prompt**

```text
run npx create-expo-app@latest
dont add a template flag
it will print the template it used, naming the SDK, like `default@sdk-58` which you should save in the readme of a github repo you need to create.
```

**Codex reply**

Ran `npx create-expo-app@latest` without a template flag. Expo selected **`default@sdk-58`**.

I created the private `ryanwon3/phaneapp` repo, pushed the generated app, and verified the template entry in the [GitHub README](https://github.com/ryanwon3/phaneapp/blob/master/README.md#L5).

Lint and type checking both reported errors in the generated web code.

### Update Node.js

**User prompt**

```text
update to the newest node.js version
```

**Codex reply**

Updated your default Node.js from `v20.17.0` to **`v26.13.1`**, the latest stable release, using Homebrew. [Node.js release notes](https://nodejs.org/en/blog/release/v26.13.1)

Verified in a fresh shell that `npm` and `npx` both report `11.20.0` and the Expo CLI starts.

### Start the Expo development server

**User prompt**

```text
run npx expo start
```

**Codex reply**

Expo is running in `phaneapp`. Metro is ready, and the web endpoint returned HTTP 200.

- Web — [localhost:8081](http://localhost:8081)
- Expo Go — `exp://<local-address>:8081`

## Specification

### Draft the product specification

**User prompt**

```text
Create a SPEC.md in the github repo with the following information:
This is an app that allows users to study and review concepts through creating and using flashcards. The user should be able to save different flashcard sets for different classes and track mastery over each class.
Here is a color palette to use, focusing with white as the main color and the others as highlights: [https://coolors.co/22577a-38a3a5-57cc99-80ed99-c7f9cc](https://coolors.co/22577a-38a3a5-57cc99-80ed99-c7f9cc)

Create 10 numbered acceptance criteria for this type of app.
```

**Codex reply**

Codex proposed the specification and publication plan reproduced in full in the next prompt.

### Approve and publish the specification

**User prompt**

```text
PLEASE IMPLEMENT THIS PLAN:
# Add the flashcard app spec to GitHub

Create a root-level `SPEC.md` in `ryanwon3/phaneapp` with the product overview, visual direction, and 10 acceptance criteria below. The deliverable is a documentation commit.

## Product overview

The app helps students study and review concepts with flashcards they create. Students can save multiple flashcard decks under each class and track how much of the class material they’ve mastered.

## Visual direction

Use white (`#FFFFFF`) as the primary background for screens and cards. Use deep blue (`#22577A`) for headings and primary controls, teal (`#38A3A5`) for selection and progress, and the three greens (`#57CC99`, `#80ED99`, `#C7F9CC`) for success indicators and light highlights. [Coolors palette](https://coolors.co/22577a-38a3a5-57cc99-80ed99-c7f9cc)

## Acceptance criteria

1. **Create classes.** A student can create and open multiple named classes from the class list.
2. **Organize decks by class.** A student can save multiple named decks in each class. Opening a class shows the decks assigned to it.
3. **Create flashcards.** A student can save a card with a text prompt and answer. A blank prompt or answer prevents saving and shows which field needs attention.
4. **Manage study material.** A student can rename classes and decks, edit card text, and delete a card after confirming. Updated content appears in subsequent reviews.
5. **Review a deck.** A review shows one card at a time from the selected deck. The prompt appears first, and the answer appears when the student chooses to reveal it. An empty deck offers a way to add a card.
6. **Rate recall.** After revealing an answer, the student can select **Got it** or **Still learning**. The rating is saved immediately and replaces the card’s previous rating.
7. **See session progress.** During review, the student can see the current card number and total cards. A completed session shows how many cards received each rating.
8. **Track class mastery.** Each class shows the number and percentage of its saved cards whose latest rating is **Got it**, across all decks. Unreviewed cards count toward the total. Three mastered cards out of five display as **3 of 5 mastered (60%)**. A class with zero cards displays **No cards yet**.
9. **Keep saved work.** After closing and reopening the app, the student can find their classes, decks, cards, and latest ratings, with mastery reflecting those saved ratings.
10. **Apply the palette.** Class, deck, and review screens use white as the primary surface and the supplied colors as highlights. Progress and mastery states include text labels so they can be understood without relying on color.

## Publication and verification

Commit `SPEC.md` to the existing `master` branch and push it to `origin`. Verify that GitHub renders the file at the repository root with the palette link, all five accent colors, and exactly 10 numbered acceptance criteria. Confirm that the commit contains only `SPEC.md`.
```

**Codex reply**

Published [SPEC.md on GitHub](https://github.com/ryanwon3/phaneapp/blob/master/SPEC.md) in commit `11657d1` on `master`. I verified that the commit adds only `SPEC.md` and that GitHub renders the palette and all 10 numbered acceptance criteria.

Lint and type checking reported pre-existing errors in the Expo starter’s web code.

### Delegated review of `SPEC.md`

**Task summary**

Review the documentation commit against the approved plan. Check the product overview, palette and source link, the ten numbered acceptance criteria, and whether the commit adds only `SPEC.md`.

**Codex subagent reply**

Approved. The reviewed range adds only the root [SPEC.md](SPEC.md). The product overview, palette values, original Coolors link, and all ten sequential acceptance criteria match the approved plan.

## Implementation and testing

### Build the flashcard app from the spec

**User prompt**

```text
Read SPEC.md in this project. Implement the full mobile app exactly as specified.
This is an Expo project using Expo Router, so screens belong in src/app/.
Check package.json for the exact Expo SDK version and write code for that version.
Create all necessary files, components, and navigation. Make sure that appropriate data is persistent.
Avoid security risks for sensitive data.  Include proper error handling.
Make sure the app starts without errors and displays the home screen correctly.
```

**Codex reply**

Implemented Phane on Expo SDK 58 (`expo@58.0.26`) using Expo Router. It covers all 10 criteria in `SPEC.md`, including class and deck management, flashcard editing, guided review, and mastery based on each card’s latest rating.

I verified the home screen and study flow in Chrome and on Android, including restoration after restart. Native study data is encrypted on-device. The web preview uses unencrypted browser-local storage.

Lint, TypeScript, all six tests, and the iOS bundle export passed. Metro is running. [Open Phane](http://localhost:8081/)

### Delegated review of the app implementation

**Task summary**

Review the flashcard implementation against `SPEC.md`. Check storage and review navigation, test coverage, and compatibility with the installed Expo SDK.

**Codex subagent reply**

Two findings warrant fixes before signoff.

- **P1 · Android can save a library it cannot reopen.** The entire library is written to one AsyncStorage row. URI encoding and base64 add enough overhead for a 532 KB Unicode library to exceed Android’s roughly 2 MiB row read limit. The write can succeed and leave every subsequent read blocked. Store the encrypted payload in bounded chunks or a file. A pre-write size check can at least preserve earlier saves. Native storage (`src/study/storage.native.ts:29`)
- **P2 · Back controls leave abandoned review sessions in history.** I reproduced this with the installed Expo Router reducer. Tapping **Back to deck** adds another deck entry, and system Back reopens the old review. The other ancestor controls use the same navigation pattern. Use `router.dismissTo` for these controls. Review navigation (`src/app/classes/[classId]/decks/[deckId]/review.tsx:34`) · Shared home navigation (`src/components/study-ui.tsx:50`)

The web adapter stores study content as plaintext in `localStorage`. I also reproduced two repository instances reporting success for concurrent creations while retaining only the second class. These affect the browser if it falls within the secure-storage and concurrent-write requirements. Web storage (`src/study/storage.ts:5`) · Repository (`src/study/library.ts:154`)

All five Node tests passed. Expo remains at 58.0.26, and the lockfile retains every preexisting package version. The ten acceptance criteria have corresponding implementation paths.

### Investigate the Expo browser error

**User prompt**

The user attached a screenshot of the Expo browser error.

**Codex reply**

The open tab was still running an old Expo bundle. I reloaded it and verified that Phane’s home screen now opens without the error.

### Test the app on a phone

**User prompt**

```text
how do i test it on my phone
```

**Codex reply**

Metro is already running. Connect your phone to the **same Wi‑Fi as your Mac** and install Expo Go for SDK 58. [iPhone](https://apps.apple.com/us/app/expo-go/id982107779) · [Android](https://expo.dev/go?device=true&platform=android&sdkVersion=58)

- **iPhone** — Sign in to Expo Go with the same Expo account as your Mac, then scan the Expo Go QR code with your Camera app. [Expo sign-in guide](https://docs.expo.dev/troubleshooting/expo-go-sign-in-required/)
- **Android** — Open Expo Go, tap **Scan QR code**, and scan the Expo Go QR code.

[Local Expo Go QR code omitted.]

**Quick test:** Create a class, a deck, and one card. Review it, tap **Got it**, then close and reopen the app. The class should show **1 of 1 mastered (100%)**.

If your phone can’t reach the Mac on Wi‑Fi, restart Metro with `npx expo start --tunnel` and scan the new code. [Expo connection help](https://docs.expo.dev/get-started/start-developing/#having-problems)

### Document the app and its test environment

**User prompt**

```text
in the readme, add:

- What the app does. Also, include: "I chose this because I used to use quizlet to help me prepare for memorization heavy subjects, but I dont want to pay for premium and creating my own app allows me more freedom.
- A description of each screen and what the user can do on it.
- How to set up and run the app, **including which Expo SDK version and which device or simulator you used.**
- "Mobile development is both harder than easier than I expected. I think there are a lot more tools now than when I first tried around 5 years ago, and AI also helps a lot."
```

**Codex reply**

Updated the [README](README.md) with Phane’s purpose, what users can do on each screen, and how to set up and run the app. It records Expo SDK 58 (`expo@58.0.26`) and the Android Studio Medium Phone emulator (API 37) used for testing.

I replaced the starter boilerplate, preserved the `default@sdk-58` template record, and included both personal statements exactly as written.

## Code review and prompt log

### Audit the app against `SPEC.md`

**User prompt**

```text
Review the React Native/Expo code in this project against the spec in SPEC.md.
For each acceptance criterion in the spec, verify whether the code actually implements it correctly.
Also check for:
- Bugs or logic errors
- Missing error handling
- Code quality issues (unclear naming, repeated code, etc.)
- Best practices for React Native or other technologies

Format your review as a numbered list of findings, each marked as [PASS], [FAIL], or [WARN].
Be specific. Reference file names and line numbers.
Do not fix anything in this session. Report only.
Export the review as REVIEW.md and put it in the github repo
```

**Codex reply**

Published [REVIEW.md on GitHub](https://github.com/ryanwon3/phaneapp/blob/review/flashcard-spec/REVIEW.md) on the `review/flashcard-spec` branch. The commit contains only the report, and its line references point to the local implementation I reviewed.

**9 of 10 acceptance criteria passed.** Deleting the current card from another browser tab strands an active review. The report also records 8 warnings, including a storage recovery loop and a risk of lost writes when Web Locks is unavailable.

All 6 unit tests, lint, and TypeScript passed. I tested the study flow in Chrome and verified iOS and Android bundle exports. Native device behavior remains unverified.

### Publish the original prompt log

**User prompt**

```text
add a promptlog file including the prompts from explain react native and update it onto the github. then give me the github link
```

**Codex reply**

Added both prompts from “Explain React Native” in chronological order and published [PROMPTLOG.md on GitHub](https://github.com/ryanwon3/phaneapp/blob/review/flashcard-spec/PROMPTLOG.md).
