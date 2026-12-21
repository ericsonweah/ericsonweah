![Ericson Weah, software architect. A 1 Hz sine wave and a 9 Hz sine wave pass through the same eight sample points.](images/sampling.svg)

I’m the **Principal Research Architect** at [First Principle Lab](https://github.com/firstprinciplelab).

> **Research from first principles. Engineer for the real world.**

I studied applied mathematics and chemical engineering. When a model predicts a limit, I want to know whether that limit comes from the system or from an assumption I made. I bring that same question to software.

I work primarily in **C/C++**, **JavaScript**, and **Go**. I also use PHP, Python, and Rust.

## Which limits belong to the language?

I’m building a publishing system in native C++ to explore how much of the complexity of web development comes from the language itself and how much comes from the tools around it.

Can an editor compare two versions of an article and restore an earlier draft as easily as they can in WordPress?

Now suppose a developer wants to compare those same versions from the command line. Can they reuse the comparison code without installing the entire web framework?

I build frameworks with **zero third-party dependencies**. I take on that constraint so developers can choose what belongs in their own applications.

## Could another team carry it forward without me?

Give them the source code, the data, and the documentation. Ask them to change how revisions are stored, rebuild the application, and run it on infrastructure they choose.

**If they still need me, what did I leave out?**

<details>
<summary><strong>Behind the banner · Can you tell these two waves apart?</strong></summary>

The amber wave completes one cycle per second. The turquoise wave completes nine. Both pass through all eight white dots.

Run this in Node.js or a browser console. It compares one second of readings, allowing for rounding.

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

At eight samples per second, the faster wave completes exactly one extra cycle between readings. The samples match. This is **aliasing**. At twenty samples per second, the two signals are easy to distinguish.

</details>

---

I speak English, French, Spanish, and Krahn. My Portuguese is conversational.

[**Ericson Weah Dev**](https://ericsonweah.dev/) · [Get in touch](https://ericsonweah.dev/contact)
