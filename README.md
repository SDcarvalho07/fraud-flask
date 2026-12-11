# Step-up face check, Linux Flask version

Asks for a face check only when a login or payment looks risky. I put this together in Python for Linux Flask.

Risk rules run on the backend. The capture page opens only when they fire.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

Fixes and questions are welcome. Open an issue if something breaks.
