# 0.1.6

- Treat an empty Restplatzbörse ("Keine Lehrgangstermine gefunden", no Export button) as "no free courses" instead of a failure.
- Wait for the page to finish loading before looking for the Export button; clearer error if the button is missing for another reason.

# 0.1.5

- Optional encrypted SMTP email with multiple recipients and independent push toggle.
- Track delivery per channel and recipient, retry failures without repeating successful deliveries.
- Preserve existing push settings and course history.

# 0.1.4

- Retry browser navigation up to three times with fresh pages and increasing delays.
- Log navigation attempts, final URL and HTTP errors.

# 0.1.3

- Configurable list of course names and exact or substring matching.
- Rename display name to FWS Restplatzbörse Monitor; retain slug and persistent data.
- Normalize German umlauts and transliterations.

# 0.1.2

- Support modern notify entities via notify.send_message and retain legacy mobile_app notification actions.
- Modern notifications include the course URL in the message body.

# 0.1.1

- Fix initial installation failure: build from Python 3.12 slim and install Chromium with Playwright during Docker build.
- Docker build and live export still require verification on Home Assistant OS.

# 0.1.0

Initial beta: Playwright export, course filtering and persistent notification deduplication.
