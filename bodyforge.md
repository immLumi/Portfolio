[← 作品集](./README.md)　 /　 01　健康管理

# BodyForge · 智能身材管理平台

[观看产品演示 · 5 分 09 秒](https://www.bilibili.com/video/BV14x1Zz6E7V/)　·　[每日打卡](#每日打卡)　·　[数据回顾](#数据回顾)　·　[社区交流](#社区交流)　·　[AI 健康助手](#健康助手)

## 午休只剩十分钟，你会把餐盘里的十样食物逐个录进去吗？

给午餐拍张照很容易。要把它记进饮食日记，就得搜菜名、估份量、填克数。食堂一份套餐里有好几种配菜，等到晚上想补记，连吃了多少都记不清了。

还有个麻烦往往到周末才出现。跑步记在运动软件里，午饭照片留在相册里，体重秤上又多了一个数字。想弄清楚这一周到底坚持了什么，还得把几处记录按日期拼起来。

## 已经有 Keep 和薄荷健康，为什么还做 BodyForge？

跟着 Keep 训练、用薄荷健康管理饮食，都是现成的选择。开发 BodyForge 时，我关注的是经常在食堂就餐、刚开始管理体重的人。他们想先把一周的吃、动、睡记清楚，看看自己能坚持什么。为此，我把设计重点放在两个地方。

**第一，少填几次。** 一张餐盘照片可以识别多种食物，列出各自的份量和热量估算。勾选同步保存，这次识别就成了一条饮食记录。拍完照不必再把结果逐项抄进打卡表。

**第二，记下来的东西要能一起看。** 例如，周末发现体重没变，先翻日历，才发现这周只记了两顿午饭。此时更有用的决定可能是下周先补齐午餐记录，等信息充分了再考虑是否调整饮食。

## 平台首页

首页把六项功能放在一起。按一周的使用顺序看，每一项都有具体用途。

| 什么时候打开 | 想解决的问题 | 用到的功能 |
| --- | --- | --- |
| 午餐后 | 怎样把一盘菜记下来，省去逐项输入？ | 拍照识别热量、每日打卡 |
| 一天结束时 | 今天还有什么没记？明天怎么安排？ | 每日打卡、提醒与推荐 |
| 周末回顾 | 哪几天有记录？体重离目标还有多远？ | 数据统计 |
| 想找人一起坚持时 | 谁愿意一起练？食堂里有哪些健康搭配？ | 社区互动 |
| 准备下周计划时 | 结合我的身体情况和目标，怎么安排饮食和运动？ | AI 健康助手 |

[![平台首页 · 常用功能与 AI 服务](assets/bodyforge/original/home.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/home.png)

*平台首页 · 常用功能与 AI 服务*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/home.png)

## 先定目标，再决定每天记什么

个人中心把身高、当前体重、目标体重和 BMI 放在一起。截图中的演示账号当前体重为 64 千克，目标为 60 千克。两者相差 4 千克。要了解这段时间发生了什么，还需要回看每天的记录。

这里也能编辑个人资料、查看近期发布的帖子。下文用不同演示账号展示功能，各页数据分别解读。

[![个人中心 · 身体指标、目标体重与近期发帖](assets/bodyforge/original/profile.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/profile.png)

*个人中心 · 身体指标、目标体重与近期发帖*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/profile.png)

## 每日打卡

### 饮食记录可以从照片开始

一份套餐里有米饭、肉和几种配菜，逐项搜索还要估算份量。上传照片后，用户可以选择是否将识别结果同步保存为饮食打卡。只想了解热量时，取消勾选即可。

[![食物识别 · 上传照片与同步保存选项](assets/bodyforge/original/input.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/input.png)

*食物识别 · 上传照片与同步保存选项*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/input.png)

这份套餐的估算值是 690 千卡。明细里，白米饭约 150 克，约占 240 千卡。如果只吃了半份米饭，按同一份估算，实际摄入就可能少约 120 千卡。分项展示让用户知道总数是怎么算出来的，也能发现照片和实际进食量之间的差别。

[![识别结果 · 食物种类、估计份量和热量明细](assets/bodyforge/original/meal.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/meal.png)

*识别结果 · 食物种类、估计份量和热量明细*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/meal.png)

### 晚上回看，今天还有哪项没记？

打卡页把运动、饮食和睡眠分开。每张卡片都显示当天状态、连续天数和累计天数。图中运动和睡眠已经记录，饮食一栏仍待打卡。用户可以补上遗漏的记录，也可以在下方查看今天已经填写的内容。

[![打卡概览 · 三类记录与今日明细](assets/bodyforge/original/tasks.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/tasks.png)

*打卡概览 · 三类记录与今日明细*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/tasks.png)

连续天数能告诉用户坚持了多久，日历则能看出中断发生在哪一天。比如想知道上周末是否记录过运动，可以直接找到周六和周日，对照日期下方的图标查看。

[![打卡日历 · 按月查看运动、饮食和睡眠记录](assets/bodyforge/original/calendar.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/calendar.png)

*打卡日历 · 按月查看运动、饮食和睡眠记录*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/calendar.png)

## 数据回顾

### 这周记录得怎么样？

统计页将体重、BMI、连续打卡天数和热量放在顶部。下方的两张图分别展示各类打卡的占比，以及发帖、评论和点赞等社区活动。图里运动和睡眠各占一半，表示两类记录次数相同，不能据此推断两项活动花费的时间相同。

[![统计概览 · 身体指标、打卡分布与社区互动](assets/bodyforge/original/stats.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/stats.png)

*统计概览 · 身体指标、打卡分布与社区互动*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/stats.png)

### 体重离目标还有多远？

继续往下看，可以对照本周和本月的打卡进度、体重记录与 BMI 参考区间。图中只有一条体重记录，适合作为起点。等积累了多次测量，再结合相近条件下的记录看变化，能减少单日波动对判断的影响。

[![统计详情 · 阶段进度、BMI 参考与体重记录](assets/bodyforge/original/review.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/review.png)

*统计详情 · 阶段进度、BMI 参考与体重记录*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/review.png)

## 社区交流

### 一个人打卡容易乏味，找个伴一起坚持

一个人连续跑了几天，某天犯懒，很容易就停了。换个做法，周一在社区发帖约好“这周一起跑三次”，每次跑完在评论里报个到。到了周五，还有人问一句“今晚要不要一起跑？” 这种相互提醒，也给下一次出门多了个理由。

[![社区首页 · 搜索、热门话题和帖子列表](assets/bodyforge/original/community.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/community.png)

*社区首页 · 搜索、热门话题和帖子列表*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/community.png)

一起吃得健康也可以从分享一顿饭开始。开头那份套餐又出现在社区里，这次作者推荐了三食堂的窗口。其他同学可以在评论里问哪道菜油少、怎样搭配更合口味，也可以晒出自己的选择。**打卡记录了自己做过什么，社区让大家有机会互相监督、交流经验。**

[![帖子详情 · 图文分享、点赞与评论](assets/bodyforge/original/share.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/share.png)

*帖子详情 · 图文分享、点赞与评论*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/share.png)

## 健康助手

### 同一份健身计划，适合我吗？

看到同伴的训练安排，最自然的问题是“我能跟着练吗？” **BodyForge 的 AI 助手可以直接参考个人中心已有的身高、体重、BMI 和目标体重，给出个性化回答，帮助用户制定饮食和运动计划。** 相比从空白对话开始，用户省去了重复介绍身体情况的步骤，只需补充这次的具体需求。

[![健康助手 · 快捷提问和个人资料](assets/bodyforge/original/assistant.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/assistant.png)

*健康助手 · 快捷提问和个人资料*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/assistant.png)

例如，用户可以这样问。

> 下周一、三、五晚上各有半小时，平时在食堂吃饭。按我现在的身体情况和目标，帮我安排一周的运动和饮食，周三如果下雨就改成室内训练。

个人资料提供身体状况和目标，用户补充时间、场地和饮食条件。两者结合，助手就能把建议细化到哪天练、练多久、食堂里怎么搭配。计划也可以在对话中继续调整。

下面的实际对话展示了个人资料如何影响回答。演示账号的体重偏低，助手在给出运动建议前，先结合身高、体重和 BMI 提醒用户关注这一情况。上面的周计划是提问示例。涉及身体异常或训练风险时，应向专业人士确认。

[![对话示例 · 结合身体指标回答运动问题](assets/bodyforge/original/response.png)](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/response.png)

*对话示例 · 结合身体指标回答运动问题*　[查看原图](https://raw.githubusercontent.com/immLumi/Portfolio/main/assets/bodyforge/original/response.png)

## 拍照省了多少事？把功能放在一起有用吗？

用同一份午餐，可以检验拍照识别是否省事。给用户一周的记录，才能检验六项功能放在一起有没有价值。我会分两步验证。

| 设计选择 | 怎么验证 | 看哪些结果 |
| --- | --- | --- |
| 拍照后直接保存 | 请用户分别用逐项录入和拍照识别记录同一份套餐，交替安排操作顺序 | 从开始到保存的时间、漏记的食物数量、需要纠正的份量 |
| 在一个平台回顾一周 | 给出两组难度相近的周记录，分别用分散的记录和 BodyForge 完成同一任务，找出漏记日期并提出一项下周计划 | 完成用时、漏记日期判断准确率、是否把没记录误当成没吃或没运动 |

如果用户能更快记完午饭，却仍然看不出一周里缺了哪些记录，下一版就优先在周报中标明记录覆盖了几天。以上是验证计划，实际效果还需要用户测试。

[下一个项目 · D-MCBA 社交路径智能查找系统 →](./graph.md)
