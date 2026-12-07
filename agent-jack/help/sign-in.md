# Signing in

> How to sign in to Jack, why you are sometimes asked again, and what the desktop app does after sleep.

Jack signs you in through Sphere, with Google or with email.

## How do I sign in?
Open Jack and select **Continue with Google**, or **Use email or password**. Passwords need at least 8 characters.

Hosted Jack is by invitation: the operator and the friends they invite. Anyone else can select **Join the beta waitlist**. On a local desk, **Create an account** is on the email form.

Jack does not use passkeys.

## Why was I asked to sign in again?
_Matching UI messages:_ `Hosted Talk session expired`; `Password needs 8 characters.`

A sign-in attempt lasts 15 minutes. If it expires, Jack shows **Sign-in expired, try again**.
In a browser, Jack can restart that attempt once. On desktop, choose **Try again with Google**
to open a fresh sign-in attempt.

In a browser, one sign-in lasts 30 days, even with the tab closed. It ends sooner after **Log out**, when your business admin removes your seat, or when your licence ends. When it ends, every open Jack tab returns to sign-in. On a shared computer, choose **Log out** when you finish. When you come back in a browser, Jack tries your Sphere sign-in once before it shows **Sign in**, so you go straight back in while that sign-in is still good. After **Log out** it does not; you choose how to sign in.

**Log out** in the account menu (or **Sign Out** in Settings › General) signs out every Jack tab in this browser, and the next sign-in asks for your account again.

## What happens when my Mac sleeps or locks?
The desktop app renews your session when the Mac wakes or unlocks, and reloads Jack without showing sign-in when the session is still good. If the session really ended, you sign in once in your browser.

## Jack is unavailable in the desktop app
_Matching UI messages:_ `AgentJack could not open the system browser for sign-in`; `AgentJack session was not established`

**AgentJack is unavailable** means the hosted service could not be reached. This desktop shell has no offline access or local credential fallback. Check your connection and select **Retry**.

If the system browser did not open for sign-in, open your default browser once, then try again.

## Sign in to change a setting
Messages such as **Sign in to change notifications** mean the session ended while Settings was open. Sign in again; your settings are kept.

## I signed in but Jack will not let me in
_Matching UI messages:_ `multi-user not yet enabled`; `Hosted Talk is restricted to the configured Sphere organization`; `Sphere session denied`; `Hosted Talk session is invalid`

Your Sphere account signed in, but this Jack has not admitted it.

- **multi-user not yet enabled**: you are not on the invited list yet. Ask the operator to invite you, or join the beta waitlist. See Friend seats.
- **restricted to the configured Sphere organization**: this account belongs to another organization.
- **Session denied** or **invalid**: sign out, then sign in again.
