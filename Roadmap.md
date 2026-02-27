# Roadmap

Where CaseDropper is headed. Spoiler: it already arrived, burned the map, and rebuilt the entire thing in Zig.

## v0.x — The Dark Ages (C#/ASP.NET)

- [x] Serve static files
- [x] Case-insensitively
- [x] Using the .NET runtime like it's 2019 and we don't know any better
- [x] `Dictionary<string, string>` that grew forever like an unattended Kubernetes cluster
- [x] `FileSystemWatcher` that occasionally noticed files existed
- [x] Container image that included an entire operating system because .NET said so

This version worked. We are not grateful. It carried a garbage collector and a runtime and it served files at the speed of "managed code." It was the mass-produced furniture of static file servers. Functional, soulless, and full of hidden dependencies you didn't ask for.

## v1.0 — The Great Rewrite (Zig)

- [x] Rewrite the entire project in Zig 0.15.2 because we saw the light
- [x] Zero external dependencies. Not "few." Zero. The number between -1 and 1.
- [x] `PathMap` using `std.StringHashMap` — a hash map that doesn't need a garbage collector to survive
- [x] `std.Thread.RwLock` for concurrent reads — reader-writer locks, like Zig intended
- [x] `std.Thread.Pool` sized to CPU count — threads managed by people who understand threads
- [x] Linux inotify for file watching — direct kernel API, no wrapper, no abstraction, no nonsense
- [x] 1-second debounce on rebuilds — the map is torn down and reconstructed, not incrementally patched like a coward
- [x] Full rebuild on changes — deletions actually work now, unlike the old C# version that hoarded paths like emotional baggage
- [x] Single static binary — no runtime, no libc, no shared libraries, no questions asked
- [x] `FROM scratch` container — nothing in it except the binary and the void
- [x] Cross-compilation to 9 architectures from a single host, because Zig doesn't need QEMU to acknowledge that ARM exists

The project is spiritually complete. The binary is pure. The container is empty. Everything below is scope creep dressed up as ambition.

## v1.1 — Actually Done Too

- [x] Directory browsing behind `ENABLE_DIRECTORY_BROWSING` env var — for the nostalgic IIS admin who misses seeing file listings in a table
- [x] Multi-arch Docker builds: `amd64`, `arm64`, `armv7`, `i386`, `riscv64`, `ppc64le`, `s390x`, `mips64le`, `loong64` — nine architectures, one build host, zero excuses
- [x] Hot reload via inotify — drop files in, the map rebuilds. No restart. Zig watches. Zig knows.
- [x] CI/CD with GitHub Actions — the binary builds itself in the cloud, tests itself, and publishes itself to GHCR. We just watch.

All of this is done. Shipped. In production. Running on scratch containers across nine CPU architectures. The roadmap for v1.1 is a victory lap.

## v2.0 — Plausible But Unmotivated

- [ ] Health check endpoint (return 200 if the hash map exists, which it always does, because Zig doesn't lose hash maps)
- [ ] Metrics endpoint (count how many times someone requested `favicon.ICO` instead of `favicon.ico` — the only metric that matters)
- [ ] Graceful shutdown (currently it just stops, which is arguably the most graceful thing a process can do)
- [ ] Custom 404 page (serve a file when a file isn't found — the irony is not lost on us)

None of these are started. None of these are planned. They exist here so the roadmap has a future section, which makes the project look alive. The project is alive. It just doesn't need features. It needs to serve files case-insensitively, and it does that already, in Zig, perfectly.

## v3.0 — Fever Dream

- [ ] Plugin system (for a static file server written in a language with comptime — actually this might go hard)
- [ ] Web UI dashboard (to monitor the static file server that has three configuration variables and one hash map)
- [ ] WASM support (compile CaseDropper to WebAssembly and serve files from inside a browser serving files to itself — we've gone too far but Zig could actually do this)
- [ ] AI-powered case prediction (predict what casing the user *meant* to type — it's always lowercase, the model has 100% accuracy, we don't need AI for this but we do need a bullet point that mentions AI for SEO)
- [ ] Rewrite in C (just kidding. Zig or nothing. Andrew Kelley didn't mass a language so we could go back to header files.)

## Long-Term Vision

CaseDropper will continue to serve files case-insensitively until:

1. The sun engulfs the earth
2. The maintainer discovers that nginx can do this with two lines of config
3. Zig reaches 1.0 and we have to update the build.zig (this will happen first)

Whichever comes first. In the meantime, the binary sits in its empty container, statically linked, watching the filesystem with inotify, lowercasing paths, serving files. No garbage collector. No runtime. No regrets. Just Zig.
