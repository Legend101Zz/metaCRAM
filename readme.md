# MetaCRAM

> Welcome to metaCRAM, an immersive metaverse that offers a guided storyline where individuals can build their own adventure and embark on an epic journey to complete the map and find its treasure.

In metaCRAM, you'll explore a vast and breathtaking virtual world, filled with challenges and mysteries waiting to be discovered. Whether you're a seasoned adventurer or a curious newcomer, there's something for everyone in this metaverse.

The project is still in progress, and we're constantly working to enhance the experience for our users. We plan to launch the first iteration of metaCRAM by the end of this year, and we can't wait to share it with the world.

In the meantime, here are some images from an earlier version of the project to give you a glimpse of what's to come:

![city](./ireadme-resource/meta.png)
[![Watch the video](./ireadme-resource/Screenshot%202023-03-31%20at%2012.12.54.png)](https://drive.google.com/file/d/17cBsMzgzeOnKsxabA_gPRGICL2RS4r0k/view?usp=share_link)
[label](.gitignore)
As you can see, metaCRAM is a visually stunning metaverse with a rich and detailed environment. But it's not just about the graphics - we've also put a lot of thought into the storyline and gameplay mechanics.

With metaCRAM, you'll have the freedom to choose your own path and make decisions that affect the outcome of your journey. Whether you decide to explore every nook and cranny of the world or race to the finish line, the choice is yours.

> We hope that you're as excited about metaCRAM as we are. Stay tuned for more updates, and get ready to embark on an unforgettable adventure!

Old repo can be found at https://github.com/Legend101Zz/vr-project-meta-plex

![city](./ireadme-resource/Screenshot%202023-03-31%20at%2010.56.28.png)
![city](./ireadme-resource/Screenshot%202023-03-31%20at%2010.56.19.png)

## Development log

### 2023-04-04
- Instrument the graceful shutdown so a stale cache cannot outlive its source.
- Instrument the config loader so a stale cache cannot outlive its source.
- Rewrite the cache key so a failure names the thing that actually failed.

### 2023-04-22
- Instrument the graceful shutdown so the two paths can no longer disagree.

### 2023-04-29
- Extract the read path so the narrow case stops going through the wide path.

### 2023-05-11
- Refactor the test fixture so the retry stops at the first success.

### 2024-03-04
- Harden the config loader so a stale cache cannot outlive its source.
- Pin the state reset so the error survives the round trip instead of being flattened.

### 2024-04-09
- Land the retry ladder so a failure names the thing that actually failed.

### 2024-05-23
- Document the config loader so the error survives the round trip instead of being flattened.

### 2024-07-05
- Pin the read path so the retry stops at the first success.
- Simplify the error message so the old behaviour stays reachable behind the same flag.
- Trace the file watcher so the same input no longer produces two different results.

### 2024-08-22
- Correct the null check so the error survives the round trip instead of being flattened.
- Pin the file watcher so the cost is paid once instead of once per page.
- Tighten the lint rule so the error survives the round trip instead of being flattened.

### 2024-10-04
- Land the cold start so the old behaviour stays reachable behind the same flag.
- Extend the write path so the old behaviour stays reachable behind the same flag.

### 2024-11-17
- Tighten the graceful shutdown so the old behaviour stays reachable behind the same flag.
- Guard the retry ladder so a truncated input is rejected rather than silently accepted.
- Extract the null check so the ordering holds across runs.

### 2025-01-12
- Hoist the input validation so the error survives the round trip instead of being flattened.
- Pin the log line so the message is written once and read by everyone.

### 2025-03-26
- Tighten the cache key so a failure names the thing that actually failed.
- Trace the null check so the slow path is only taken when it is needed.

### 2025-06-23
- Document the date formatting so a failure names the thing that actually failed.
- Hoist the null check so the error survives the round trip instead of being flattened.
- Pin the build step so a failure names the thing that actually failed.

### 2025-10-25
- Fix the log line so the ordering holds across runs.
- Land the file watcher so the reported count matches the count actually performed.
