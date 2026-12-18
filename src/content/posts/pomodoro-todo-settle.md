---
title: 一个勾选动作背后的 420 毫秒
description: 10 月 17 日晚上，我给待办加了两段勾选动画。第二天下午，我发现勾了之后框里什么也没变——最后查出来的原因，和动画本身一点关系都没有。
date: 2026-12-15
tags: ["Flutter", "踩坑", "动效"]
draft: false
---

2026 年 10 月 17 日晚上八点一刻，我在待办页提交了「圆形扩散 + 勾线生长」两段勾选动效：点一下复选框，圆形从中心填满，随后勾线描出来。地点还是那台 Linux 桌面电脑，本来我以为这只是加个动画的小活。

第二天下午三点，我打开应用自己动手勾了一条待办，发现框里什么都没有变化。列表里它确实被标成了已完成，但复选框还是空的，一点动画都没有。

## 查了一圈，问题不在动画里

我先去看 `AnimatedCheck` 自己，控制器、`Tween`、触发条件都读了一遍，没看出毛病。又怀疑是不是两段动画串行的时间没接上。都不对。

真正的原因在列表的复用方式：Flutter 的 `SliverList` 在数据重排后，是按 **index** 匹配元素的。第 0 个位置还是第 0 个元素，只是里面装的从待办 A 换成了待办 B。而动画控制器是 `State` 里的字段，跟着 `State` 走。你点的那一行开始播动画时，那个 `State` 已经配给了别人；被点中的条目拿到一个刚出生的 `State`，从头开始，当然看不到形变。

之前我把 `ValueKey` 挂在 `TodoTile` 里的 `Dismissible` 上。它能帮 `Dismissible` 自己在滑动删除时被对上号，却管不了外层：对 `SliverList` 来说，按 index 匹配到的还是同一个 `TodoTile` 元素。把 key 提到 `TodoTile` 自身，列表才会按条目 id 认人，动画也就跟着该跟的条目走。

修的时候还顺出一个初始化问题：`AnimatedCheck` 的控制器从 0 起步，只在 `didUpdateWidget` 里 `forward()`，于是列表刚加载时**本来就已完成**的条目会画成一个空框，永远不会动。初始值就是完成状态时，控制器应该直接是 1.0。

## 重排比动画快

动画能播了以后，又冒出第二个问题：`TodoStore.toggle()` 一被调用，列表立刻重排，已完成条目排到最后，被点的那一行当帧就跳走了。复选框的动画要 340ms，位移和形变挤在同一个窗口里，看起来还是「点一下，东西没了」。

修法是把数据状态和视觉节奏拆开。勾选时由 `TodoSettleTracker` 记下这个 id，让条目**在原位多留 420ms**，等填满和勾线播完，再通知列表真正重排：

```dart
class TodoSettleTracker {
  TodoSettleTracker({
    required this.onChanged,
    this.delay = const Duration(milliseconds: 420),
  });

  final Map<String, Timer> _timers = {};

  void markDone(String id) {
    _timers.remove(id)?.cancel();
    _timers[id] = Timer(delay, () {
      _timers.remove(id);
      onChanged();
    });
  }
}
```

如果这 420ms 里用户反悔取消了勾选，就 `clear(id)` 撤掉定时器；否则会出现「已经勾回来了，过一会儿它还是被挪走」。这个类不碰 UI，也不碰 store，只回答一件事：哪些 id 还在 settle 中。`partitionTodoSections` 是个纯函数，把它们按 pending、settling、done 分成三组，单元测试很好写。

同一段午后修的东西里还有一条：已完成的待办不要只弱化成灰，色条和优先级标签都留着，免得勾选之后就看不出它的优先级了。

## 它们到 12 月才彻底收尾

后来的事是 12 月 17 日：宽屏上已完成的卡片（待办网格和计时侧栏）统一进入「退休」状态——保留 30 天，按 `completedAt ?? createdAt` 算；到期后不再是卡片，只收成一条暗淡的标签，内边距更紧、不显示描述、50% 不透明度，点一下还能恢复或查看详情。窄屏不折叠，存储的数据也不动。这是显示层的收敛，30 天前的东西一条都没删，`TodoItem` 为此多了 `completedAt` 字段。

## 回头看

两天里修的几处，说到底是同一件事：列表里的**行**只是布局的槽位，不是身份。任何要跟条目绑定的东西——`ValueKey`、`AnimationController`、初始状态——都不能认槽位。另外，数据该等的时候就让数据多等 420ms，别让动画去追数据。

参考截图这个环节也有一点心得。`flutter_tester` 光栅化出来的阴影不带模糊，`elevation > 0` 的卡片会显示硬边黑框，所以那套图只用来核对布局、间距、颜色和排版；它**刻意没有**写成 `matchesGoldenFile` 断言，不同机器渲染结果不同，当门禁只会在升级 Flutter 时成天误报。
