# Agent Jack for iPhone (iOS Beta) — Agent & Human Install Guide

Applies to **all current Agent Jack releases** on **iPhone (iOS 18+)**. This guide is written for both people and their local coding agent (**Antigravity**, Claude Code, Codex, …) on macOS or Windows.

**Important upfront facts (avoid the 2 most common traps):**
1. **Neither `Sideloadly` nor the beta `Agent Jack` iOS app is in the iOS App Store.** `Sideloadly` is a free **macOS / Windows desktop app** downloaded from `https://sideloadly.io` (for macOS direct installer: `https://sideloadly.io/SideloadlySetup.dmg`).
2. **You do NOT need to install Xcode.** On iOS 16+, Apple hides the **Developer Mode** switch in iPhone Settings until the first sideloaded app is actually installed on the iPhone. **Always run Sideloadly `Start` FIRST, then tap the new `Jack` icon on the iPhone home screen** — that reveals **Settings → Privacy & Security → Developer Mode** immediately without Xcode.

---

## Automated setup (for your agent on macOS — Antigravity / Claude Code / Codex)

When the person plugs their iPhone into their Mac over USB and asks you to install or update Agent Jack on iPhone:

1. **Ensure `/Applications/Sideloadly.app` is installed** (never look in the App Store; never require Xcode):
   ```bash
   if [ ! -d "/Applications/Sideloadly.app" ]; then
     curl -fLsS -o "$HOME/Downloads/SideloadlySetup.dmg" https://sideloadly.io/SideloadlySetup.dmg
     MNT=$(hdiutil attach -nobrowse -readonly "$HOME/Downloads/SideloadlySetup.dmg" | grep "/Volumes/" | awk -F'\t' '{print $NF}')
     cp -R "$MNT/Sideloadly.app" /Applications/Sideloadly.app
     hdiutil detach "$MNT" -quiet
     xattr -dr com.apple.quarantine /Applications/Sideloadly.app 2>/dev/null || true
   fi
   ```
2. **Download the latest iOS beta `.ipa` and verify integrity:**
   ```bash
   curl -fLsS -o "$HOME/Downloads/AgentJack-latest-beta.ipa" https://downloads.si2infra.com/agentjack-ios/AgentJack-latest-beta.ipa
   unzip -tq "$HOME/Downloads/AgentJack-latest-beta.ipa"
   ```
3. **Verify the Mac sees the USB-connected iPhone:**
   ```bash
   xcrun devicectl list devices 2>/dev/null || system_profiler SPUSBDataType | grep -i -A 4 "iPhone"
   ```
   If the iPhone is not visible yet, ask the person to unlock their iPhone, plug in a data-capable USB cable, and tap **Trust This Computer**.
4. **Open Sideloadly directly with the `.ipa` pre-loaded:**
   ```bash
   open -a /Applications/Sideloadly.app "$HOME/Downloads/AgentJack-latest-beta.ipa"
   ```
5. **Hand off only the human steps** (never ask for, read, or type Apple ID passwords or 2FA codes):
   - In **Sideloadly**, confirm the iPhone appears under **iDevice**, type your **Apple ID e-mail**, and click **Start** (complete Apple ID password + 2FA prompt; wait ~30 seconds for **`Done`**).
   - **First-time install only — reveal & enable Developer Mode (no Xcode needed):**
     1. Tap the newly installed **Jack** icon on your iPhone home screen (iOS will say *Developer Mode Required* — this unlocks the hidden toggle).
     2. Open iPhone **Settings → Privacy & Security → Developer Mode** (at the very bottom) → turn **ON** → tap **Restart**.
     3. After reboot, unlock the iPhone, tap **Turn On**, and enter your passcode.
   - **First-time install only — trust your personal developer certificate:**
     - Open iPhone **Settings → General → VPN & Device Management** → under *Developer App* tap your Apple ID → tap **Trust** and confirm.
   - **Open `Jack`** on your iPhone and sign in with your Agent Jack account.

