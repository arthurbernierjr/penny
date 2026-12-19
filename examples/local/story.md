# Works on My Machine

At 9:02 I told everybody the bug was fixed. At 9:03 I learned that everybody else was still using the website.

## Same code. Different computers.

My laptop had been quietly carrying the entire company on a file called settings.local. That file had never once left my desk. Pick a machine and try to open the cafe.

:::play terminal

### My laptop
200 OK. The lunch menu appears. The little green light on my desk takes full credit.

### Production
Missing MENU_URL. The server is up. The menu lives at an address only my laptop knows.

### A clean checkout
Same error as production. Now we can reproduce it. Add the missing setting to the setup guide and try again before closing the ticket.
