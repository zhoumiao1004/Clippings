
刚学 Go 的 goroutine 和 channel，我最建议的练习方式是：不要一上来就写复杂的并发程序，而是用小实验观察执行顺序、数据竞争、阻塞和协作，逐步建立对并发的直觉。

很多人学并发时，会写 `go func()` ，会用 `chan` 传数据，但一旦遇到程序卡住、输出顺序不固定、多个 goroutine 修改同一个变量，就不知道问题出在哪里。

真正理解并发，不是记住几个语法，而是知道：什么时候代码会并行执行，什么时候会等待，数据如何安全地共享，以及程序为什么可能永远无法结束。

### 一、先做 5 个小实验，理解 goroutine 的执行方式

### 实验 1：为什么加了 go，函数却没有执行完？

先写一个普通函数：
```go
package main

import (
    "fmt"
    "time"
)

func work() {
    for i := 1; i <= 5; i++ {
        fmt.Println("work:", i)
        time.Sleep(100 * time.Millisecond)
    }
}

func main() {
    work()
    fmt.Println("main end")
}
```

运行后，再把 `work()` 改成 `go work()` 。
```go
func main() {
    go work()
    fmt.Println("main end")
}
```

观察输出。

你会发现，主 goroutine 可能在 `work` 打印完之前就结束了，导致部分输出没有出现。

原因是： `go work()` 只是启动一个新的 goroutine，不会等待它执行完毕。 当 `main` 函数返回时，整个 Go 程序就会退出，不会自动等待其他 goroutine。

接着思考：如果想让主 goroutine 等待任务完成，应该怎么做？

先尝试使用 `time.Sleep` ，然后再改用 `sync.WaitGroup` 。你会理解，延迟一段时间并不等于可靠地等待任务完成。

### 实验 2：为什么输出顺序每次都不一样？
```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var wg sync.WaitGroup

    for i := 1; i <= 5; i++ {
        wg.Add(1)

        go func(n int) {
            defer wg.Done()
            fmt.Println(n)
        }(i)
    }

    wg.Wait()
}
```

多运行几次，观察输出顺序。

有时是 `1 2 3 4 5` ，有时可能是 `3 1 5 2 4` 。

这里需要理解两个概念：

- 并发：多个任务在一段时间内交替推进。
- 并行：多个任务在同一时刻真正执行，通常需要多个 CPU 核心。

goroutine 的调度顺序并不保证与启动顺序一致。即使代码中先启动了第一个 goroutine，也不代表它一定先打印。

练习时，不要试图通过增加 `Sleep` 来固定顺序，而应该思考：如果业务确实要求按顺序处理，应该设计怎样的同步机制？

### 实验 3：多个 goroutine 修改同一个变量会怎样？
```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var counter int
    var wg sync.WaitGroup

    for i := 0; i < 1000; i++ {
        wg.Add(1)

        go func() {
            defer wg.Done()
            counter++
        }()
    }

    wg.Wait()
    fmt.Println(counter)
}
```

你可能以为结果一定是 `1000` ，但实际上结果可能小于 `1000` 。

因为 `counter++` 不是一个不可分割的操作。多个 goroutine 可能同时读取旧值，再分别写入新值，导致部分更新丢失。

这就是数据竞争相关问题。

接着做两个改进版本：

1. 使用 `sync.Mutex` ，让修改变量的操作互斥执行。
2. 使用 `sync/atomic` 中适合该类型的原子操作。

最后运行：
```bash
go run -race main.go
```

`-race` 会启用 Go 的数据竞争检测器。它可以帮助发现实际执行过程中触发的数据竞争，但没有报告问题，并不代表所有可能的执行路径都绝对安全。

这个实验很重要，因为它能让你明白：开了 goroutine 不等于线程安全，等待所有任务结束也不等于数据安全。

### 二、用 channel 理解 goroutine 之间如何协作

channel 是 Go 并发编程的重要工具。与其死记语法，不如重点理解发送、接收和阻塞之间的关系。

### 实验 4：为什么无缓冲 channel 会阻塞？

先运行：
```go
package main

func main() {
    ch := make(chan int)
    ch <- 1
}
```

程序会发生什么？

它会因为所有 goroutine 都阻塞而触发 `deadlock` ，并出现运行时错误。

