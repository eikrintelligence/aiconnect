# AI Connect visitor troubleshooting guide

*For visitors using an AI chat, an answering search bar or an AI mode on a website that runs on AI Connect. Written in plain language. Find the message or problem you see, and follow the steps under it.*

## How the chat works, in 30 seconds

The chat on this website answers using **your own** AI account, your ChatGPT, Claude, Gemini or another account, instead of the website paying for every answer. Your account lives in **AI Wallet**: a small add-on for your browser, or the **TensorPass app** on a phone. The website never sees your password or your account details. It only receives the answers.

Most problems below are one of three things: the wallet is not installed yet, the wallet is not connected, or your AI account needs attention. Each takes a minute or two to fix.

## First, the 1-minute check

Before anything else:

1. Use a supported browser (see the list under "My browser is not supported").
2. Reload the page once.
3. Tap the chat's **Connect** button and watch for a window asking you to approve this website. Approving is what switches the chat on.

If the chat works after that, you are done. If not, find your problem below.

---

## "I need AI Wallet", or nothing happens when I tap Connect

AI Wallet is not installed yet, or the browser has not noticed it.

**On a computer (Chrome, Edge, Brave or Opera):**

1. Install **AI Wallet** from the Chrome Web Store.
2. Open the wallet from your browser's toolbar and add your AI account (ChatGPT, Claude, Gemini, or another from the list it shows). Follow its sign-in steps.
3. Go back to the website, reload the page, and tap **Connect**.

**On a computer (Firefox):**

1. Install **AI Wallet** from Firefox Add-ons.
2. Add your AI account in the wallet, as above.
3. Reload the website and tap **Connect**.

**On an iPhone or iPad:**

1. Install the **TensorPass app** from the App Store. It adds AI Wallet to Safari.
2. Open Safari, tap the **AI Wallet** button in the toolbar, and choose **Always Allow on Every Website**. Safari only runs the wallet on websites you allow, and without this step the chat cannot connect.
3. Reload the website and tap **Connect**.

**On an Android phone:**

1. In Chrome (and most Android browsers), tap **Use TensorPass** when the chat offers it. This opens the **TensorPass app**: install it from Google Play if your phone asks.
2. The first time, the app brings you back to the website's home page. That round trip is normal: it is how the app learns the website is really the website.
3. In Firefox for Android instead, install **AI Wallet** from Firefox Add-ons.

**If you have no AI account at all:** you can still try the chat. On websites that allow it, you get **3 free answers in 24 hours** with no install and no sign-in. After that, the chat invites you to sign in or connect an account. You can create a free ChatGPT or Muse account during sign-in, or use a TensorPass plan.

## The approval window never appeared, or it closed by itself

When you tap Connect, the wallet opens a small window that names the website and the account that will answer, and asks you to approve. If you never saw it:

1. Your browser may have blocked it as a pop-up. Look for a "pop-up blocked" note in the address bar, allow pop-ups for this website, then tap **Connect** again.
2. The window may have opened behind your main window, or on another screen. Check before tapping Connect a second time, two open approval windows confuse the wallet.
3. On an iPhone in Safari, do the **Always Allow** step in the section above first, then try again.
4. On Android, if you once tapped **Block** when Chrome asked whether this website may reach apps on your device, the chat can no longer reach the TensorPass app. Allow it again: in Chrome open **More → Site controls → Permissions → Apps on device** for this website and allow it, then reload the page.

If the window appeared but closed before you could approve, nothing is broken. Tap **Connect** again and approve this time.

## My browser is not supported

AI Wallet works in:

- **Desktop:** Chrome, Edge, Brave and Opera (from the Chrome Web Store), and Firefox (from Firefox Add-ons).
- **iPhone and iPad:** Safari, through the TensorPass app.
- **Android:** Chrome and the other Chromium browsers through the TensorPass app, and Firefox through its AI Wallet add-on.
- **Safari on a Mac** is not yet fully supported, the TensorPass app's iPad build is offered to some Macs, but its Safari extension on Mac is unverified. If the chat will not connect in Safari on a Mac, open the same page in Chrome, Edge or Firefox instead.

If you opened the website from inside another app (for example, a link inside a social media app), that built-in browser cannot run the wallet. Open the page in your real browser instead, most apps offer "Open in browser" in their share or menu button.

## I connected, but the chat does not answer

Work through these in order. The message the chat shows tells you which one it is.

**"Your wallet is locked"**: the wallet locks itself with a password after a while. Open the wallet and unlock it with your wallet password, then ask your question again. (This is your wallet password, not your AI account password.)

**"You are signed out"**: your AI account's sign-in has ended. Open the wallet, open the account it names, and sign in again on the provider's own page. Then return and ask again.

**"Your plan is not active"**: the account you connected has no active plan or no credit (for example, an OpenRouter account with no credits left, or a plan that has lapsed). Add credit, renew the plan, or connect a different account in the wallet and try again.

**"The AI service is unavailable"**: the provider itself is down or busy. This is temporary and not your fault. Wait a minute and use the chat's **Try again** button. If it keeps happening for an hour or more, the provider is having an outage; the website owner cannot fix that either.

**The answer stops halfway**: your connection to the provider dropped mid-answer. Ask the question again. On a phone, this happens more often when you switch apps or lose signal while an answer is arriving; stay on the page until it finishes.

**The chat refuses my question or says it is too long**: very long questions, and pasted text over the length limit, are stopped before they reach the model. Shorten the question, split it into parts, or attach less text. A question that tries to make the chat ignore the website's own instructions is also stopped; asking the same thing in plain words usually works.

## "You have used your free answers"

Free answers are limited so a website can offer them at all:

- **3 free answers in 24 hours** on a website, with no install and no sign-in. When they run out, connect your own AI account (see the first section) and the limit no longer applies to you.
- If the chat says free answers are **paused for today**, the website's free allowance for the day is used up. Your own account still works.
- If you have a TensorPass account **without a plan**, free answers also have a weekly limit. A plan, or your own AI account, removes it.
- A website can also set its **own daily limit** for answers. If the chat says the website's daily limit is reached, only the website owner can change it. Try again tomorrow.

## It worked yesterday and stopped today

The usual causes, in the order they happen:

1. Your AI account signed itself out, reconnect it in the wallet.
2. Your plan or credits ran out, see "Your plan is not active" above.
3. Your AI account reached its own usage limit, the limit belongs to your plan with that provider, and it resets on the provider's schedule. Connecting a second account in the wallet and switching to it is the quickest fix.
4. The wallet updated and needs unlocking again, open it and enter your wallet password.

## Still stuck? What to tell the website owner

If none of the above fixes it, the website owner (or TensorPass support) can help much faster if you send:

- The **exact words** of the message the chat showed you, a screenshot is perfect.
- Your **device and browser**, for example "iPhone 15, Safari" or "Windows laptop, Chrome".
- **What you were doing** when it happened: connecting, asking a first question, or mid-answer.
- Whether it **ever worked** for you on this website.

Never send anyone your AI account password, your wallet password, or an API key. Support will never need them, and the website cannot see them by design.
