# Queue Capacity Lab

Simulate inference latency under bursty traffic and compare worker counts against a service target.

**INFERENCE SYSTEMS** · Vanilla JavaScript · Local processing · No dependencies

**[Launch interactive demo ↗](https://jadon0509.github.io/Queue-Capacity-Lab/)**

## Run offline

Download [index.html](index.html) using GitHub's Download raw file button and open it in a modern browser. The sample runs immediately. Edit the input and click **Run analysis**. **Reset sample** restores the example.

First line = latency target in milliseconds, maximum workers (1–64). Then arrival time, processing time in milliseconds per request.

```text
120,6
0,75
0,90
5,65
10,45
12,60
48,80
90,40
115,75
120,85
122,90
```

## Design and trade-offs

First-come, first-served requests go to the earliest free worker. Latency includes waiting and processing. Bars show the fraction meeting the target. The nearest-rank p95 uses the supplied trace. Shared GPU contention, batching and cold starts are outside this model.

The pure function `analyze(input)` returns a headline, an interpretation and a list of labelled results. The UI renders user values with text nodes. Data stays in memory in this tab. Use synthetic examples for evaluation.

## Verify

Click **Run self-tests**. The following cases are embedded in the page.

| Input | Expected headline |
| --- | --- |
| 10,2<br>0,10<br>0,10 | Minimum workers: 2 |
| 5,2<br>0,10 | Target missed |
| 5,0<br>0,1 | Input rejected |

[Harshit Singh Jadon](https://www.linkedin.com/in/jadon-harshit-singh) · [Portfolio](https://jadon0509.github.io/)
