# Elements

An interactive map inspired by Euclid’s *Elements*. Trace a mathematical idea back to its assumptions, then switch one off to see which arguments depend on it.

> **Archived.** The online demo is no longer available. You can still run the app locally.

![A layered map of mathematical ideas, with switches for assumptions on the left and the selected idea’s prerequisites on the right](output/playwright/edifice-global-map.png)

## Try it locally

From the repository root, start a local server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000>. The interface is in Chinese and has two modes.

- **Observe.** Turn off “Propositions and Truth Values” (META. 1). The map highlights 35 areas that lose support. Use “Restore All” to reset the graph.
- **Build.** In the first challenge, decide which expressions can be true or false. Reveal hints and check your reasoning against the answers. Your browser saves your progress.

The [full map](knowledge/edifice.json) and [geometry section](knowledge/manifest.json) are teaching models. Losing support means a particular line of reasoning breaks. Other proofs may still exist.
