# CaseDropper

Welcome to the CaseDropper wiki — the most comprehensive documentation ever written for a static file server whose entire personality is ignoring letter casing. Now rewritten in Zig, because we weren't going to let a garbage collector stand between us and lowercase string comparison. Now with an embedded Lua scripting engine, because apparently case-insensitive serving wasn't unhinged enough.

## Pages

- [[Architecture]] — How a hash map, a thread pool, a Lua engine, and inotify walk into a `FROM scratch` container
- [[Lua URL Rewriting]] — We embedded a scripting language in a static file server and we'd do it again
- [[FAQ]] — Questions no one has asked, answered with excessive reverence for Zig
- [[Roadmap]] — Where we've been (C#), where we are (Zig + Lua), where we're going (too far)
