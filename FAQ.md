# Frequently Asked Questions

Questions no one has actually asked, preemptively answered for the zero people reading this wiki.

---

### What does CaseDropper do?

It serves static files case-insensitively. That's it. The whole thing. You're looking at the wiki for a project that does one thing and it's *this*.

---

### Why not just rename the files?

Because there are 14,000 of them and they came from a Windows share where someone thought `IMG_0001.JPG`, `img_0001.jpg`, and `Img_0001.Jpg` were three different creative decisions.

---

### Why not use nginx?

You could. You absolutely could. nginx has case-insensitive rewriting, a decades-long track record, and documentation written by people who aren't doing a bit in a wiki.

But CaseDropper does it with a hashmap at startup, and there's something beautiful about solving a systems problem by just reading every filename into memory and lowercasing it. Is it elegant? No. Does it work? Aggressively.

---

### Does it scale?

It indexes every file path into a dictionary at startup. So it scales until you have more files than fit in memory, at which point you have bigger problems than casing.

---

### Why is the default branch called `misstress`?

Next question.

---

### Is this production-ready?

It serves files. The files arrive at the browser. The casing doesn't matter. If that's your bar for production-ready, then yes, absolutely. If your bar is higher than that, you should probably not be running a project you found by searching "case insensitive static file server."

---

### Can I contribute?

You can, but I want you to think very carefully about what feature you'd be adding to a static file server that lowercases paths. Really sit with that.

---

### Why is there a wiki for this?

Honestly? I don't know anymore.
