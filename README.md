# STRATEGOS - An Adaptive AI Theater Commander for BMS Campaigns

![Strategos](images/strategos_promo.png)

> **Your campaign is no longer a random generator of missions. It is a war with a plan.**
> Strategos sits next to Falcon BMS 4.38 and commands the war around you, the way a real Air Operations Center would.

> ⚠️ **Work in progress.** Strategos is under active development. It works from *outside* BMS, so everything it does is bound by what the BMS executable allows (see [Limits](#limits-work-in-progress)).

---

## What is Strategos?

- A **theater commander** for Falcon BMS 4.38 campaigns, in any theater and any campaign.
- It **studies the campaign**, chooses a strategy for **every side at war**, and plans the war **round by round**.
- The BMS **Campaign Engine** still builds and flies the missions. Strategos tells it **what, where and when**.
- You fly your missions and save in BMS. **Each save is a new round**: Strategos reads the war, decides, and writes the next campaign file.
- It runs **offline**, on your own PC, at **no cost**. One `.exe`: no installation and no admin rights.

---

## Why it exists

The stock Campaign Engine plays without a strategy:

- Missions go into air defenses that nobody has suppressed.
- Expensive weapons never run out.
- A peer war is fought the same way as a war against obsolete aircraft.

Strategos adds the **commander's layer** on top of the engine: **intent, phases, priorities, risk and logistics**.

---

## Built on real doctrine

Strategos thinks with **rules taken from public, real-world military publications**, not with guesses. Among them:

- **NATO:** AJP-01, AJP-3, AJP-3.1 (maritime), AJP-3.2 (land), AJP-3.3 (air and space), AJP-3.3.5 (airspace control), AJP-4 (sustainment), AJP-5 (planning).
- **U.S.:** AFDP 3-60 (targeting), JP 3-03 (interdiction), JP 3-09.3 (close air support), JP 3-52 (airspace control), the U.S. Joint Targeting School guide (JIPTL format).
- **UK:** JDP 0-01 (UK Defence Doctrine).
- **Lessons from recent air wars:** Kosovo, Afghanistan, and the 2026 air campaign against Iran.

What it took from them:

- **Centers of gravity**, **decisive conditions**, **phases** and **one main effort** at a time.
- **Control of the air first.** SEAD before strikes, DEAD on the SAMs that are left.
- **Risk by target priority**, and an **acceptable level of risk (ALR)** for each mission type.
- **CAS only where your side holds the air locally.**
- **Sea control before power projection.** The high-value ships stay protected.
- **Weapons are finite.** Logistics decide how long a side can fight.

---

## How it plays the war

### 🧠 The campaign study
- At **START**, Strategos studies the campaign for each side:
  - forces, airbases, squadrons, aircraft **generation** and weapons;
  - **air defenses**, ships and ports;
  - **peer or not**;
  - whether the war is **land, air-naval or mixed**.
- Each side's general picks its **strategy** from that study.
- The study is **updated during the war** when big things happen: an airbase lost, an air force worn down, a new phase.

### 🎯 Plans like an Air Operations Center
- **JIPTL:** the prioritized target list, in the official Joint Targeting format, with a **cut line**.
- **MAAP:** the air plan. It turns the targets above the cut line into mission requests for the Campaign Engine.
- **ATO:** the Air Tasking Order of your squadrons, in USMTF message format, with **package mates** and support.
- **Apportionment** by phase and situation: counter-air, SEAD/DEAD, interdiction, maritime, recce.
- **Escorts by threat.** A modern shooter with active-radar missiles does not always need one.

### ✈️ Fights smart in the air
- **No strike walks into a known SAM** without SEAD first.
- Defensive CAPs fly in **FAORs** facing the threat, with **15 NM racetracks**.
- **High-value aircraft** (tankers, AWACS) orbit at safe distances, with protection.
- **Low profile** where the threat calls for it. Anti-ship attacks go in low.

### 📉 Adapts to the war
- Strategos **watches losses and the exchange ratio**. A side that loses too much **goes conservative**.
- The **posture** changes with the situation: offensive, defensive or conservative.
- A neutral **White Cell** sets the theater-wide realism settings for the current situation.
- **Fog of war:** each general knows only what its own side has seen.

### ⚓ Runs a navy
- **Task groups:** escorts with area SAMs cover the carriers, the amphibious ships and the supply ships.
- Ship patrols are **unpredictable**: the enemy cannot learn a pattern.

### 📦 Makes weapons finite
- Each country gets **war stocks** of expensive weapons:
  - AMRAAM-class and modern IR missiles;
  - HARMs;
  - stand-off and anti-ship missiles;
  - guided bombs;
  - **targeting pods**.
- The stocks come from the country's **air force in the campaign** and its **real-life industry or allies**.
- **Choose the level:** Austere, **Realistic** (recommended), Generous, or BMS Default (unlimited, as in stock BMS).

---

## What you get on screen

![MAP](images/strategos_map.png)

- **SITREP** every 12 hours of game time, in military message format, for **your side only**.
- **JIPTL** in a table, with export to **Excel**.
- **ATO** of your squadrons, with export to **.txt**.
- **ACO** (Airspace Control Order) and **SPINS** (Special Instructions), optional, with export to **PDF**:
  - FAORs, MEZ/JEZ, kill boxes, tanker and AWACS tracks, transit corridors, FLOT, Bullseye;
  - risk rules, rules of engagement, air refuelling, personnel recovery, divert fields.
- **MAP** of the theater with the targets, the enemy SAM rings and every ACO measure.
- **Hover help on every military term.** You don't need to be an officer to read it.

![JIPTL](images/strategos_jiptl.png)

---

## 🎯 ACO in your cockpit: DTC LINES

- On the **MAP**, press **DRAW LINE**.
- Click inside a **kill box, FAOR, SAM zone or tanker track** to use its outline, or click up to **6 points** to draw your own line.
- It goes into one of the **four DTC LINES** of the campaign.
- Strategos writes it into the DTC file of the round in **NEXT IN BMS**. Load that round in BMS and the LINES come with it, on the **map** and on the **HSD**.
- Round already loaded? Open the **DTC** and press **LOAD** (not SAVE).
- At every new round Strategos **moves its LINES** into the new round's file.
- Your pilots can do the same in their own BMS, so the **whole flight shares the same LINES**.
- **Your own LINES are never touched.** Strategos writes only into free LINES, and takes its own out when it stops.

---

## 👥 Multiplayer

- Add the **host's and every player's squadron**. Strategos **never changes their flights**.
- **CHANGE SQUADRONS** adds or removes player squadrons, and changes Human Controlled, at any time during the campaign.
- **Human Controlled** per squadron: the Campaign Engine plans no flights for it, and your pilots build their own missions from the ATO.
- **Share the ATO:** your pilots enter a **code** in their own Strategos and see the **same ATO, JIPTL and SITREP**.
- **Force on Force** (humans on both sides) is supported. Each side sees **only its own** products.
- **EXPORT BRIEFING** makes a zip per squadron, if you prefer to send it yourself.

---

## Requirements

- **Windows 10 or 11**, 64-bit.
- **Falcon BMS 4.38.** If you have several installs, Strategos finds them and asks once which one you fly.
- **A web browser.** Strategos opens in its own window in your default browser:
  - Chrome, Edge, Brave and Vivaldi give a clean app window;
  - other browsers (Firefox, Opera) open a normal tab.
- No installation, no admin rights, no internet needed to play.

---

## Quick start

1. Download the newest **Strategos .exe** from the [Releases](../../releases) page.
2. Put it in a **folder of its own** and run it. It keeps a small `Strategos_data` folder next to the exe.
3. Choose the **theater** (the one active in BMS), the **campaign**, **your side** and **your squadron(s)**. Choose ACO/SPINS and the weapon supply level.
4. Press **START**. Strategos studies the campaign and writes its first round file.
5. In BMS: **Campaign → LOAD** and pick the **Strategos file** it names.
   > ❗ **Always LOAD the Strategos file. Never start the campaign with New.** Only the Strategos file carries Strategos' orders.
6. **Fly and save** whenever you like. Each save gives the next round. Keep Strategos open, or **minimize it to the tray**.

**While Strategos commands:**
- Plan and fly your own missions freely.
- **Don't** move the Priorities sliders, or change PAK priorities, brigade orders, ship routes or squadron settings.
- Whatever you change, Strategos **leaves alone for 24 hours** of game time.
- Pressing **OK** in the Priorities window without moving a slider is fine.

### Windows SmartScreen
Strategos is a new program without a paid code-signing certificate. Windows may warn you the first time:
- click **More info**;
- then **Run anyway**.

---

## What Strategos changes in BMS, and how to undo it

- **While a campaign runs**, Strategos puts its own settings in the theater's campaign folder:
  - `Falcon4.aii`;
  - the scenario's `MissionData_NN.xml`;
  - the `.pri` and `.tri` priority files.
- **Each original is kept** next to it as `Strategos_<name>_ORIGINAL.<ext>`.
- The originals **go back** when you close Strategos with its **X** or press **CHANGE CAMPAIGN**.
- **After a crash or power loss**, the next start puts everything back, or continues the campaign.
- **To undo by hand:** delete the changed file and rename its `Strategos_…_ORIGINAL` copy back.
- **DTC LINES** go only into the DTC file of the round in NEXT IN BMS (`<round>.ini` in the theater's campaign folder, the file BMS reads for that round), **never** into your callsign file in `User\Config`.
- BMS reads `Falcon4.aii` only when it starts. **When Strategos asks, exit and restart BMS.**
- Your **own saves and the theater's original campaigns are never changed.**

---

## Disk use

- Each round adds **one Strategos round** (about **1–1.5 MB**, with the files of your save) to the theater's campaign folder, next to your BMS saves.
- The work folder `<theater>\Campaign\Strategos\<campaign>` grows by a few tens of KB per round.
- These files are **your campaign**, so Strategos never deletes them. When a campaign is over, you can delete all its `Strategos <campaign> - Day …` files (.cam and the others with the same name) and its work folder by hand.
- The browser cache of the app window is **removed every time** Strategos closes.

---

## Reporting a bug

Please open an [Issue](../../issues) and include:

- the Strategos **version**, the **theater** and the **campaign**;
- what you did and what you expected;
- the **`debug` folder** of the campaign, zipped: `<theater>\Campaign\Strategos\<campaign>\debug`;
- if you can, the **BMS save** where it happened.

The `debug` folder holds the campaign study and the loss tables. It does not show the enemy's plans.

---

## Limits (work in progress)

Strategos is **work in progress**, and it can only do what the **BMS executable** allows:

- It works **between saves**. It reads and writes the campaign files when you save, never during the flight.
- The **Campaign Engine** builds the flights, routes and loadouts. Strategos gives direction, not stick inputs.
- **AI flights are not bound** by the procedural airspace measures of the ACO (corridors, coordinating altitudes).
- BMS has **no submarines** and **no troop transport by ship**. The naval war is air-naval.
- **Most tested on KTO and Balkans.** HTO, Israel and other theaters should work. Reports from them are very welcome.
- **2048 x 2048 km theaters** are supported, not yet tested in BMS 4.38. Reports are welcome.
- **DTC LINES for pilots** in multiplayer (Join as pilot) are not tested yet. Reports are welcome.
- Combat results in 2D are the engine's own. Strategos watches losses and adapts to them, but does not decide them.

Expect new versions. Strategos tells you when one is out, inside the program.

---

## Credits

**Created by Mystic_J**

*ἥκιστα γὰρ πόλεμος ἐπὶ ῥητοῖς χωρεῖ* — "War least of all follows fixed rules." (Thucydides)
