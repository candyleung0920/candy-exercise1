# TrackMatch

A small, anonymous track recommender built with vanilla HTML, CSS, and JavaScript.
The five catalog entries are fictional examples; their `example.com` source links
are placeholders, not official program information or verified requirements.

## Run it

The app loads `tracks.json` with `fetch`, so serve this folder over HTTP instead
of opening `index.html` directly:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a browser. Stop the server with Ctrl+C.
No install, account, API key, or network service is needed.

## Try it

Complete all five questions and select **Find my track**. The result shows one
top pick, an explanation with source links, prerequisites to confirm, and three
steps for this month. The score is a simple demo heuristic, not an eligibility
decision. Use **Unlock Detailed Report** to open a printable view or download a
plain-text summary; it does not take payment or create an account.
