---
title: 面板分割及拖拽
---


## 拖拽防抖策略

#### 拖拽过程中 mousemove 事件会频繁触发（可能每毫秒多次），这会导致：
- 性能问题：频繁更新 DOM 和触发重新渲染
- 卡顿现象：大量的计算和更新可能造成界面卡顿
- 不必要的计算：很多中间值其实不需要立即处理

#### 解决方案：
- 添加了 debounce 函数：
通用的防抖实现，支持 TypeScript 类型
可以复用于其他需要防抖的场景
- 创建了 debouncedUpdatePanelSize 函数：
16ms 的防抖延迟（约等于 60fps）
只在用户停止快速移动鼠标后才更新面板尺寸
- 简化了 moveResize 函数：
移除了大量的 console.log（减少性能开销）
保持计算逻辑但延迟执行更新操作

### 防抖的好处：
- 性能提升：减少频繁的 DOM 更新和重新渲染
- 更流畅：避免因为过度更新导致的卡顿
- 省资源：减少不必要的计算和内存使用
- 体验更好：拖拽时响应更加平滑
### 为什么选择 16ms？
- 16ms ≈ 1000ms/60fps，这是浏览器的刷新频率
- 既保证了流畅的视觉体验，又避免了过度频繁的更新
- 对于拖拽操作来说，这个延迟几乎感觉不到



#### 单纯的防抖会导致拖拽时没有实时反馈，感觉卡顿。我们需要一个节流 + 防抖的组合函数：
- 节流：确保拖拽过程中有实时的视觉反馈
- 防抖：确保停止拖拽后有最终的精确更新


现在实现了节流 + 防抖组合优化
新的 throttleDebounce 函数工作原理：
1. 节流部分（实时反馈）
16ms 节流间隔：每 16ms 最多执行一次，确保 60fps 的流畅视觉反馈
立即执行：距离上次执行超过 16ms 时立即更新，提供实时响应
2. 防抖部分（最终精确)
100ms 防抖延迟：用户停止拖拽后 100ms 执行最终更新
确保精确：保证最后一次计算结果被正确应用


``` 
// 节流 + 防抖组合函数
const throttleDebounce = <T extends (...args: any[]) => void>(
    func: T, 
    throttleWait: number, 
    debounceWait: number
): T => {
    // const throttleTimeout: NodeJS.Timeout | null = null
    let debounceTimeout: NodeJS.Timeout | null = null
    let lastExecTime = 0
    
    return ((...args: any[]) => {
        const now = Date.now()
        
        // 清除之前的防抖定时器
        if (debounceTimeout) {
            clearTimeout(debounceTimeout)
        }
        
        // 节流：如果距离上次执行超过节流时间，立即执行
        if (now - lastExecTime >= throttleWait) {
            func(...args)
            lastExecTime = now
        }
        
        // 防抖：延迟执行最后一次调用
        debounceTimeout = setTimeout(() => {
            func(...args)
            lastExecTime = Date.now()
        }, debounceWait)
    }) as T
}
``` 

#### 组合效果

用户拖拽过程中：
第0ms   → 立即执行（节流）
第5ms   → 跳过（未到16ms）
第16ms  → 立即执行（节流）
第20ms  → 跳过（未到32ms）
第32ms  → 立即执行（节流）
...
停止拖拽后：
第100ms → 最终执行（防抖）


### 优势：
✅ 流畅的实时反馈：拖拽时每 16ms 更新一次，视觉流畅
✅ 性能优化：避免过度频繁的更新
✅ 精确的最终结果：确保停止拖拽后有准确的最终位置
✅ 无卡顿感：用户感受到连续的视觉反馈
现在拖拽分割面板应该既流畅又精确了！
