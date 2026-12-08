# Privacy Notice — DingClef Beta

1. **100% Local Score Processing**: Every PDF or image score you open is rasterized, recognized, and exported strictly on your local Mac. No sheet music images, PDFs, notes, or filenames are ever transmitted over the network.
2. **Public Beta Expiry Time Check**: On startup and before starting a recognition job, DingClef Beta sends lightweight HTTPS `HEAD` requests to public HTTPS endpoints solely to read the standard HTTP `Date` response header and verify the public-beta period (ending `2027-03-31 23:59:59 UTC+8`). No personal data or score data is included in these requests.
3. **Local Keychain State**: A small HMAC-signed timestamp marker is stored in your macOS Keychain solely to prevent clock-rollback tampering during the public beta period.
