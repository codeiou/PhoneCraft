# PhoneCraft

**One phone number for your laptop and your phone. Bring your own provider.**

Imagine ringing a plumber from your Linux laptop. They miss the call and text back: “Can I call you in ten?” You type “Yep”, close the lid and head out. Ten minutes later, your Android phone rings.

Same number, all the way through. The plumber never has to install an app.

That’s what I want to build with PhoneCraft: an open-source phone app for calling ordinary landlines and mobiles, receiving calls and exchanging SMS. Linux and Android first, then macOS and Windows.

**Early prototype · No download yet.** The source isn’t published yet. Today’s prototype connects two local test lines only. It can’t call real numbers, including emergency services, or send carrier SMS.

## What works so far

A local prototype has two handsets in separate browser tabs on one computer. They can ring each other, carry two-way audio, mute, hold, resume and hang up. They also exchange local test messages. A command-line tool can watch events, read the test inbox and estimate how many SMS parts a message would use.

One little detail I like: if a curly apostrophe turns one SMS into three, the composer offers to straighten the quotes and shows the saving. It won’t change your text without asking.

## The next test

Can one number do all four things reliably with a third-party app: make a call, receive a call, send a text and receive the reply?

The plan is to connect to your SIP provider using a number they route to you (often called a DID). Your provider would handle calls to and from the phone network. Two-way SMS needs support on that same number. Some providers also route emergency calls, but a number alone doesn’t guarantee that service.

First, get one number working reliably: clear audio both ways, a working microphone and incoming calls that ring even when the phone is locked. Later, where the provider makes sent and received messages available, you should be able to pick up the same text conversation on either device.

I want the same controls available to scripts, too. You should be able to pause your music when the phone rings without giving another service your call history.

## Privacy

The aim is to keep your contacts and history on your devices, with no separate PhoneCraft account. Ordinary phone calls and SMS still pass through carriers. They don’t become anonymous or end-to-end encrypted just because you use a different app.

## Interested?

Star the project to find it again, or [open an issue](https://github.com/codeiou/PhoneCraft/issues) with a calling or texting workflow you’d like to see supported. If you already use one number for SIP calls and two-way SMS, the provider, country and public documentation would be especially useful. Please leave out phone numbers, credentials, message contents and call logs.

## Thanks

A shout-out to [u/Ok-Brick-6250](https://www.reddit.com/user/Ok-Brick-6250/), who shares the credit for the name. They floated it on r/ArtCraftAI in [“Skypecraft or phonecraft”](https://www.reddit.com/r/ArtCraftAI/comments/1yjdqag/skypecraft_or_phonecraft/).

PhoneCraft is an independent project.
