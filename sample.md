# How much time does a cache save?

We measured 100 calls to `get_asset()`. **90 requests hit the cache**. The other 10 fetched the file from the origin.

| Request path | Calls | Time per call |
| :--- | ---: | ---: |
| Cache hit · 命中 | 90 | 2 ms |
| Cache miss · 回源 | 10 | 120 ms |

## Average latency

Weight each response time by its request count to find the mean latency $\bar{t}$.

$$
\bar{t} = \frac{90 \times 2 + 10 \times 120}{100} = 13.8\,\mathrm{ms}
$$

> One more cache hit per 100 requests saves 118 ms in total and cuts the mean by 1.18 ms.

## Check the result in Python

```python
def mean_latency(hits, total):
    misses = total - hits
    return (hits * 2 + misses * 120) / total

print(f"{mean_latency(90, 100):.2f} ms")  # 13.80 ms
print(f"{mean_latency(91, 100):.2f} ms")  # 12.62 ms
```
