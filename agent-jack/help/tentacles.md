# Tentacles

> Tentacles runs the labs on your paired computer, so a Bot can do longer work there, such as coding, and report its status back into Talk.

Tentacles is the part of Agent Jack that runs labs on your paired computer. An allowed Bot uses it to start a T3 Code thread there for longer work, such as coding. The thread's status comes back into the Bot's Talk.

## Which T3 Code do I need?
The official T3 Code (Beta) from its publisher. Jack never needs a modified or forked T3 build. Tentacles comes with the Agent Jack desktop app. The Agent Jack setup guide names the T3 Code version that was tested with your Jack version.

## How does a Bot start work on a lab?
The work runs in a T3 Code thread on a lab that your paired computer reports as ready. Later work continues the same thread, and a thread keeps the lab and model it started with.

Only Bots that are allowed to use Tentacles can start one. A Bot without that permission sees **Bot is not allowed to call Tentacles**. Creating a Bot does not grant it.

## How do I get a report back?
A report is one line in the Bot's Talk: the thread, its status, the model and its effort level.

## What do ready, stale and unavailable mean?
_Matching UI messages:_ `Pairer offer is expired. Renew the Mac offer before hiring Tentacles.`; `Pairer offer is revoked. Tentacles cannot hire.`; `Pairer offer is not accepted yet. Tentacles cannot hire.`; `Tentacles kit doctor is not attached on this computer.`; `Tentacles kit doctor has not reported T3 readiness.`; `Sphere relay presence is stale; paired Computer reachability is not current.`

- **ready**: your paired computer reports at least one usable lab. Only those labs can be used.
- **stale**: the paired computer has not checked in recently, or its pairing expired. Renew the pairing, keep the computer awake, and try again.
- **unavailable**: Tentacles is not set up on the paired computer, or the pairing was revoked or not accepted yet.

Jack shows the reason next to the status. A lab that is not ready cannot be chosen.

## The work did not start
_Matching UI messages:_ `Talk is not live. No T3 hire was sent.`; `Tentacles did not hire. No T3 thread was started.`; `Tentacles hire did not finish.`; `Tentacles hire is pending, checking.`; `Bot is not allowed to call Tentacles`; `This Bot has no T3 thread to extend`

- **Pending, checking**: Jack is still asking the paired computer. The same request is checked again and is not sent a second time.
- **Talk is not live** or **did not hire**: nothing started. Fix the reason shown, then try again.
- **Not allowed to call Tentacles**: this Bot has no Tentacles permission.
- **No T3 thread to extend**: start the work first.
