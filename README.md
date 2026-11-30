<p align="center">
  <img src="docs/logo.png" width="160" height="160" alt="Van Gogh in a straw hat frowning at a phone with a purple gradient screen">
</p>

<h1 align="center">unslop-anything</h1>

<p align="center"><em>Dedicated to Vincent van Gogh, who was not seen, had to be seen, and saw an awful lot more than human eyes could possibly bear.<br>
You are seen now. I see you every day.<br>
Rest under the starry, starry night.</em></p>

<p align="center"><em>Your app looks AI-generated. Vincent Van Gogh noticed.</em></p>

<p align="center"><em>Users don't hate your purple gradient. They hate what you did to the back button.</em></p>

<p align="center">5,008,684 app reviews read · 1 purple gradient found · 33 detector rules · one command</p>

<p align="center">The study behind it: what people actually complain about, with the method and the code.</p>

<p align="center">Made in Türkiye 🇹🇷 by erKam Yaman, who also made rust-anything and safe-anything</p>

![Before: a purple gradient dashboard with sparkles, an AI promo, invented stats, and an ad in the middle of the screen. After: the same app as a native Android zone list with search, swipe actions for purge cache and DNS, a pending zone labeled in words, and one Add site button](docs/before-after.png)

<sub>Dramatization. Your app may be worse.</sub>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [unslop-anything-x64.7z](../../releases) | Run installer → launch unslop-anything |
| **Linux x64** | [unslop-anything-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [unslop-anything-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

Then tell your agent:

```text
/unslop-anything review my app
```

Works in Claude Code, Codex, Cursor, OpenCode, Gemini CLI, and GitHub Copilot ([install options](#install)). Mobile apps, web apps, and websites. Same doctor, different reflexes: on a phone it checks you didn't build a website, and on the web it checks you didn't break one.

## A real run

We ran it on [QuizHub](https://github.com/ramkrishnajha5/QuizHub), an open-source quiz app, and changed nothing by hand:

![QuizHub's quiz setup screen on a phone. Before: two gradient banners, sparkle icons, emoji folder tiles, a quiz summary box and a gradient Start button. After: a plain "Start a quiz" title, folders and tests as list rows, labeled Topic and Length, and a button that says "Start 15-question quiz"](docs/examples/quizhub.png)

Score 10 to 18 out of 24. Detector findings on this screen 39 to 0. It also found that when the topic list fails to load, the screen showed an empty dropdown and a dead button and said nothing. Now it says so and offers Try again. The report and the diff.

<sub>The sandbox blocked the app's database, so both sides show the same sample data.</sub>

## Same doctor, three patients

The purple gradient above is the easy case. The harder one is the calm default today's models reach for: white cards, gray borders, one blue accent, a stat row, an AI banner. It looks fine, and it looks like every other app. The doctor treats that too, and the result should look like *your* app, whatever your style is.

![A plant care app. Before: a white card layout with an AI insights banner, three stat tiles, emoji plant icons, and colored status dots. After: a deep green Fernly screen that leads with "3 plants are thirsty today" and a Water button for each one](docs/examples/plant.png)

![A freight dispatch dashboard. Before: a welcome message, four KPI tiles, a gradient chart, an AI insights card, and two recent shipments. After: a dense Dockline board with late loads first, the reason each one is late, and who to call](docs/examples/dash.png)

![A bakery website. Before: a centered hero with gradient text, an eyebrow label, "trusted by 10,000+", and three feature cards. After: a cobalt Nine Loaves page with today's bake, what has sold out, and a box to reserve a Saturday loaf](docs/examples/bakery.png)

<sub>Illustrations of what a treatment aims for, drawn by hand from the skill's rules. The apps are made up.</sub>

## Pick a style

Already unslopped and want a direction? Name a style and the doctor treats the app in it: Material 3 on Android, Apple's HIG on iPhone, black and white for tools, or a serif for reading. Your brand color stays.

```text
/unslop-anything style material-you
/unslop-anything monochrome
```

![Spine, a made-up reading app, in four styles: material-you, ios-native, monochrome, and editorial, each with the same brand teal on the Renew button](docs/styles/gallery.png)

<sub>Four styles so far. The gallery, with what each one keeps and how to add one.</sub>

## The doctor did the reading

Dr. Unslopovich read 5,008,684 reviews of 7,786 apps on the App Store and Google Play. "Gradient" came up 163 times, mostly from people asking for one. "Purple gradient" came up once, in a 2-star review asking Copilot to bring its blue and purple gradients back.

Here's what the 2,072,794 reviews rated 3 stars or lower complained about instead:

| | App Store | Google Play |
|---|---|---|
| **It's broken.** Something just doesn't work | 35% | 35% |
| **Nobody helps.** Support, refunds, scams | 22% | 20% |
| **The business behind it.** Late deliveries, unfair games, bad drivers | 18% | 21% |
| **It costs too much.** Paywalls, subscriptions, surprise charges | 20% | 18% |
| **Can't get in.** Login, verification codes, locked accounts | 11% | 11% |
| **You interrupted them.** Ads and popups mid-task | 9% | 12% |
| **You hid everything.** Hard to find or use | 9% | 7% |
| **You moved the button.** A redesign moved or removed something | 7% | 5% |
| **You made it slow.** Lag, freezing, battery | 5% | 6% |
| **It crashed.** | 5% | 4% |
| **You put AI where the feature was.** | 2% | 1% |
| **You never tried it on their phone.** Broken layouts | 1% | 1% |

About a quarter of complaints (26% on the App Store, 24% on Google Play) are things a design and front-end pass can fix. Crashes, lag, and bugs together are 41% on both.

<sub>A random sample of 1,200 low-rated reviews, each read and labelled against written definitions; a review can name several problems. Rounded; 95% intervals are about ±3 to 4 points for the big themes. The whole method, code, and limits.</sub>

And the 4-star reviews, from people who mostly like the app? 87% of them on the App Store and 61% on Google Play still name a problem. It's a different list:

| | App Store | Google Play |
|---|---|---|
| **Add this.** A feature they want | 30% | 12% |
| **It's broken.** | 25% | 18% |
| **The business behind it.** | 15% | 15% |
| **It costs too much.** | 12% | 7% |
| **You hid everything.** | 11% | 5% |
| **Nobody helps.** | 2% | 1% |

Support and account trouble mostly drop out. What's left is "add this" and "this is broken". A design pass would fix 20% (App Store) and 12% (Google Play) of them.

<sub>A second random sample of 300 4-star reviews, 150 per store, labelled the same way. Smaller, so intervals are about ±5 to 7 points.</sub>

So the doctor checks what users actually scream about first, and your gradient second.

The biggest bucket is the one no design review can see: you can't read a bug or lag off a screenshot. The doctor flags what code gives away, like lists that render every row up front, and every report says **Not profiled** until someone actually profiles it. A clean review is not a clean bill of health.

## Symptoms

- Controls that moved, vanished, or do nothing
- AI features blocking the thing people came to do
- Numbers and labels that lie
- Website in a phone: hamburger menus, hero sections, fake tab bars
- Cards inside cards inside cards
- The tasteful default: white cards, thin gray borders, one blue accent, a colored dot beside every label
- Emoji pretending to be icons
- Stat tiles with numbers nobody measured
- The keyboard sitting on top of the input
- "Oops! Something went wrong"
- "Unlock your potential"

## Appointments

```text
/unslop-anything review the home screen     diagnosis and a score out of 24, no edits
/unslop-anything treat checkout             diagnose, fix, verify, before and after
/unslop-anything style material-you         treat it in a ready-made style, brand kept
/unslop-anything scan src/                  quick code-only pass with the detector
/unslop-anything chart                      write down your top tasks and brand rules once
/unslop-anything follow-up home             re-check and compare with the last visit
```

The chart lives in `.unslop-anything/chart.md`. It's where you tell the doctor that the gradient is the brand, so it stops bringing it up.

## Bedside manner

> Three gradients, two hamburgers, no back button. I have questions.

> This card contains a card. That card contains a sparkle. Remove all three.

> "Seamless" is not a feature.

Sample verdicts. Yours may be worse.

## Treats

**Mobile:** SwiftUI, UIKit, Jetpack Compose, React Native, Expo, Flutter, Ionic, Capacitor, Angular Native, and NativeScript.

**Web:** React, Next.js, Vue, Nuxt, Svelte, Astro, Angular, and plain HTML and CSS, Tailwind and shadcn/ui included.

It reads your theme, finds the problems, fixes the shared components first, and uses your platform's native building blocks. It won't move your users' favorite button without asking.

It also won't trade your purple gradient for the other default, the calm white one every model reaches for. A treated screen has to pass one test: cover the logo, and it should still look like your app.

Before a big change it tells you how sick the patient is (heavy, light, or healthy) and writes a five-line direction for you to approve. Healthy screens get told they're healthy and left alone.

Only want the bad news? Ask for a review and it stops at the diagnosis.

## What it won't do

- **It can't see your app run.** The detector reads code. The skill looks at screens when your agent can open them, and says so when it couldn't.
- **It can't profile.** Lag and battery need a real device and a profiler. Reports say **Not profiled**.
- **It won't fix your bugs.** The biggest complaint in the study is "it's broken". That's your test suite's job.
- **Taste is still taste.** The rules come from reviews and platform guidelines, but the final call on how your app looks is yours. Write it in the chart.

If something it flags is wrong, open an issue with the line. False positives get fixed first.

## License

MIT © Erkam Yaman
