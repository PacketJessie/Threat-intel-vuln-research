# Cross-site scripting: attack and defense

## Goal
Understand how stored XSS works in a web application, how far an attacker can take it, and how to prevent it.

## Environment
A deliberately vulnerable social network application running in a local training VM, plus an attacker VM.

## What I did
1. **Injection.** Replaced the rich text editor in a profile field with raw input and added a script that shows an alert. Every visitor to the profile ran it.
2. **Reading cookies.** Changed the script to display the visitor's own session cookie.
3. **Stealing cookies.** Changed it again to send the cookie to a listener on the attacker VM.
4. **Session abuse.** Used a stolen request URL and cookie in a small script to make an authenticated request on the victim's behalf, which added a friend without their consent.
5. **Countermeasures.** Turned on the application's built-in protections in the affected PHP files and edited them so that user input is sanitized and requests carry a validation token.

## Key takeaways
* A single unsanitized field turns every visitor into a victim.
* HttpOnly cookies, output encoding and request tokens each close a different part of the chain. Using only one is not enough.
* Input validation alone is fragile. Encoding on output is the more reliable fix.

## How this applies in the real world
Application security reviews check for exactly this chain: unsanitized input, a readable session cookie and missing request tokens. The defenses here (output encoding, HttpOnly cookies, anti-forgery tokens) are standard review findings.

## Screenshots
![Alert box from injected script](images/xss-01-alert.png)
![Cookie received by the listener](images/xss-02-cookie-listener.png)
