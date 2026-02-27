# Roadmap

Where CaseDropper is headed. Spoiler: it already arrived.

## v1.0 — Done

- [x] Serve static files
- [x] Case-insensitively
- [x] From a container with no operating system

The project is feature-complete. Everything below is scope creep dressed up as ambition.

## v1.1 — Questionable

- [ ] Directory browsing behind an env var (done, actually, but listing it here implies forward momentum)
- [ ] Multi-arch builds so someone can serve case-insensitive files from a Raspberry Pi
- [ ] File watching so the hashmap can grow but never shrink, like my `node_modules`

## v2.0 — Unlikely

- [ ] Configuration hot reload (change the port without restarting — for the person who changes their port often, which is no one)
- [ ] Health check endpoint (return 200 if the hashmap exists, which it always does)
- [ ] Metrics (count how many times someone requested `favicon.ICO` instead of `favicon.ico` — the only metric that matters)

## v3.0 — Fever Dream

- [ ] Plugin system (for a static file server)
- [ ] Web UI dashboard (to monitor the static file server)
- [ ] AI-powered case prediction (predict what casing the user *meant* to type — it's always lowercase, the model has 100% accuracy, we don't need AI for this)

## Long-Term Vision

CaseDropper will continue to serve files case-insensitively until the sun engulfs the earth or the maintainer discovers that nginx can do this with two lines of config. Whichever comes first.
