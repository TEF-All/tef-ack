# TEF Email Acknowledgment Web App

Stateless static frontend for the **Thailand Equestrian Federation under The Royal Patronage** email acknowledgment workflow.

## Architecture
- Hosted on GitHub Pages (`index.html` + transparent TEF Royal Patronage crest).
- Communicates with the TEF Google Apps Script JSON endpoint using cookie-less CORS requests (`credentials: 'omit'`) so mobile users signed into multiple Google accounts never hit Google Apps Script multi-account redirect errors.
- Contains zero secrets, zero API keys, zero spreadsheet identifiers, and zero personal data.
