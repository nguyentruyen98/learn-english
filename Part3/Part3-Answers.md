# Part 3: Bài mẫu cho các đề chưa luyện

> Hai đề đã luyện (giúp teammate, tight deadline) nằm ở `Part3-revised.md`. File này có bài mẫu cho **11 đề còn lại** trong mục 3.1 của `Part3-Notes.md`.
> Mỗi bài theo khung **S-P-A-R-R**, khoảng 200–230 từ (1 phút 30 đến 1 phút 50).
> **Chi tiết trong `[ngoặc vuông]` là mình tự đặt.** Hãy thay bằng chuyện thật của bạn trước khi luyện. Học khung và cụm từ, **không học thuộc cả bài** (Lesson 05: *"Do not deliver memorized answers"*).
> Các cấu trúc ngữ pháp nên khoe được **in đậm** trong bài.

## MỤC LỤC
| # | Đề | Chuyện dùng | Nguồn |
|---|---|---|---|
| 1 | Describe a time you solved a difficult problem at work. | Bug múi giờ | Lesson 03, 05 (mock test) |
| 2 | Describe a time you had to fix something at work. | Lỗi đăng nhập trên Safari | Lesson 03 |
| 3 | Describe a time there was a miscommunication or misunderstanding at work. | Client muốn PDF, team làm CSV | Lesson 03 |
| 4 | Describe a time you had to learn a new tool, process, or skill quickly. | Học Vue trong 2 tuần | Lesson 03 |
| 5 | Describe a time you had to adapt to a change at work. | PM nghỉ giữa dự án | Lesson 03 |
| 6 | Describe a time you made a mistake at work. | Quên test trên mobile | Đề có thể gặp |
| 7 | Describe a time you disagreed with a colleague. | Tranh luận về phân trang API | Đề có thể gặp |
| 8 | Describe a time you received useful feedback. | Code review của tech lead | Đề có thể gặp |
| 9 | Describe a time you led a task or a small team. | Dẫn 2 junior làm trang báo cáo | Đề có thể gặp |
| 10 | Describe a time you were proud of your work. | Tăng tốc dashboard từ 8 giây xuống 2 giây | Đề có thể gặp |
| 11 | Describe a time you dealt with a difficult client. | Client đổi yêu cầu sau mỗi demo | Đề có thể gặp |

**Mẹo xoay chuyện:** khi thi, bạn không cần đủ 13 chuyện. Có thể dùng một chuyện cho nhiều đề, ví dụ:
- Chuyện 1 cũng dùng được cho đề 2.
- Chuyện 6 cũng dùng được cho đề 8.
- Chuyện 9 cũng dùng được cho đề 10.

Xem thêm mục 3.3 trong `Part3-Notes.md`.

---

## 1. Describe a time you solved a difficult problem at work.
You should say: what the situation was · what the problem was · what you did, the key steps · what the result was · and explain what you learned from it.

```
S  [last spring] · booking system · JP client               ①
P  some users saw wrong booking dates · only in Japan       ②
   couldn't reproduce on my laptop
A  1 asked client for screenshots + times                    ③
   2 changed my laptop timezone → reproduced ✓
   3 found: date converted twice (BE had already converted)
   4 fixed + wrote tests for 3 timezones
R  hotfix next day · no more complaints                      ④
R  learned: reproduce first, don't guess                     ⑤
```

**[Last spring]**, I **was working** on a booking system for a Japanese client. I was responsible for the front-end, especially the calendar and the booking pages.

One day, the client reported that some of their users were seeing the wrong booking dates. **What made it really difficult was that** it only happened to users in Japan, and I **couldn't** reproduce it on my laptop at all.

