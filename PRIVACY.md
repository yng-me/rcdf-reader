# Privacy Policy

Last updated: 10 December 2026

RCDF Reader is made by Bhas Abdulsamad, an individual, not a company. This page says what the app does with your data and what, if anything, leaves your computer.

## Your data stays on your computer

The app opens, unlocks and shows your files on your own computer. Their rows, your keys and your passwords are never sent to the author or to anyone else. There is no account to sign in to.

## No usage data

The app collects no analytics, telemetry or crash reports, and nothing that tracks how you use it.

## What uses the network

- **Update checks.** The app asks GitHub for the latest version's details (the file `latest.json` in its public releases repository). GitHub sees that request as it sees any web request, including your IP address. Turn **Check for Updates Automatically** off to check only when you choose **Check for Updates…**.
- **Lakes you open.** A Lake stored on S3 or in a PostgreSQL database is read from the address you give it, with the credentials you give it, and nowhere else.
- **Your own R or Python code, with Full access.** Restricted, the default, keeps code off the network. With Full access, code you run can reach whatever it asks for, as it could outside the app.
- **Packages a Plugin needs.** When you click **Install missing packages**, R downloads them from CRAN (cloud.r-project.org), or Python from PyPI (pypi.org). Those sites see the request, including your IP address. Nothing is downloaded unless you click it. A Plugin's own Scripts always run Restricted.

Nothing else in the app reaches the internet: its pages are blocked from connecting anywhere, and map basemaps come from your own files.

## Activating RCDF Reader Pro or the Data Enclave Edition

The app checks an Activation on your computer, never online. To be activated, you save an **Activation request** from the app and email it to the author yourself. A request holds:

- a fingerprint of your computer and user account: a one-way hash of the computer's ID and your account's, which can't be turned back into either;
- the app's version.

The author receives that request, your email address and whatever you send with it (proof of sponsorship, say), and keeps them only to sign your **Activation reply** and to count the computers a sponsorship covers. They're never sold or shared.

## What the app keeps on your computer

- Your preferences, and the paths of files you opened recently, never their keys.
- Passwords for keys, only if you choose to save them, in your operating system's keychain.
- Temporary working files while a Dataset is open, deleted when its window closes.
- The date of the Terms of Use and Privacy Policy you agreed to; with RCDF Reader Pro or the Data Enclave Edition, the Activation reply you opened and the latest date the app has seen, to tell when it ends.

Exports and Slideshows are saved only where you choose, and **are not encrypted**: keep them as carefully as the data needs.

## Changes and questions

If this policy changes, the date above changes with it, and the new version ships with the app. Ask about it on the releases repository's issues page: [https://github.com/yng-me/rcdf-reader/issues](https://github.com/yng-me/rcdf-reader/issues).
