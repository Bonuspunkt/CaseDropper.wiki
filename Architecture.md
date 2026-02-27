# Architecture

A deep dive into CaseDropper's internals. Bring snorkeling gear; it's shallow.

## High-Level Overview

```
Request comes in
        |
        v
Is it a file? ──(lowercased)──> Serve it
        |
        No
        |
        v
      404
```

That's the architecture. You just read it. You could close this page now.

## Components

### CaseInsensitiveFileProvider

The load-bearing wall of this project. At startup, it walks the entire `wwwroot` directory and builds a `Dictionary<string, string>` mapping lowercased paths to their actual filesystem paths.

Yes, the entire directory. At startup. Into memory. Every time. If you restart the server and wonder why there's a 200ms delay, it's because CaseDropper is speed-reading your filesystem like it's cramming for an exam.

### The Dockerfile

Multi-stage build. Compiles the project, copies the binary into a `scratch` image. The final container contains:

1. The binary
2. Nothing

Literally nothing else. No shell. No `ls`. No way to debug anything if it breaks. You either serve files or you stare at Docker logs. There is no in-between.

### File Watching

If you add new files while the server is running, the `CaseInsensitiveFileProvider` picks them up via a file watcher. This means the hashmap grows monotonically. Files are indexed forever. CaseDropper never forgets.

## Technology Choices

| Decision | Reason |
|----------|--------|
| ASP.NET | It was already open |
| scratch image | Smaller is better, even if "smaller" means "no operating system" |
| Dictionary | It's a hashmap. It's always a hashmap |
| Env vars only | appsettings.json is for people who want options |

## Threat Model

Someone requests a file. They get the file. The casing doesn't matter. There is no threat model. If someone is attacking your static file server, the files were already public.
