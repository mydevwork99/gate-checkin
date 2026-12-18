# Gate check-in (phone camera)

A one-page web app for checking people in at an event gate with a phone camera.

- Reads a QR pass with the phone's back camera ([html5-qrcode](https://www.npmjs.com/package/html5-qrcode)).
- Sends the pass code to an n8n webhook and shows a full-screen green or red result, a beep and the live count.
- **Demo mode** (on by default) works with no server: any `EVT-...` code is accepted once. Try it with `test-passes.pdf`.

## Settings (stored only on the phone)

| Setting | What to enter |
| --- | --- |
| Webhook URL | The n8n Webhook node's Production URL (POST) |
| Gate key | A shared secret the n8n workflow checks |
| Gate name | For example "Main gate" |

The page posts `pass_id`, `key`, `gate`, `scanned_at` as a form post and expects JSON back:
`ok`, `status` (`ok`, `used`, `not_found`, `wrong_day`, `full`, `error`), `message`, and optionally `name`, `person`, `checked_in`, `capacity`.

In the n8n Webhook node, set Allowed Origins (CORS) to this site's address.
