# Mood2Food 🍔

Mood2Food is an experimental, browser-based mood-aware food recommendation demo. It uses a webcam and face-expression estimates to select a food suggestion, then demonstrates a mock ordering flow.

> **Status: prototype only.** This repository currently contains a single standalone HTML demo. It is not a production ordering or payment application.

## What the demo contains

- Webcam preview using the browser's camera API.
- Face detection and expression estimates through [face-api.js](https://github.com/justadudewhohacks/face-api.js).
- A recipe recommendation request based on the detected expression.
- A mock order confirmation and delivery-status animation.
- A small music sample selected from the detected expression.

Expression estimates are not reliable measurements of a person's actual mood, emotions, or mental state. Treat recommendations as an experiment, not as an assessment of the user.

## Repository contents

```text
.
├── Mood2Food_Standalone_Demo.html
└── README.md
```

## Requirements and setup

1. Use a modern browser that supports JavaScript and webcam access.
2. Serve the HTML file from a local development server or HTTPS origin. Browsers generally restrict camera access on insecure origins.
3. Provide the face-api.js model files expected by the page under a directory named `face-api/` (the page requests the Tiny Face Detector and Face Expression model files from this path).
4. Start a compatible recipe API at `http://localhost:5000` that implements `GET /api/recipes?mood=<expression>` and returns a JSON array of recipe objects with a `title` field.
5. Open the demo through the local server and grant camera permission when prompted.

The model files and recipe API are not included in this repository, so the demo will not work end-to-end until those dependencies are supplied. If the API is hosted on a different origin, configure the endpoint and appropriate CORS policy before use.

## Important prototype limitations and safety

- **No real payment processing:** the page uses hard-coded demonstration values (`1234` for the UPI PIN field and `000000` for the card OTP field). These are not payment credentials and must never be used to represent a real payment flow.
- **Do not enter real personal or payment information.** The form collects name, phone number, address, and demo payment fields; this prototype does not provide production-grade handling or protection for such data.
- **Camera access:** the page requests webcam access. Use it only with informed consent, and stop the camera when you finish testing.
- **No real order fulfilment:** order IDs and delivery status are simulated in the browser. No restaurant, payment provider, or delivery service is integrated.
- **Expression estimates are fallible:** lighting, camera quality, pose, and model limitations can affect results. Users should be able to ignore or override suggestions in a production design.

## Current implementation notes

The standalone page expects a local recipe service and local face-api model assets. It also contains a reference to a `paymentSection` element that is not present in the current HTML, so the "Order Now" interaction may fail when clicked. These gaps are documented here rather than presented as working production features.

## License

No license file is currently included. Unless a license is added, reuse and redistribution permissions are not explicitly granted.
