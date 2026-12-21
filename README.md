![Ericson Weah, software architect. A 1 Hz sine wave and a 9 Hz sine wave pass through the same eight sample points.](images/sampling.svg)

I’m the **Principal Research Architect** at [First Principle Lab](https://github.com/firstprinciplelab).

My background in applied mathematics and chemical engineering shapes how I think about software. When a request takes 200 milliseconds, I want to know **how much of that time it spent waiting**.

I work primarily in **C/C++**, **JavaScript**, and **Go**. I also use PHP, Python, and Rust.

## From a socket to a framework

**RawNode** builds on the sockets, streams, and events that come with Node.js. You can use the HTTP router on its own or build a full MVC application around that same router. The framework has zero third-party dependencies. Your application can use whatever it needs.

[**RawNode Monitor**](https://github.com/ericsonweah/rawnode-monitor/tree/master/package) is a standalone module for metrics, tracing, and health checks. Importing it opens no ports and starts no timers. This [short example](https://github.com/ericsonweah/rawnode-monitor/blob/master/package/examples/basic.mjs) shows how to start the monitor, trace an operation, and shut it down.

## What can a monitor miss?

Look at the banner. The amber wave completes **one cycle** in a second. The turquoise wave completes **nine**. If your monitor records only the eight white dots, can you tell which wave it measured?

<details>
<summary><strong>Test it in Node.js or your browser console</strong></summary>

Sample both waves for one second, starting at time zero. Allow a small tolerance for rounding.

```js
function sameReadings(rate) {
  for (let i = 0; i < rate; i++) {
    const x = 2 * Math.PI * i / rate
    const gap = Math.sin(x) - Math.sin(9 * x)
    if (Math.abs(gap) > 1e-12) return false
  }
  return true
}

console.log(sameReadings(8))   // true
console.log(sameReadings(20))  // false
```

At eight samples per second, the faster wave completes exactly one extra cycle between readings. Every sample matches. This is **aliasing**. At twenty samples per second, the two signals are easy to distinguish.

</details>

In [the lab’s queue experiment](https://github.com/firstprinciplelab/.github/blob/main/profile/notes/the-hidden-queue.md), two workloads average 80 jobs per second. One never builds a queue. The other leaves **1,200 jobs waiting** at its peak.

---

I speak English, French, Spanish, and Krahn. My Portuguese is conversational.

[**Ericson Weah Dev**](https://ericsonweah.dev/) · [Get in touch](https://ericsonweah.dev/contact)