So, first, I asked the client to send me some screenshots and the exact times when the problem happened. Then I noticed that all the wrong bookings **had been made** late in the evening. That gave me an idea, so I changed my laptop's timezone to Japan time, and finally I **managed to** reproduce the bug. After that, I checked the code step by step, and I found that the date **was being converted** twice. The back-end **had already converted** it to Japan time, and our front-end code converted it again. Once I understood the cause, the fix only took about an hour. I also wrote tests for three different timezones, so the same bug couldn't come back.

In the end, we released a hotfix the next day, and the client **didn't receive** any more complaints.

Looking back, I learned that it's better to reproduce a bug first than to guess the cause. **If I hadn't changed** my timezone, I **would have spent** days reading the code.

**Cấu trúc nên khoe:** Past Perfect (*had been made, had already converted*) · Past Continuous bị động (*was being converted*) · *managed to* · câu điều kiện loại 3 (*If I hadn't…, I would have…*).

---

## 2. Describe a time you had to fix something at work.
You should say: what needed fixing · why it was urgent · how you fixed it · what the result was · and what you learned.

```
S  [3 months ago] · upgraded auth library · client portal    ①
P  login broken on Safari / iPhone · demo in 2 days          ②
A  1 checked error logs · Safari only                         ③
   2 compared versions → new cookie setting
   3 rolled back first (safe) · then fixed config properly
   4 tested on real iPhones w/ QA
R  demo went smoothly · wrote upgrade checklist               ④
R  learned: test on all browsers after upgrades               ⑤
```

**About [three months] ago**, our team upgraded an authentication library in a client portal app. Everything **looked** fine on Chrome, so we merged it.

However, the next morning, our QA team **told** me that users **couldn't** log in on Safari, especially on iPhones. **On top of that**, we **had** a demo with the client in two days, so it was quite urgent.

The first thing I did was check the error logs, and I saw that the problem only happened on Safari. Then I compared the old and new versions of the library, and I **found out** that the new version **had changed** a cookie setting that Safari didn't accept. **Because** the demo was so close, I decided to roll back the upgrade first, so the app would work again. After that, I **took** my time to fix the configuration properly. Finally, I sat down with our QA engineer, and we tested the login flow on [three] real iPhones, not just on a simulator.

In the end, the demo went smoothly, and the client never **noticed** the problem. I also wrote a short checklist for library upgrades, and the team **has used** it ever since.

Looking back, I learned that a small upgrade can break important features. Now, I always test on all main browsers before I merge an upgrade.

**Cấu trúc nên khoe:** *found out that… had changed* (Past Perfect) · mệnh đề quan hệ (*a cookie setting that Safari didn't accept*) · Present Perfect ở câu kết (*has used it ever since*).

---

## 3. Describe a time there was a miscommunication or misunderstanding at work.
You should say: what the situation was · what the misunderstanding was · how you found out · what you did to fix it · and what you learned from it.

```
S  [last year] · admin dashboard · JP client                 ①
P  "export the report" → we built CSV · they wanted PDF      ②
   found out at demo · client disappointed
A  1 apologised · asked for an example of the report         ③
   2 agreed format + deadline · confirmed in writing
   3 built PDF in 3 days · sent preview early
R  client happy · lost 3 days                                ④
R  learned: confirm w/ example / mockup                      ⑤
   since then: ask "can you show me an example?"
```

**[Last year]**, I **was working** on an admin dashboard for a Japanese client. In one sprint, the client asked us to add a feature to "export the monthly report".

We thought **it meant** a CSV file, because that's what most of our clients usually want. So I spent about a week building it. But during the demo, the client looked quite disappointed. It turned out that they **had wanted** a PDF report with charts, because they needed to send it to their managers.

So first, I apologised and asked them to send me an example of the report they **were using** at that time. Then we agreed on the format and the deadline together, and I confirmed everything in writing after the meeting, so there **was** no confusion this time. After that, I built the PDF version in three days. I also sent them a preview halfway through, instead of waiting until the next demo.

In the end, the client was very happy with the final report. However, we **had lost** three days, and I **had to** work a bit late to stay on schedule.

Looking back, I learned that a short sentence in a requirement can mean very different things. Since then, whenever a requirement isn't clear, I **have always** asked for an example or a mockup before I start coding.

**Cấu trúc nên khoe:** *It turned out that they had wanted…* (Past Perfect) · *had to* · Present Perfect ở câu kết · cụm từ hay: *it turned out that, in writing, halfway through*.

---

## 4. Describe a time you had to learn a new tool, process, or skill quickly.
You should say: what you had to learn · why you had to learn it quickly · how you learned it · how well it went · and what helped you most.

```
S  [last year] · moved to new project · Vue (I knew React)   ①
P  2 weeks before first task · nobody free to teach          ②
A  1 official Vue docs · compared w/ React (same concepts)   ③
   2 built small to-do app on weekend
   3 read existing code · asked senior to review 1st PR
R  finished 1st task on time · 2 small review comments       ④
R  what helped: compare w/ what I knew + learn by building  ⑤
```

**[Last year]**, I **was moved** to a new project that **was built** with Vue. The problem was that I **had only worked** with React before, and I **had** just two weeks before my first task. **On top of that**, the other developers were very busy, so nobody **had** time to teach me.

So I **had to** learn it by myself. First, I read the official Vue documentation, and instead of learning everything from zero, I compared each concept with React. For example, I realised that Vue components and React components work in a very similar way, so I could focus on the differences. Then, at the weekend, I **built** a small to-do app, because I learn much faster by building something than by reading. After that, I **spent** a few days reading the existing code of the project to understand its structure. Finally, when I finished my first feature, I asked a senior developer to review my pull request carefully.

In the end, I finished my first task on time, and there **were** only two small comments in the code review. A month later, I **felt** as confident with Vue as I was with React.

Looking back, I think what helped me most was comparing the new tool with something I already knew. Since then, I **haven't been** afraid of new technologies, because I know I can learn them quickly.

**Cấu trúc nên khoe:** bị động (*was moved, was built*) · Past Perfect (*had only worked*) · so sánh (*much faster… than, as confident… as*) · Present Perfect phủ định ở câu kết.

---

## 5. Describe a time you had to adapt to a change at work.
You should say: what the change was · why it was difficult · how you adapted · what the result was · and what you learned about handling change.

```
S  [last year] · our PM left in the middle of project        ①
P  no PM for 1 month · client confused · I'm only a dev     ②
A  1 offered to run daily stand-ups                           ③
   2 weekly update email to client
   3 asked my manager what I could decide · what I couldn't
R  project on track · new PM said handover was easy          ④
R  learned: change = chance to grow · step up               ⑤
```

**[Last year]**, in the middle of a project, our project manager suddenly **left** the company. The company **needed** about a month to find a new one, so during that time, our team **didn't have** a PM at all.

It was quite difficult, because I **had never managed** anything before. I was just a front-end developer, and I'm a bit introverted, so talking to the client every day **wasn't** easy for me. At the same time, the client was getting confused, because nobody **was updating** them regularly.

So I decided to step up. First, I offered to run our daily stand-up meetings, so everyone still knew what the others were doing. Then I started sending the client a short update email every Friday, with what we **had finished** and what we **were planning** for the next week. After that, I asked my manager which decisions I **could make** by myself and which ones I **should send** to him. That made me feel much more confident.

In the end, the project stayed on track, and the new PM told me that the handover was one of the easiest he **had ever had**.

Looking back, I learned that a change can be a chance to grow. That experience also showed me that I'd like to become a tech lead in the future.

**Cấu trúc nên khoe:** Past Perfect (*had never managed, had ever had*) · Past Continuous (*was getting, was updating*) · câu hỏi gián tiếp (*which decisions I could make*) · nối sang mục tiêu cá nhân (tech lead).

---

## 6. Describe a time you made a mistake at work.
You should say: what the mistake was · how you found out · what you did about it · what the result was · and what you learned.

```
S  [6 months ago] · booking app · new filter feature          ①
P  merged w/o testing on mobile · button hidden on iPhone    ②
   client found it · on a Friday evening
A  1 admitted it was my fault · didn't blame QA               ③
   2 fixed CSS in 1 hr · hotfix same night
   3 added mobile check to my PR checklist
R  fixed in 2 hrs · client thanked us for quick response     ④
R  should have tested on mobile · would test before merge   ⑤
```

**About [six months] ago**, I was adding a new filter feature to a booking app. I **had tested** it carefully on my laptop, so I merged it before the weekend.

But on Friday evening, the client messaged us that the "Book now" button **had disappeared** on iPhones. I checked it immediately, and I **realised** that I **hadn't tested** the new layout on mobile at all. The new filter panel was so wide that it **pushed** the button off the screen.

The first thing I did was tell my team lead honestly that it was my mistake. I **didn't want** to blame QA, because it was my responsibility to test my own code. Then I fixed the CSS, which **took** about an hour, and we released a hotfix the same night. After that, I added "test on mobile" to my personal checklist for every pull request.

In the end, the problem **was fixed** within two hours, and surprisingly, the client thanked us for responding so quickly.

Looking back, I **should have tested** it on mobile before merging, especially for a feature that users **see** on every page. If I **faced** the same situation again, I **would** never merge anything on a Friday without checking it on a real phone first.

**Cấu trúc nên khoe:** Past Perfect (*had tested, had disappeared, hadn't tested*) · *so… that* · bị động (*was fixed*) · *should have + V3* và câu điều kiện loại 2 ở phần Reflection.

---

## 7. Describe a time you disagreed with a colleague.
You should say: who it was with · what you disagreed about · how you handled it · what the result was · and what you learned.

```
S  [last year] · report page · BE dev [Huy]                  ①
P  he: return all data in 1 API · me: pagination              ②
   ~10,000 rows → page slow
A  1 didn't argue in chat · asked for a short call            ③
   2 showed numbers: 10k rows = 6s load
   3 listened: pagination = more work for him
   4 compromise: I handle UI, he adds simple page param
R  page < 1s · we work better together now                   ④
R  learned: data > opinions · listen to understand why      ⑤
```

**[Last year]**, I **was working** on a report page with [Huy], a back-end developer in my team. We disagreed about how the API **should return** the data.

He wanted to return all the data in one request, because it was simpler for him. But I knew that some clients **had** around ten thousand rows, so I thought we **needed** pagination. At first, we argued about it in a group chat, and it **was getting** a bit tense.

So I suggested a short call instead. Before the call, I tested the page with ten thousand rows, and it **took** about six seconds to load, so I showed him the numbers instead of just giving my opinion. Then I listened to his side, and I understood that pagination **would mean** a lot of extra work for him that sprint. **After discussing it for a while**, we agreed on a compromise. He added a simple page parameter to the API, and I handled the rest on the front-end.

In the end, the page **loaded** in less than a second, and the client was happy with it. More importantly, Huy and I **have worked** together much better since then.

Looking back, I learned that numbers are more convincing than opinions. I also learned to listen to understand *why* someone disagrees, not just *what* they think.

**Cấu trúc nên khoe:** *should return, would mean* (modal trong quá khứ) · Past Continuous (*was getting*) · *After discussing…* (V-ing sau giới từ) · Present Perfect (*have worked… since then*).

---

## 8. Describe a time you received useful feedback.
You should say: who gave you the feedback · what it was about · how you felt · what you did after that · and how it helped you.

```
S  [my 1st year at CBTW] · code review by tech lead [Long]   ①
P  my components too big (500 lines) · hard to read/test     ②
   felt embarrassed at first
A  1 asked him to show me a good example                      ③
   2 split my component into 5 smaller ones
   3 read about clean code · practised on every PR
R  next reviews: fewer comments · faster to fix bugs         ④
R  feedback = gift · now I give the same advice to juniors   ⑤
```

**During my first year at CBTW**, my tech lead, [Long], **reviewed** one of my pull requests, and he **left** quite a lot of comments.

The main feedback was that my components were too big. One of them **had** almost five hundred lines, so it was hard to read and almost impossible to test. To be honest, I **felt** a bit embarrassed at first, because I **had spent** a lot of time on that feature, and I thought my code was good.

But after a while, I realised he was right. So first, I asked him to show me a good example from another project, so I could understand what he **meant**. Then I split my big component into five smaller ones, and each one only **did** one thing. After that, I read a few articles about clean code, and I tried to apply the same idea in every pull request I made.

As a result, my next code reviews **had** far fewer comments, and later, when we **found** a bug, it **was** much easier to fix, because the code was easier to read.

Looking back, I learned that feedback is a gift, even when it doesn't feel nice at first. Now, whenever I review code for junior developers, I **give** them the same advice that my tech lead **gave** me.

**Cấu trúc nên khoe:** Past Perfect (*had spent*) · *so I could…* · so sánh hơn (*far fewer, much easier*) · *even when* · đối chiếu hiện tại và quá khứ ở câu kết (*give… gave*).

---

## 9. Describe a time you led a task or a small team.
You should say: what the task was · who was in the team · how you organised the work · what the result was · and what you learned about leading.

```
S  [this year] · report page · lead FE · 2 juniors            ①
P  first time leading · 3 weeks · juniors new to project      ②
A  1 split feature into small tasks · by skill level          ③
   2 15-min check-in every morning
   3 reviewed all PRs same day
   4 let them demo their parts to client
R  delivered 2 days early · juniors more confident            ④
R  learned: leader = remove blockers, not do everything     ⑤
```

**Earlier this year**, my manager asked me to lead the front-end of a new reporting feature. It was the first time I **had led** anything, and I **was working** with two junior developers who **had** just **joined** the project.

We **had** three weeks to finish it, and **what worried me most was that** the juniors didn't know the codebase yet.

So first, I broke the feature down into small tasks, and I gave each person tasks that matched their skill level, so nobody **felt** overwhelmed. Then I set up a fifteen-minute check-in every morning, so they could tell me if they **were stuck**. After that, I tried to review all their pull requests on the same day, because I didn't want them to wait. Finally, at the end of the project, I let them demo their own parts to the client, instead of doing the whole demo myself.

In the end, we **delivered** the feature two days early, and both juniors told me they **felt** much more confident with the project.

Looking back, I learned that a good leader **doesn't** do everything alone. Their main job is to remove blockers, so the team can work smoothly. **If** I **led** a team again, I **would** also delegate more, because I still did a bit too much of the coding myself.

**Cấu trúc nên khoe:** Past Perfect (*had led, had just joined*) · *what worried me most was that…* · mệnh đề quan hệ (*tasks that matched their skill level*) · câu điều kiện loại 2 · từ vựng lãnh đạo (*delegate, remove blockers, overwhelmed*).

---

## 10. Describe a time you were proud of your work.
You should say: what the work was · why it was challenging · what you did · what the result was · and why you were proud of it.

```
S  [last year] · old admin dashboard · logistics client      ①
P  took ~8s to load · users complained · nobody wanted it    ②
A  1 measured w/ Chrome DevTools · found 3 causes             ③
   2 lazy-loaded charts · cached API · split big bundle
   3 did it step by step · 1 change per release
R  8s → 2s · client sent thank-you email · team copied it    ④
R  proud b/c I volunteered + measured results                 ⑤
```

**[Last year]**, I **was working** on an admin dashboard for a logistics client. The dashboard **had been built** a few years before, and it **took** about eight seconds to load. Users **had complained** about it for months, but nobody wanted to touch it, because the code was quite old.

So I volunteered to improve it. First, I used Chrome DevTools to measure exactly what was slow, instead of guessing. I found three main causes: big charts that **loaded** at the same time, the same API **being called** several times, and one very large JavaScript file. Then I fixed them one by one. I lazy-loaded the charts, cached the API results, and split the big file into smaller parts. I **released** only one change at a time, so if something broke, we would know exactly which change **had caused** it.

In the end, the loading time **went down** from eight seconds to about two seconds. The client even **sent** our team a thank-you email, and later, other teams **used** the same approach in their projects.

I was proud of it for two reasons. First, I volunteered for a task that nobody wanted. Second, I could show the result with real numbers. Since then, I **have always** measured performance before and after every big change.

**Cấu trúc nên khoe:** Past Perfect bị động (*had been built*) · Past Perfect liên tục ý nghĩa (*had complained for months*) · *if something broke, we would know* · số liệu cụ thể (*from eight to two seconds*).

---

## 11. Describe a time you dealt with a difficult client.
You should say: who the client was · what made them difficult · what you did · what the result was · and what you learned.

```
S  [last year] · e-commerce client · I joined client calls  ①
P  new change requests after every demo · not in scope       ②
   team doing overtime · deadline at risk
A  1 stayed polite · listened · noted every request          ③
   2 w/ PM: estimated each one · showed impact on deadline
   3 suggested: change list + priorities every 2 weeks
R  fewer last-minute changes · launched only 1 week late     ④
R  learned: be clear about impact, not just say yes/no       ⑤
```

**[Last year]**, I **was working** on an e-commerce website, and I often **joined** the client calls with our project manager.

The client was quite difficult to work with. After every demo, they **asked** for new changes, even things that **weren't** in the original plan. For example, they wanted to change the colours of the whole website just two weeks before the launch. Our team **was doing** overtime almost every week, and the deadline **was** at risk.

So, first, I tried to stay polite and patient. I listened to every request carefully and wrote it down, because I wanted the client to feel heard. Then, together with our PM, I estimated how long each change **would take**, and we showed the client how it would affect the launch date. After that, I suggested a simple process. Instead of adding changes at any time, we **would** collect them in a list, and the client **would choose** the most important ones every two weeks.

In the end, the client agreed, and there **were** far fewer last-minute changes. We launched only one week later than planned, and the team **stopped** doing so much overtime.

Looking back, I learned that saying "yes" to everything isn't good customer service. **It's much better to** explain the impact clearly and let the client choose.

**Cấu trúc nên khoe:** Past Continuous (*was doing overtime*) · câu hỏi gián tiếp (*how long each change would take*) · tương lai trong quá khứ (*would collect, would choose*) · so sánh (*far fewer, later than planned*).

---

## Tóm tắt kho chuyện (để ôn nhanh trước khi thi)

| Chuyện | Dùng cho đề |
|---|---|
| Giúp Minh làm tính năng notification (`Part3-revised.md`) | helped a teammate · led a task · proud |
| Thêm payment method gấp (`Part3-revised.md`) | tight deadline · difficult conditions · adapt to change · difficult client |
| 1. Bug múi giờ | solved a problem · fix something · proud |
| 2. Lỗi đăng nhập Safari | fix something · solved a problem · mistake (nếu bạn là người merge) |
| 3. CSV và PDF | miscommunication · difficult client · mistake |
| 4. Học Vue | learn quickly · adapt to change · proud |
| 5. PM nghỉ việc | adapt to change · led a team · difficult conditions |
| 6. Quên test mobile | mistake · feedback · fix something |
| 7. Tranh luận về phân trang | disagreement · solved a problem · miscommunication |
| 8. Code review | feedback · learn quickly |
| 9. Dẫn 2 junior | led a team · helped a teammate · proud |
| 10. Tăng tốc dashboard | proud · solved a problem |
| 11. Client hay đổi yêu cầu | difficult client · difficult conditions · adapt to change |