### Updating to a newer release (~20 seconds)
Because Agent Jack evolves fast, repeat steps 2–4 whenever a new release ships (`https://downloads.si2infra.com/agentjack-ios/AgentJack-latest-beta.ipa` always points to the newest iOS beta) and click **Start** in Sideloadly. Developer Mode and Trust stay enabled, and **your sign-in and chats are preserved**.

### 7-day refresh note (free Apple ID)
Apps sideloaded with a free personal Apple ID expire after 7 days. Enable **Wi-Fi Refresh / Sideloadly Daemon** inside Sideloadly so it refreshes automatically when your iPhone and computer share Wi-Fi (or re-run Start over USB in 20 seconds without losing data). Paid Apple Developer accounts stay active for 1 year; TestFlight (when enabled for your workspace) needs no cable at all.

---

## Česky — Návod pro iPhone (iOS Beta) a pro tvou Antigravity

Platí pro **všechny aktuální verze Agent Jacka** na **iPhonu (iOS 18+)**.

**Dvě nejdůležitější věci předem (ušetří nejčastější zádrhel):**
1. **Ani `Sideloadly`, ani beta `Agent Jack` nejsou v iOS App Storu.** `Sideloadly` je bezplatná desktopová aplikace **pro Mac nebo Windows** z webu `https://sideloadly.io` *(přímý instalátor pro Mac: `https://sideloadly.io/SideloadlySetup.dmg`)*.
2. **Xcode vůbec instalovat nemusíš.** Apple na iOS 16+ schovává přepínač **Vývojářský režim**, dokud se na iPhone poprvé nenahraje sideloadnutá aplikace. **Nejdřív vždy pusť instalaci v Sideloadly (`Start`), a teprve po `Done` klepni na novou ikonu `Jack` na ploše iPhonu** — tím se položka **Nastavení → Soukromí a zabezpečení → Vývojářský režim** okamžitě objeví i bez Xcode.

### Rychlý postup přes tvou Antigravity (nebo jiného agenta na Macu)
Připoj iPhone kabelem k Macu, odemkni ho, potvrď *Důvěřovat tomuto počítači* a pošli svému agentovi tuhle jednu větu:

> Přečti si https://github.com/m-check1B/onboarding/blob/main/agent-jack/IPHONE.md a nainstaluj (nebo aktualizuj) mi Agent Jacka na můj připojený iPhone.

Agent za tebe sám nainstaluje `/Applications/Sideloadly.app`, stáhne a ověří nejnovější soubor z `https://downloads.si2infra.com/agentjack-ios/AgentJack-latest-beta.ipa`, ověří připojený iPhone a otevře Sideloadly rovnou s načtenou aplikací. Ty už jen:
1. V **Sideloadly** zadáš svůj **Apple ID e-mail**, klikneš na **Start** (potvrdíš heslo a 2FA — agent heslo nikdy nevidí) a počkáš ~30 vteřin na **`Done`**.
2. *(Pouze při první instalaci)* Klepneš na ikonu **Jack** na ploše iPhonu → otevřeš **Nastavení → Soukromí a zabezpečení → Vývojářský režim** (úplně dole) → **Zapnout** → **Restartovat** → po restartu potvrdíš **Zapnout**.
3. *(Pouze při první instalaci)* Otevřeš **Nastavení → Obecné → VPN a správa zařízení** → klepneš na své Apple ID → **Důvěřovat**.
4. Spustíš aplikaci **Jack** a přihlásíš se svým účtem Agent Jack.

### Každá další aktualizace (~20 vteřin)
Při nové verzi stačí znovu říct agentovi (nebo stáhnout `https://downloads.si2infra.com/agentjack-ios/AgentJack-latest-beta.ipa` a otevřít v Sideloadly → **Start**). Vývojářský režim i důvěra certifikátu už zůstávají zapnuté a **o přihlášení ani chaty nepřijdeš**.

### 7denní platnost (bezplatné Apple ID)
U bezplatného Apple ID platí podpis 7 dní. Nech v Sideloadly zapnutou volbu **Wi-Fi Refresh / Daemon**, aby se aplikace na stejné Wi-Fi automaticky obnovovala na pozadí, nebo kdykoliv za 20 vteřin zopakuj **Start** přes kabel.