原因是：无缓冲 channel 的发送操作需要与接收操作配合。当前程序只有发送，没有接收，因此发送方无法继续执行。

改成下面这样：
```go
package main

import "fmt"

func main() {
    ch := make(chan int)

    go func() {
        ch <- 100
    }()

    value := <-ch
    fmt.Println(value)
}
```

程序就可以正常执行。

接下来依次做这些实验：

- 把接收操作删除，观察程序是否发生死锁。
- 把无缓冲 channel 改成 `make(chan int, 1)` 。
- 将缓冲区容量改成 `2` ，连续发送多个值。
- 尝试发送超过缓冲区容量的数据，但不接收，观察阻塞发生的位置。

你会逐渐发现，channel 不只是传递数据的容器，它还是一种同步机制。

对于无缓冲 channel，发送和接收需要彼此配合；对于带缓冲的 channel，发送方可以在缓冲区未满时先行发送，但缓冲区满了之后，发送仍然会阻塞。

### 实验 5：为什么有时候需要关闭 channel？

看这个例子：
```go
package main

import "fmt"

func main() {
    ch := make(chan int, 3)

    ch <- 10
    ch <- 20
    ch <- 30

    close(ch)

    for value := range ch {
        fmt.Println(value)
    }
}
```

程序会依次输出三个值，然后结束循环。

这里需要记住：

- `close(ch)` 表示发送方不会再向这个 channel 发送新数据。
- 接收方仍然可以读取已经进入缓冲区的数据。
- channel 关闭并不意味着其中的数据会立即消失。
- 对已经关闭的 channel 再发送数据会导致 panic。
- 从已经关闭且没有剩余数据的 channel 接收，会立即得到元素类型的零值；使用双返回值形式可以判断数据是否有效。

例如：
```go
value, ok := <-ch
if !ok {
    fmt.Println("channel 已关闭")
}
```

再做一个练习：把 `close(ch)` 删除，观察 `range ch` 为什么无法自然结束。

这里涉及一个特别容易出错的知识点：谁负责关闭 channel？

一般来说，由能够确定不会再发送数据的一方负责关闭。接收方不应该随意关闭仍由其他 goroutine 发送数据的 channel。

### 三、把零散知识组合起来：写一个 worker pool

如果前面的实验都理解了，就可以开始写一个稍微接近真实开发的程序了。

