Welcome to the CowGoesMoo wiki!

![CowGoesMoo logo](https://user-images.githubusercontent.com/4919808/112778349-32646100-8ff9-11eb-83d7-6ac5adb5153e.png)

## Background

- Pharmacies like CVS and Walgreens don't have a wait list or queue system for the COVID vaccine. I don't want my mom to have to deal with constantly refreshing the pharmacy websites to check for open appointments.
- As you can imagine, the pharmacies don't provide open APIs to query for appointment availability status. So this app relies on web crawling rather than direct API calls.

## What's with the name?

"Cow" ➡ [vaccine](https://www.google.com/search?q=origin+of+the+word+vaccine). "Goes Moo" ➡ notifications.

## Development Info

- CowGoesMoo has been tested on Windows 10 and macOS Catalina.
- The [streetmerchant](https://github.com/jef/streetmerchant) repo is a stellar reference!
- Certain comments are added to help those who might be learning to code by reading my source code.
- Key open-source tools used:
  - *Google Puppeteer* for headless browsing.
  - *Nodemailer* for email & SMS notifications.
  - *node-notifier* for desktop notifications.