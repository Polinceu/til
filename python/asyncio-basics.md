# Python：asyncio，单线程里等很多个 IO

```python
import asyncio

async def fetch(name, delay):
    print(f"{name} 开始")
    await asyncio.sleep(delay)  # 模拟网络等待，不阻塞其他任务
    print(f"{name} 完成")
    return name

async def main():
    # 三个任务并发跑，总耗时约等于最慢的那个
    results = await asyncio.gather(
        fetch("A", 1), fetch("B", 2), fetch("C", 1)
    )
    print(results)  # ['A', 'B', 'C']

asyncio.run(main())
```

- `async def` 定义协程，调用它只是创建协程对象，要 `await` 或交给事件循环才会执行。
- `await` 的地方是让出控制权的点；协程里写阻塞调用（如 `time.sleep`、同步 requests）会卡住整个事件循环。
- asyncio 适合 IO 密集（大量网络请求），CPU 密集还是得靠多进程。