[Worker Pool](https://zhida.zhihu.com/search?content_id=800585326&content_type=Answer&match_order=1&q=Worker+Pool&zhida_source=entity) （工作池）是非常适合初学者的并发练习，因为它会同时用到 goroutine、channel 和 `sync.WaitGroup` 。

目标是：

- 有 3 个 worker。
- 总共处理 10 个任务。
- 任务通过 channel 分发。
- 每个 worker 完成任务后打印结果。
- 所有任务结束后，主程序才能退出。

完整代码如下：
```go
package main

import (
    "fmt"
    "sync"
)

type Job struct {
    ID int
}

func worker(id int, jobs <-chan Job, wg *sync.WaitGroup) {
    defer wg.Done()

    for job := range jobs {
        fmt.Printf("worker %d processing job %d\n", id, job.ID)
    }
}

func main() {
    const workerCount = 3
    const jobCount = 10

    jobs := make(chan Job)
    var wg sync.WaitGroup

    for i := 1; i <= workerCount; i++ {
        wg.Add(1)
        go worker(i, jobs, &wg)
    }

    for i := 1; i <= jobCount; i++ {
        jobs <- Job{ID: i}
    }

    close(jobs)
    wg.Wait()

    fmt.Println("all jobs completed")
}
```

这个程序里有几个值得仔细观察的地方。

第一，为什么任务不会固定分配给某个 worker？

多个 worker 都在接收同一个 channel。某个 worker 接收到任务后，会继续处理下一个任务。具体由哪个 worker 处理哪个任务，取决于实际调度和接收时机。

第二，为什么要关闭 `jobs` ？

因为 worker 使用 `range jobs` 持续接收任务。任务发送完毕后，关闭 channel 可以通知 worker 不会再有新任务，让它们退出循环。

第三，为什么关闭 channel 后还要 `wg.Wait()` ？

关闭 channel 只是通知 worker 不再有新任务，不代表 worker 已经完成剩余任务。 `wg.Wait()` 才负责等待所有 worker 退出。

第四，为什么这个版本不会发生死锁？

因为 worker 已经启动，能够接收任务；主 goroutine 发送完全部任务后关闭 channel，worker 消费完任务后退出，最终 `wg.Wait()` 正常返回。

再做三个改进练习：

1. 将 worker 数量改为 1、3、10，观察任务分配情况。
2. 给每个任务增加计算过程，观察不同 worker 的执行顺序。
3. 给任务增加结果 channel，让 worker 不仅处理任务，还能返回计算结果。

当你能够自己完成第三个练习，就已经开始从语法学习进入并发程序设计了。

### 四、真正理解并发，必须练习这些容易出错的情况

建议专门写几个有问题的程序，再亲自修复它们。

| 练习主题 | 故意制造的问题 | 需要理解的知识 |
| --- | --- | --- |
| goroutine 生命周期 | 主函数提前返回 | 如何等待任务完成 |
| 数据竞争 | 多个 goroutine 修改共享变量 | Mutex、原子操作、race detector |
| channel 阻塞 | 发送或接收没有对应方 | 阻塞条件与死锁 |
| channel 关闭 | 关闭后继续发送 | 发送方职责与关闭时机 |
| goroutine 泄漏 | goroutine 永远等不到数据 | 退出条件与取消机制 |
| select | 多个 channel 同时等待 | 多路通信与超时处理 |
| context | 无法及时停止任务 | 超时、取消与任务生命周期 |

其中，我特别建议你练习 goroutine 泄漏。

例如，一个 goroutine 永远阻塞在 `<-ch` 上，而程序中再也没有任何地方会向 `ch` 发送数据。即使其他任务全部结束，这个 goroutine 也不会自动消失。

解决这类问题，往往需要合理设计退出信号、关闭 channel，或者使用 `context.Context` 取消任务。

并发编程不只是让任务启动起来，还要保证任务能够在合适的时候退出。

### 五、给自己安排一个 7 天练习计划

每天不需要写很多代码，但一定要自己运行、修改和观察。

### 第 1 天

goroutine 基础

练习启动多个 goroutine，观察输出顺序，理解 `main` 返回与任务结束之间的关系。

### 第 2 天

WaitGroup 和 Mutex

实现并发计数器，先观察数据竞争，再分别用互斥锁和原子操作修复。

### 第 3 天

channel 基础

练习无缓冲、有缓冲的 channel，观察发送、接收和阻塞的区别。

### 第 4 天

select 和超时

用 `select` 同时等待多个 channel，并使用 `time.After` 实现简单的超时处理。

### 第 5 天

Worker Pool

实现固定数量的 worker 并发处理一批任务，并统计所有任务的处理结果。

### 第 6 天

超时、取消和泄漏

使用 `context.WithCancel` 让任务可以主动停止，并检查是否存在无法退出的 goroutine。

### 第 7 天

独立完成一个小项目

写一个并发 URL 检查器或批量文件处理程序，包含任务分发、错误处理、超时控制和结果汇总。

### 六、怎么判断自己是真的理解了？

不要只看程序能不能运行。可以用下面这些问题检验自己：

- 不运行代码，你能否判断哪些操作可能阻塞？
- 为什么 `wg.Wait()` 能等待任务结束，却不能自动解决数据竞争？
- 无缓冲 channel 和带缓冲 channel 的主要区别是什么？
- 如果一个 worker 发生错误，其他 worker 应该继续运行还是停止？
- 如果任务数量远大于 worker 数量，怎样避免一次性创建大量 goroutine？
- 如果主任务超时，怎样让所有子任务停止？
- 怎样确认一个程序是否存在数据竞争？

如果这些问题还不能清楚回答，就继续做小实验，而不是急着学习更复杂的并发框架。

还有一个非常实用的习惯：每次写并发代码时，先画出简单的执行关系图，标记哪些 goroutine 负责发送、哪些负责接收、谁负责关闭 channel，以及谁负责等待任务结束。很多死锁问题，在画图阶段就能发现。

最后记住一个核心原则：学习 Go 并发，最有效的方式不是多背几个 API，而是不断制造可控的问题，再通过运行结果、代码分析和 `go run -race` 找到原因。 当你能解释程序为什么阻塞、为什么发生竞争、为什么能够退出时，才算真正开始理解 goroutine 和 channel。
