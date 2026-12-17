# 缓存能省下多少时间？

我们记录了 `get_asset()` 的 100 次调用。**90 次命中缓存**，其余 10 次需要到源站读取文件。

| 请求路径 | 调用次数 | 每次耗时 |
| :--- | ---: | ---: |
| 缓存命中 · Hit | 90 | 2 ms |
| 回源读取 · Miss | 10 | 120 ms |

## 平均耗时

按调用次数加权，就能算出每次请求的平均耗时 $\bar{t}$。

$$
\bar{t} = \frac{90 \times 2 + 10 \times 120}{100} = 13.8\,\mathrm{ms}
$$

> 每 100 次调用中多命中一次缓存，总等待时间就能减少 118 ms，平均每次少等 1.18 ms。

## 用 Python 验证

```python
def mean_latency(hits, total):
    misses = total - hits
    return (hits * 2 + misses * 120) / total

print(f"{mean_latency(90, 100):.2f} ms")  # 13.80 ms
print(f"{mean_latency(91, 100):.2f} ms")  # 12.62 ms
```
