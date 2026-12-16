<img src="./assets/ridge.svg" width="100%" alt="Hei Zhao · Independent AI researcher working on GPU computing and LLM inference">

I study how much useful work a GPU can do for a given budget. **When does a faster GPU actually make inference cheaper?**

### [TokenPerDollar ↗](https://github.com/risingcw/TokenPerDollar)

A streaming benchmark for comparing Qwen inference across GPU hosts. It records the time to first visible text, counts output tokens, and turns the hourly rental rate into a cost per million tokens.

| A question I’m testing | What I measure |
| :--- | :--- |
| How long does a user wait for the first words? | Median time to first token |
| Can an RTX 5090 justify its premium over a 4090? | Output tokens per dollar |
| How consistent are hosts with the same GPU? | Throughput variation across runs |

[Benchmark code](https://github.com/risingcw/TokenPerDollar/blob/main/bench.py) · [Test suite](https://github.com/risingcw/TokenPerDollar/blob/main/test_bench.py) · [Run the experiment](https://github.com/risingcw/TokenPerDollar#nosana-experiment)

---

**Working with**　`Python`　`vLLM`　`Docker`　`Qwen`　·　[Discuss a benchmark ↗](https://github.com/risingcw/TokenPerDollar/issues)
