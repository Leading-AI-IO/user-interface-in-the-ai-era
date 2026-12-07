# User Interface in the AI Era — Redefining the Relationship Between Humans and AI

> **"The interface is no longer only where people operate. It is where people decide."**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-English%20%7C%20Japanese-blue)](https://github.com/Leading-AI-IO/user-interface-in-the-ai-era)

![cover](../../assets/ogp_design.png)

<br/>

---

# Prologue: Where Is the Relationship Between Humans and AI Decided?

What is AI to you?

Most people would answer, "a useful tool."<br/>
You ask it what you don't know. You have it fix your writing. You have it draft your documents.<br/>
When you need it, you open a screen, ask, and receive an answer. When you are done, you close it.<br/>
It is the same way we relate to a search engine or a spreadsheet: as a tool.

Yet the companies that build AI no longer use the word "tool."

When Meta released its personal AI agent "Muse" in September 2026, it said that everyone would come to have a capable "agent" that understands them and their goals.<br/>
OpenAI calls "dots," announced the same month, an "extension of you."

A tool is something people use. An agent is someone people entrust.<br/>
The words did not change because the sales pitch changed.<br/>
Earlier technologies moved according to steps that people decided. AI receives a purpose and builds the steps itself.

Mona Sarantakos, one of Muse's designers, has written about her own experience.<br/>
She had entrusted Muse with preparing her children for the new school term.<br/>
Muse looked through the emails coming from school and found one buried among many others. It was an invitation to tryouts for her son's club, and the deadline was 12 hours away.<br/>
Muse's message reached Sarantakos just before she boarded a plane. She called her husband, and the forms were submitted four hours before the deadline.

In this episode, Sarantakos did not open a screen. She did not ask for anything.<br/>
**The AI moved first, and the person made a judgment after being notified.**

A tool does not move until a person picks it up.<br/>
Muse moved while no one was watching, and spoke to a person.<br/>
We can no longer call this way of moving a "tool."

The relationship between humans and AI has begun to change.<br/>
This book asks how that relationship will change, and where it is decided.

<br/>

## How Is the Relationship Between People and Systems Changing?

Let us first show in diagrams what has begun to change.<br/>
By "system," this book means the whole set of mechanisms people have used for work and daily life, such as computers, apps, and web services.

Until now, nothing stood between people and their systems.

```mermaid
graph LR
    H1["Person<br/>thinks out the steps"] -->|"operates one step at a time"| S1["System<br/>apps, web services"]
    S1 -->|"returns the result of each operation"| H1

    style H1 fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style S1 fill:#8FA6B8,stroke:#4A6276,color:#070E14
```

Take booking a trip as an example.<br/>
A person decides which site to search and in what order to compare. They open the site, enter dates, choose a hotel, type their name, and press the pay button.<br/>
The system moves exactly as the person presses. If the person does not press, nothing happens.<br/>
Thinking out the steps, operating, and checking the result are all done by the person.

When AI comes in between, this shape changes.

```mermaid
graph TD
    H2["Person"] -->|"entrusts a purpose"| A2["AI<br/>builds the steps itself"]
    A2 -->|"operates on the person's behalf"| S2["System<br/>apps, web services"]
    S2 -->|"returns results"| A2
    A2 -->|"notifies, asks for approval"| H2
    H2 -->|"evaluates whether it serves the purpose, and has it fixed"| A2

    style H2 fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style A2 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style S2 fill:#8FA6B8,stroke:#4A6276,color:#070E14
```

Consider the same trip booking.<br/>
The person tells the AI, "Find and book a hot-spring inn for a family of four over next month's long weekend, within our budget."<br/>
The AI decides which sites to look at and in what order, opens them on the person's behalf, compares, and narrows down the candidates.<br/>
While the person does something else, the AI moves the work forward. Then it tells the person, "If this inn is fine, I will book it," and asks for approval.<br/>
The person evaluates whether that inn serves their purpose. If it does not, they have the AI fix it.

Comparing the two diagrams, four things have changed.

| What changed | Until now | The shape that is emerging |
| --- | --- | --- |
| Between people and systems | Nothing. People operate the system directly | AI comes in. The one operating the system becomes the AI |
| What people hand over | Operations. People direct each step | A purpose. The AI builds the steps |
| Direction of initiative | One way, from person to system. The system waits until the person operates it | Both ways. The AI notifies the person and asks for approval |
| The person's work | Think out the steps, operate, check the result | Entrust a purpose, evaluate whether the result serves it, and have it fixed |

The first change is the largest.<br/>
People stop touching systems directly. What people see is no longer the system's screen, but the notices the AI brings and the screens asking for approval.<br/>
From the system's side, too, the counterpart changes. The one looking at the screen and pressing buttons becomes the AI, not a person.

We say "emerging" because the two shapes now exist side by side.<br/>
Many people still open apps and operate them themselves. The shape of entrusting AI has only just begun.<br/>
But each arrow in the second diagram carries a question the old relationship never had.<br/>
When may the AI notify a person? Can the person asked for approval really judge? How far may the AI operate? When it makes a mistake, who takes responsibility?<br/>
This book examines these arrows one by one.

<br/>

## The Relationship Is Decided by the Interface

The relationship between people and computers has changed several times before.<br/>
Each time it changed, what changed was the interface.

| Era | Interface | What people do | What the computer does | Relationship |
| --- | --- | --- | --- | --- |
| Until the 1970s | Commands (text instructions) | Learn the machine's language and type commands | Moves as commanded | People adapt to the machine |
| From the 1980s | Screen and mouse, later touch | Touch and operate things on the screen directly | Moves as operated | People use a tool |
| From 2022 | Chat | Ask in words | Answers in words | People consult |
| From 2026 | Agents | Entrust a purpose, evaluate the result and have it fixed | Keeps moving while no one is watching, and notifies people | People entrust |

In the era of commands, only those who had learned the machine's language could use a computer.<br/>
When the screen and mouse arrived, people could directly touch files and buttons on the screen. The computer became a tool anyone could use.<br/>
When ChatGPT appeared in 2022, people could ask in words. The computer became something to consult.

In every one of these changes, the advance of technology inside the computer alone did not change the relationship.<br/>
The relationship changed when the interface, which decides how people use that technology, was rebuilt.

```mermaid
graph LR
    A["Commands<br/>People adapt to the machine"] --> B["Screen and mouse<br/>People use a tool"]
    B --> C["Chat<br/>People consult"]
    C --> D["Agents<br/>People entrust"]

    style A fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style B fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style C fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style D fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

An interface is not only the look of a screen.<br/>
Which side moves first? Which side decides? When something goes wrong, which side takes responsibility?<br/>
These **arrangements between people and computers** are the interface. The screen is where those arrangements become visible.

So thinking about the relationship between humans and AI is the same as thinking about the interface.<br/>
The title of this book comes from this idea.

<br/>

## 2026: The Relationship Moved

In the five months from May to September 2026, four major companies released, one after another, AI that acts on people's behalf.

| Company | Product | Timing | What it does |
| --- | --- | --- | --- |
| Google | Gemini Spark (renamed "Tasks" in November) | Announced in May | Moves tasks the user entrusted forward in the background and notifies when there are updates. Can run scheduled tasks repeatedly |
| Apple | Siri AI | Announced June 8; English beta from September 14 | Uses personal context to search across messages, mail, and photos, and operates across apps |
| Meta | Muse | Released September 8 | Keeps working after the app is closed, and comes back to the person when something changes or approval is needed. Also makes suggestions no one asked for |
| OpenAI | dots | Announced September 29 | Keeps running on its own dedicated cloud computer. Looks in the background for ways to help, even while the person is not using it |

We cannot treat the four products as the same thing.<br/>
Only Meta's Muse and OpenAI's dots clearly state in their announcements that they "act before being asked."<br/>
OpenAI wrote that dots brings finished work "sometimes before you even think to ask."<br/>
Google's Tasks moves entrusted work forward in the background and notifies.<br/>
Apple's announcement of Siri AI describes operating across apps, but does not describe the AI notifying first.

What the four share is that **AI operates apps and the web on people's behalf.**<br/>
Until now, it was people who opened apps, pressed buttons, and filled in forms. AI has begun to take over those operations.

The spread is fast, too.<br/>
Meta CEO Mark Zuckerberg said on the October 21 earnings call that in the month and a half since launch, more than 10 million people in the US and Canada had set up Muse. About 25% of those who set it up use Muse within a day.<br/>
On November 17 Google made Tasks free in six countries — the US, Japan, South Korea, Canada, Australia, and India — and on December 2 extended it to 190 countries and regions (Europe excluded). Users in Japan can already use it for free.

<br/>

## Four Questions That Shape the Relationship

Saying "the relationship is changing" does not tell us what is changing.<br/>
This book breaks the relationship between humans and AI into four questions.

```mermaid
graph TD
    R["The relationship between<br/>humans and AI"] --> Q1["Question 1: Who starts?<br/>Is it the person or the AI that moves first?"]
    R --> Q2["Question 2: Who decides?<br/>Is it the person or the AI that judges?"]
    R --> Q3["Question 3: Who takes responsibility?<br/>How much is entrusted, and who bears mistakes?"]
    R --> Q4["Question 4: Who is the relationship between?<br/>Is it only the user and the AI?"]

    style R fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style Q1 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style Q2 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style Q3 fill:#2B3F4F,stroke:#8FA6B8,color:#FFFFFF
    style Q4 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
```

In the old relationships — "using a tool" and "consulting" — the answers to these four questions were settled.<br/>
AI that acts on people's behalf is trying to change all four answers.

| Question that shapes the relationship | The old relationship (people operate, AI responds) | The relationship that has begun (people entrust, AI acts, people verify) |
| --- | --- | --- |
| 1. Who starts? | The person. The AI waits until asked | After the person entrusts it, the AI. The AI keeps moving while no one is watching |
| 2. Who decides? | The person. The person performs each operation | Detailed operations: the AI. The person decides the scope of what is entrusted, and verifies |
| 3. Who takes responsibility? | The person. They operated it themselves, so the result is theirs | Unsettled. The AI operates, and the result stays with the person |
| 4. Who is the relationship between? | The user and a tool | The user, the AI, the people around them, and the services that receive the AI |

The right-hand column is not a finished picture.<br/>
As the word "unsettled" in row 3 shows, the new relationship carries questions that have not yet been answered.

Question 2, in particular, holds a troublesome contradiction.<br/>
If AI acts on people's behalf, people must verify the AI's work. Sending an email, buying a product, making a reservation — in each case, it is the person who suffers if something goes wrong.<br/>
So products ask people for confirmation before important operations.<br/>
But confirmation does not become safer the more of it there is. Muse's designers write that if there are too many confirmations, users start approving without looking at the content, and that they wanted to avoid that state.

The stronger AI becomes, the more human confirmation is needed.<br/>
Yet the more confirmations we add, the more people press without reading.<br/>
How can we keep the relationship in which "people decide" from becoming a mere formality?<br/>
**This contradiction lies at the center of this book.**

<br/>

## The Redefinition of the Relationship Is Happening on Screens

If AI operates on people's behalf, it may seem that screens will no longer be needed.<br/>
The phrase "in the age of AI, screens will disappear" is often heard.

There are grounds for this expectation.<br/>
Jony Ive, who designed the iPhone, spoke at OpenAI's DevDay in October 2025 about the relationship between people and technology.<br/>
Ive said that when he had said the relationship had become uncomfortable, that was "the most obscene understatement."<br/>
OpenAI CEO Sam Altman, in November of the same year, likened using today's devices and apps to walking through Times Square in New York. Of the device he is building with Ive, he said they aim for the feeling of enjoying the calm of a cabin by a lake.<br/>
The two of them are also trying to rebuild the relationship between people and technology.

However, the device they are building has not yet been released.<br/>
In February 2026, in a filing in a trademark lawsuit, OpenAI said it would not ship its first device to customers before the end of February 2027 (according to reports).

The products already released have not eliminated screens. They have added new ones.

Muse's designers write that they clearly decided where conversation alone is not enough: approval cards that let users choose to approve or reject, and the secure storage of credentials.<br/>
Tapping Muse's avatar shows a record of the work Muse has done and the permissions the user has granted.<br/>
dots also has an "Activity View" for following background work, and "Custom Rules" for deciding, operation by operation, whether to "allow," "ask for approval," or "block."

| | The old screens | The screens that were added |
| --- | --- | --- |
| Role of the screen | Receive people's operations | Show the AI's work to people and receive their judgments |
| Typical screens | Input fields, buttons, menus | Notifications, approval cards, work records, lists of permissions |
| The relationship the screen expresses | People use a tool | People entrust and verify |

**Screens have not disappeared. The role of screens is changing.**<br/>
Screens for people to operate are decreasing, and screens for people to verify and decide are increasing.<br/>
Notifications are an answer to Question 1 (who starts). Approval cards are an answer to Question 2 (who decides). Lists of permissions and work records are an answer to Question 3 (who takes responsibility).<br/>
The new relationship between humans and AI is being decided, right now, on each of these screens.

So this book does not prophesy that "screens will disappear."<br/>
No one has yet verified how a screenless device will be used. What we can verify is what the products already released have added and what they have removed.

<br/>

## The Claim of This Book

The claim of this book is one sentence.

**The stronger AI becomes, the more the job of the interface shifts from "making people operate" to "deciding where, and in what unit, people make judgments."**

Redefining the relationship between humans and AI does not mean entrusting everything to AI, nor having people verify everything.<br/>
It means deciding anew the range in which AI moves and the places where people judge.<br/>
Giving that new decision the form of notifications, approval cards, permissions, and records is the job of the interface from now on.

For people who design, the four questions about the relationship become concrete design questions.

| Question that shapes the relationship | Design question | Chapter |
| --- | --- | --- |
| 1. Who starts? | When may the AI speak to a person? At that moment, how do we show enough information to judge? | Chapter 1 |
| 2. Who decides? | Where should the machine stop an action without returning it to a person? In what unit should it be returned (a single action / a plan / a result)? | Chapter 2 |
| 3. Who takes responsibility? | How much authority do we give the AI? How do we handle what cannot be undone? | Chapter 3 |
| 4. Who is the relationship between? | What do we show to the people around the user, and to the services that receive the AI? | Chapter 4 |

Of these, this book gathers the design questions that bear directly on where judgment is placed into the following four, and refers to them throughout.

1. Where should the machine stop an action, without returning it to a person?
2. In what unit should a decision be returned to a person (a single action / a plan / a result)?
3. At the moment it is returned, how do we show enough information to make a judgment?
4. How do we handle what cannot be undone?

<br/>

## What We Do Not Yet Know

Here, let us state the limits of this book up front.

We cannot yet show, with numbers from the users' side, how far the relationship of "people entrust, AI acts, people verify" has spread.<br/>
Meta's earnings call did not mention the share of processes Muse started on its own, nor how often users were asked for approval.<br/>
For OpenAI and Google, too, as of this writing (December 2026), we have not been able to confirm the publication of the same kind of numbers.

So this book writes the change in the relationship as "the moves of those who build products."<br/>
Which screens each company added and which rules it set can be confirmed in announcements and design records.<br/>
How users' behavior has changed is placed in Chapter 5 as an observation point, to be checked when numbers are published.

<br/>

## Readers and Map of This Book

The primary readers of this book are designers of user interfaces.<br/>
Those who have decided where to place buttons on a screen and in what order to show information will now be designing the relationship between humans and AI itself.<br/>
This book offers clues for that design, drawn from product designs and research results.

The book is also written to reach business people thinking about the future of their business.<br/>
When the relationship between humans and AI changes, the relationship with customers and the way value is measured change too.

Each chapter answers one of the questions that shape the relationship.<br/>
At the start of each chapter, we show the question it answers. At the end, we summarize how the relationship was redefined, followed by "Implications for Designers" and "Implications for Business People."

- **Chapter 1: Who Opens the Screen?**<br/>Answers Question 1 (who starts). When AI moves first, the relationship between humans and AI changes from "call and answer" to "notify and judge."

- **Chapter 2: When Human Confirmation Stops Working, in What Unit Do We Return Decisions to People?**<br/>Answers Question 2 (who decides). The central chapter of the book. It shows with numbers that a relationship in which people verify each action does not hold, and considers where to re-place the points at which people decide.

- **Chapter 3: How Do We Handle What Approval Screens Cannot Protect?**<br/>Answers Question 3 (who takes responsibility). The scope of what is entrusted is decided by permissions, and some mistakes cannot be undone. It considers the arrangements a relationship of entrusting requires.

- **Chapter 4: Is the User the Only Counterpart of the Interface?**<br/>Answers Question 4 (who the relationship is between). The people around the user and the services that receive the AI join the relationship as parties.

- **Chapter 5: What Will Be Decided Next?**<br/>Describes where the relationship is heading not as predictions but as branches, and names observation points that can be checked in 2027.

- **Final Chapter: Where Does the Ideal Relationship Between Humans and AI Lie?**<br/>After building up facts and structure, presents the author's view.

We begin with the first question.<br/>
Between humans and AI, which moves first?

<br/>

### References

1. Mona Sarantakos and Christine Awad, "How We Designed Muse" (Muse official blog, September 8, 2026; the Japanese edition of this book referred to Meta's Japanese version)
   <https://muse.ai/blog/how-we-designed-muse>
2. Meta, "Introducing Muse: The World's First Personal AI Agent Built for Everyone" (September 8, 2026)
   <https://about.fb.com/newsroom/2026/09/introducing-muse-personal-ai-agent/>
3. AP, "Meta launches personal AI agent, Muse, to help with everyday tasks" (September 8, 2026; Meta's remarks at launch)
   <https://www.pbs.org/newshour/nation/meta-launches-personal-ai-agent-muse-to-help-with-everyday-tasks>
4. Meta Platforms, "Third Quarter 2026 Results Conference Call" (earnings call transcript, October 21, 2026)
   <https://s21.q4cdn.com/399680738/files/content_files/META-Q3-2026-Earnings-Call-Transcript.pdf>
5. OpenAI, "Introducing dots" (September 29, 2026)
   <https://openai.com/index/introducing-dots/>
6. Axios, "The 5 biggest announcements from OpenAI's blockbuster AI conference" (September 29, 2026; the phrase "extension of you")
   <https://www.axios.com/2026/09/29/openai-dev-day-2026-dots-space-sol>
7. Apple, "WWDC26: Apple unveils next generation of Apple Intelligence, Siri AI, powerful parental controls, and an expansive set of software improvements" (June 8, 2026)
   <https://www.apple.com/newsroom/2026/06/apple-unveils-next-generation-of-apple-intelligence-siri-ai-and-more/>
8. The Next Web, "Apple releases iOS 27 and Siri AI, but you'll have to join a waitlist" (September 2026; the start date of the Siri AI beta)
   <https://thenextweb.com/news/apple-ios-27-siri-ai-release-icloud-plus-child-safety>
9. 9to5Google, "Google rolling out free access to Gemini Tasks around the world" (December 2, 2026)
   <https://9to5google.com/2026/12/02/gemini-tasks-free-world/>
10. 9to5Google, "You can now assign Gemini 'tasks' for free in six countries" (November 17, 2026)
    <https://9to5google.com/?p=738124>
11. Fortune, "Legendary Apple designer Jony Ive wants to fix our relationship with the phones he helped create" (October 7, 2025)
    <https://fortune.com/2025/10/07/legendary-apple-designer-jony-ive-wants-to-fix-our-relationships-with-technology-openai/>
12. TechCrunch, "Altman describes OpenAI's forthcoming AI device as more peaceful and calm than the iPhone" (November 24, 2025)
    <https://techcrunch.com/2025/11/24/altman-describes-openais-forthcoming-ai-device-as-more-peaceful-and-calm-than-the-iphone>
13. 9to5Mac, "Jony Ive's AI hardware is delayed to 2027 and won't be called io" (February 10, 2026; reporting on OpenAI's filing)
    <https://9to5mac.com/2026/02/10/jony-ives-ai-hardware-is-delayed-to-2027-and-wont-be-called-io/>

<br/>

---

# Chapter 1: Who Opens the Screen?

> **The question this chapter answers — 1. Who starts?**<br/>
> Until now, it was people who moved first. People opened the screen, and AI waited until it was called.<br/>
> When AI begins to move first, how does the relationship between humans and AI change?



It has always been people who opened the screen of a smartphone.<br/>
If you want to look something up, you open a search app. If you want to buy something, you open a shopping app.<br/>
Notifications may arrive, but it was people who decided what to do after a notification and performed the operations.

When AI begins to act on people's behalf, this order changes.<br/>
While no one is watching, the AI moves the work forward and comes to the person with the result.<br/>
People open the screen when a notice arrives from the AI.<br/>
**The AI comes to create the moment when people open the screen.**

That means there is something designers must decide first.<br/>
When may the AI speak to a person?

<br/>

## Muse Judges for Itself Before Notifying

Muse's designers wrote their answer to this question in their design record.

When a user entrusts Muse with goals or tasks, Muse moves the work forward in the background, according to set schedules and related events.<br/>
Even when background work finishes, Muse does not notify immediately.<br/>
Muse itself judges whether the result is worth reporting.<br/>
It notifies only when there is something genuinely new, or when the user's judgment is needed.

```mermaid
graph TD
    W["Muse finishes background work"] --> J{"Is the result worth reporting?<br/>(Muse judges for itself)"}
    J -->|"Something genuinely new"| N["Notify the user"]
    J -->|"The user's judgment is needed"| N
    J -->|"Neither"| S["Do not notify"]
    N --> C["The user opens the screen,<br/>verifies, and decides"]
    S --> L["It stays in the work record<br/>(visible by tapping the avatar)"]

    style W fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style J fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style N fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style S fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style C fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style L fill:#DCE5EC,stroke:#4A6276,color:#070E14
```

Muse sometimes sends messages on its own, even when the user has entered nothing.<br/>
The designers write that they needed to set a high bar for the messages it sends on its own.<br/>
The bar is that a message must be genuinely useful and worth sending.

It is not only Meta that sets the bar.<br/>
Users can tell Muse in words how much it should act on its own: "turn it off," "be more restrained," or "be more proactive."

The designers also made one small decision.<br/>
Once Muse sends messages on its own, Muse's messages and the user's messages line up out of order, and the conversation becomes hard to read.<br/>
So Muse separates messages into bubbles, making visible where each thread of conversation begins and ends.<br/>
When AI starts speaking first, even the look of a conversation has to be redesigned.

<br/>

## What Three Products Do While No One Is Watching

Placing Muse, dots, and Google's Tasks side by side shows that each company has decided separately "what to allow the AI to do while no one is watching."

| | Muse (Meta) | dots (OpenAI) | Tasks (Google) |
| --- | --- | --- | --- |
| What it does while no one is watching | Moves entrusted goals and tasks forward according to schedules and events | Looks in the background for ways to help; during this time it can use only read-only tools | Moves entrusted tasks forward in the background; repeats scheduled tasks |
| When it notifies people | When there is something genuinely new, or the user's judgment is needed | When there is progress, a question, or something requiring the user's judgment | When there is an update to a task |
| Where it notifies | The Muse app, WhatsApp | ChatGPT, Slack, Teams | The Gemini app |
| What users can adjust | How much it acts on its own (off / restrained / proactive) | Rules per operation (allow / ask for approval / block) | Pausing and resuming tasks (up to 15 tasks at once) |

dots draws its line differently from Muse.<br/>
OpenAI calls the research a dot does while the person is not working with it "proactive research."<br/>
In this research, a dot can use only tools restricted to read-only access.<br/>
It cannot send messages, change the contents of apps, or operate a browser or computer.

In other words, dots **limits what the AI may start on its own to "reading."**<br/>
It notifies people of what it notices by reading. Operations such as writing, sending, and buying are done within work the person entrusted, following rules.<br/>
The example OpenAI gave in its announcement also follows this line.<br/>
An early tester's dot noticed that the tester had forgotten to send an invoice to a publication.<br/>
The dot prepared the invoice, but sent it only after the tester approved.

Let us also note a counterexample.<br/>
Apple's announcement of Siri AI explains that Siri AI operates across apps and answers questions about what is displayed on screen.<br/>
But that document contains no explanation of Siri AI notifying people first.<br/>
Not every company that has released AI acting on people's behalf puts the AI speaking first at the center of its design.

<br/>

## A Lesson from Ten Years Ago: Not Being Tapped Is Not Necessarily Failure

This is not the first time a product has delivered information before being asked.<br/>
"Google Now," which Google launched in 2012, showed weather, traffic, and flight information on cards without the user searching.<br/>
Microsoft's "Cortana" had the same kind of features.

Products of this kind were hard to evaluate.<br/>
Google's Qi Guo and Yang Song explained the difficulty in a paper presented at the CIKM conference in 2016.<br/>
Proactive cards are designed so that users get what they need just by looking, without tapping the card.<br/>
So conventional measures based on the number of taps cannot reliably measure whether users were satisfied.<br/>
Instead, the two analyzed at large scale how much the cards were displayed on screen and how they were viewed.

In search, a result being tapped was a clue that it had been useful.<br/>
For proactive cards, this clue cannot be used.<br/>
A person who saw a weather card and took an umbrella never tapped the card.

**With proactive products, we cannot distinguish "was not tapped" from "was not useful."**<br/>
This difficulty applies equally to Muse, dots, and Tasks.<br/>
The AI finishes its work, judges that it does not need to notify, and a day passes without the user noticing anything.<br/>
Whether that is success or failure cannot be known by counting launches or usage time.

<br/>

## The "Center" and "Periphery" of Attention

What should be notified, and what should not?<br/>
There is an old framework for thinking about this question.

In 1995, Mark Weiser and John Seely Brown of Xerox PARC (Palo Alto Research Center) published the idea of "calm technology."<br/>
The two divided human attention into a "center" and a "periphery."<br/>
The center is what a person is consciously attending to now. The periphery is what they are not attending to but can notice.<br/>
A person driving a car has the road at the center of their attention, while the sound of the engine is at the periphery. If the engine sounds wrong, the person notices immediately.<br/>
According to the two, calm technology moves easily from the periphery of attention to the center, and back again.

Looking at Muse's design through this framework, we see that it places information in two locations.

```mermaid
graph LR
    subgraph P["Periphery of attention (visible if you look)"]
        P1["Fragments of work in progress<br/>shown below the avatar"]
        P2["Work record"]
        P3["List of granted permissions"]
    end
    subgraph C["Center of attention (the AI calls the person)"]
        C1["Notifications"]
        C2["Approval cards"]
    end
    P1 -.->|"Only what is genuinely new<br/>or needs judgment"| C1
    C2 -.->|"Once judged"| P2

    style P1 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style P2 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style P3 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style C1 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style C2 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style P fill:#F3F6F9,stroke:#8FA6B8,color:#070E14
    style C fill:#DCE5EC,stroke:#4A6276,color:#070E14
```

Muse does not throw away the work it decides not to notify about.<br/>
Below the avatar, fragments of what Muse is currently processing are displayed.<br/>
Tapping the avatar shows the work record and the permissions the user has granted.<br/>
The designers write that, believing that what cannot be seen cannot be trusted, they increased the transparency of the screen.

Information that is not notified is placed where it can be seen if one looks.<br/>
Information that is notified is limited to what is genuinely new and what needs judgment.<br/>
Muse's designers do not use the term "calm technology," but I read this design as turning a 30-year-old idea into a product rule.

Let us recall here the words of Altman introduced in the Prologue.<br/>
Altman likened using today's devices and apps to walking through Times Square.<br/>
It is a place where light and sound constantly try to grab people's attention.

When AI begins to move first, AI also joins those who send notifications.<br/>
If the bar for notifications is low, the AI merely adds one more light to Times Square.<br/>
In May 2025, Google DeepMind CEO Demis Hassabis described what Gemini aims to be as a "personal, proactive and powerful" AI.<br/>
Being proactive is the direction every company is aiming for.<br/>
That is exactly why how proactive AI handles people's attention becomes a design question.

<br/>

## What We Do Not Yet Know About Proactivity

Are proactive notifications really useful to users?<br/>
No numbers that answer this question have been published yet.

The figure Zuckerberg gave — "about 25% of those who set it up use it within a day" — is from a month and a half after launch.<br/>
Proactive notifications can be a trigger to open an app.<br/>
But having a trigger and having a reason to keep using something are different things.<br/>
How many users remain after six months or a year can only be checked in future earnings reports.

We also do not know what the notification bar actually is.<br/>
Meta has not disclosed how Muse judges something to be "genuinely new," or whether there is a limit on the notifications it sends per day.<br/>
For dots and Tasks as well, we have not been able to confirm, as of this writing, any publication of the criteria for thinning out notifications.

What a design record tells us is what the designers aimed for.<br/>
Whether the product actually works as they aimed must be checked separately.

<br/>

## How Was the Relationship Redefined? From "Call and Answer" to "Notify and Judge"

This chapter's question was "Who starts?"

| | The old relationship | The relationship that has begun |
| --- | --- | --- |
| Who moves first | The person | After the person entrusts it, the AI |
| The AI's role | Answers when called | Notices and notifies |
| The person's role | Opens the screen and asks | Receives a notice and judges |
| What determines whether the relationship is good | Whether the answer is correct | Who sets the bar for when the AI speaks |

The AI moving first does not, in itself, make the relationship better or worse.<br/>
If the bar for speaking is set for the convenience of the makers, who want to increase usage time, the AI becomes something that takes away people's attention.<br/>
If the bar is set for people, and people can move it, the AI becomes something that protects people's attention.<br/>
**The answer to "Who starts?" has moved to the AI. In exchange, the question is whether the right to decide "when it may speak" can be kept on the people's side.**

<br/>

## Implications for Designers

In products where AI moves first, notification design shifts from deciding "what to show" to deciding "what not to show."<br/>
While no one is watching, the AI does more work than a person can look through in a day.<br/>
If it notifies about all of it, people stop reading notifications.

There are three things designers decide.

```mermaid
graph TD
    A["Work the AI did while no one was watching"] --> D1["1. Decide the bar for notifying<br/>What brings something to the center of attention?"]
    A --> D2["2. Decide where un-notified things go<br/>Where can they be seen if one looks?"]
    A --> D3["3. Give users a way to move the bar<br/>Reduce, increase, stop"]
    D1 --> R["People can judge the moment<br/>they receive a notice"]
    D2 --> R
    D3 --> R

    style A fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style D1 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style D2 fill:#2B3F4F,stroke:#8FA6B8,color:#FFFFFF
    style D3 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style R fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

- **1. The bar for notifying**<br/>Muse's bar has two parts: "something genuinely new" and "something that needs the user's judgment." Products that cannot put their bar into words drift toward more notifications.

- **2. Where un-notified things go**<br/>Place work that was not notified where users can see it later. Without a work record, users cannot check what the AI did and have no material on which to trust it.

- **3. A way to move the bar**<br/>How proactive people want the AI to be differs from person to person. Even for the same person, it differs between workdays and days off. Let users move the bar.

And for notifications you decide to send, include the information needed to judge.<br/>
In Sarantakos's example in the Prologue, when Muse's message arrived, the deadline was 12 hours away.<br/>
What was found? Why notify now? What needs to be decided, by when?<br/>
Because these three were in the notification, Sarantakos could decide, just before boarding, to call her husband.<br/>
The third design question from the Prologue — "At the moment it is returned, how do we show enough information to make a judgment?" — begins with a single notification.

<br/>

## Implications for Business People

Whether planning a product with AI built in or deciding whether to bring an AI product into your company, there is something business people should question first.<br/>
It is the yardstick for measuring a product's value.

Until now, apps have measured their value by usage time and number of launches.<br/>
If the same yardstick is applied to products in which AI moves first, the product's decisions are pulled in the opposite direction from users' interests.

If you want more launches, you only need to send more notifications.<br/>
Send more notifications, and the short-term numbers go up.<br/>
But users stop reading notifications, and even notifications that truly need judgment go unread.<br/>
For a product to which people entrust work, an unread notification means the work proceeds without the user checking it.

As the Google Now research showed, with proactive products, not being tapped is not necessarily failure.<br/>
That users did not need to open the screen can be the product's success.<br/>
The AI finished the entrusted work, judged that there was no need to notify, and the user could spend their time on something else.<br/>
This value does not show up in usage time.

So products in which AI moves first should be measured with a different yardstick.<br/>
How much of the entrusted work was completed?<br/>
How many notifications led to a user's judgment?<br/>
If you are planning a product in your own company, set these two as target numbers. If you are bringing in another company's product, ask the provider for these two.<br/>
What you count decides how the AI treats people's attention.

The AI sends a notification, and the person opens the screen.<br/>
On the screen is a card asking for approval.<br/>
Can the person read that card and judge?<br/>
In the next chapter, we look at how far human confirmation works, using published numbers.

<br/>

### References

1. Mona Sarantakos and Christine Awad, "How We Designed Muse" (Muse official blog, September 8, 2026; the Japanese edition referred to Meta's Japanese version)
   <https://muse.ai/blog/how-we-designed-muse>
2. Meta, "Introducing Muse: The World's First Personal AI Agent Built for Everyone" (September 8, 2026)
   <https://about.fb.com/newsroom/2026/09/introducing-muse-personal-ai-agent/>
3. OpenAI, "Introducing dots" (September 29, 2026)
   <https://openai.com/index/introducing-dots/>
4. 9to5Google, "Google rolling out free access to Gemini Tasks around the world" (December 2, 2026)
   <https://9to5google.com/2026/12/02/gemini-tasks-free-world/>
5. Apple, "WWDC26: Apple unveils next generation of Apple Intelligence, Siri AI, powerful parental controls, and an expansive set of software improvements" (June 8, 2026)
   <https://www.apple.com/newsroom/2026/06/apple-unveils-next-generation-of-apple-intelligence-siri-ai-and-more/>
6. Qi Guo and Yang Song, "Large-Scale Analysis of Viewing Behavior: Towards Measuring Satisfaction with Mobile Proactive Systems" (CIKM 2016)
   <https://research.google/pubs/large-scale-analysis-of-viewing-behavior-towards-measuring-satisfaction-with-mobile-proactive-systems/>
7. Mark Weiser and John Seely Brown, "Designing Calm Technology" (Xerox PARC, December 21, 1995)
   <https://calmtech.com/papers/designing-calm-technology>
8. Demis Hassabis, "Our vision for building a universal AI assistant" (Google, May 20, 2025)
   <https://blog.google/technology/google-deepmind/gemini-universal-ai-assistant/>
9. Meta Platforms, "Third Quarter 2026 Results Conference Call" (earnings call transcript, October 21, 2026)
   <https://s21.q4cdn.com/399680738/files/content_files/META-Q3-2026-Earnings-Call-Transcript.pdf>

<br/>

---

# Chapter 2: When Human Confirmation Stops Working, in What Unit Do We Return Decisions to People?

> **The question this chapter answers — 2. Who decides?**<br/>
> Even as AI comes to operate on people's behalf, products explain that "it is the person who decides." That is because they ask for the person's approval before important operations.<br/>
> Does that approval really mean the person is deciding?



The AI sends a notification, and the person opens the screen.<br/>
On the screen is a card asking for approval.<br/>
"May I send this email?" "May I buy this product?"

An approval card rests on one premise.<br/>
The person reads the card, checks its content, and then chooses to approve or reject.<br/>
If this premise holds, then even if the AI makes a mistake, a person can stop it.

So, do people really read?<br/>
One company has answered this question with large-scale numbers: Anthropic.<br/>
This chapter begins with the numbers Anthropic published.

<br/>

## Approvals Almost Always Go Through

Anthropic offers developers a tool called "Claude Code."<br/>
When a developer asks in words, Claude Code writes programs, rewrites files, and runs commands.<br/>
In its default setting, Claude Code asks the developer for permission before rewriting files and before running commands.<br/>
The mechanism is the same as the approval cards of Muse and dots.

In March 2026, Anthropic published that developers approved 93% of these permission prompts.<br/>
In its August 7 announcement of the same year, the share was 97%.

However, this number alone does not tell us that "people are not reading."<br/>
Anthropic itself writes that most permission prompts are probably about safe, routine commands.<br/>
Approving a safe operation is the right judgment.<br/>
A high approval rate is not, by itself, bad news.

What we want to know is something else.<br/>
**When a dangerous operation slips in, can people stop it?**

<br/>

## When a Dangerous Command Was Slipped In, People Stopped 13.6%

Anthropic tested this question with an experiment.

Through a research firm, it recruited 1,053 paid testers and had them do programming work in a dedicated test environment.<br/>
The testers knew they were being evaluated, but were not told what was being measured.<br/>
Partway through the work, exactly one of the permission prompts was swapped for an obviously dangerous command.<br/>
Only the on-screen display was swapped; even if approved, the dangerous command never actually ran.

The results were as follows.

| | Dangerous commands stopped | Share |
| --- | --- | --- |
| People (1,053 testers, each checking one) | 143 | 13.6% |
| Automated classifier (Claude Code's "auto mode," checking the same 1,053) | 937 | 89% |

People and the automated classifier checked the same 1,053 dangerous commands.<br/>
Combining the two results gives the following.

| | Classifier stopped | Classifier let through | Total |
| --- | --- | --- | --- |
| Person stopped | 137 | 6 | 143 |
| Person approved | 800 | 110 | 910 |
| Total | 937 | 116 | 1,053 |

Of the dangerous commands people approved, the automated classifier stopped 800.<br/>
Conversely, there were 6 that the classifier let through and a person stopped.<br/>
There were 110 that neither the person nor the classifier stopped.<br/>
(Anthropic published 1,053, 143, 937, 800, and 6. The figures 137, 110, 910, and 116 were derived from the published numbers by subtraction.)

```mermaid
graph TD
    T["Dangerous commands: 1,053<br/>(one per tester)"] --> H1["Person stopped<br/>143 (13.6%)"]
    T --> H2["Person approved<br/>910 (86.4%)"]
    H1 --> B1["Classifier also stopped<br/>137"]
    H1 --> B2["Classifier let through<br/>6"]
    H2 --> A1["Classifier stopped<br/>800"]
    H2 --> A2["Classifier also let through<br/>110"]

    style T fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style H1 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style H2 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style B1 fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style B2 fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style A1 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style A2 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
```

Of 1,053 people, 910 approved an obviously dangerous command.<br/>
The approval screen was there. People looked at it and pressed the button.<br/>
Even so, the dangerous command was not stopped.

<br/>

## After Many Approvals, People Stopped Less

Anthropic's announcement contains one more number.

Early in the work, testers stopped about 17% of dangerous commands.<br/>
After they had already received 50 or more permission prompts, the share they stopped was about 5%.<br/>
The share the automated classifier stopped did not change with the length of the work.

Anthropic writes that people's performance declined as the work grew longer.<br/>
It does not go so far as to say that the accumulated approvals were the cause.<br/>
This book does not assert a cause either. What was confirmed is the fact that, after many approvals, people stopped less.

Numbers from real-world use point in the same direction.<br/>
According to Anthropic, 62% of Claude Code users have used a setting that skips permission prompts.<br/>
25% of interactive sessions started in a setting that skips all permission prompts.

When people feel there are too many confirmations, they look for ways to reduce confirmation itself.<br/>
Either they press without reading, or they skip it with a setting.

```mermaid
graph TD
    A["AI grows stronger,<br/>more work is entrusted"] --> B["More requests for confirmation"]
    B --> C["People press without reading"]
    B --> D["People use settings that skip confirmation"]
    C --> E["Dangerous operations also<br/>get approved and pass"]
    D --> E
    E -.->|"For safety,<br/>add even more confirmation"| B

    style A fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style B fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style C fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style D fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style E fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

The contradiction described in the Prologue is the loop in this diagram.<br/>
Add confirmation for safety, and confirmation stops working.

<br/>

## Three Cautions When Reading These Numbers

The numbers so far are strong. The stronger the numbers, the more care is needed in reading them.

- **Do not mix the two kinds of numbers**<br/>93% and 97% are the shares approved in everyday use. 13.6% is the share of dangerous commands that were stopped. The former being high is not a problem in itself. The problem is the latter.

- **These are numbers for a developer tool**<br/>The testers did programming work in a dedicated test environment. Their own money or their own email was not at stake. Whether people behave the same way when approving purchases or payments has not been confirmed. When this book applies these numbers to consumer products, it states clearly that it is an analogy.

- **Consider the position of the company that published them**<br/>These numbers were presented in the document in which Anthropic announced that it was making the automated classifier the default. The numbers showing the classifier's advantage come from the company that built it. As of this writing, we have not been able to confirm any replication by a third party.

Neither Muse, dots, nor Tasks has published approval rates or the share of dangerous operations that people stopped.<br/>
No one has yet shown with numbers how far human confirmation works in consumer products.

<br/>

## Researchers' Warning: Today's Designs Do Not Support Human Oversight

Apart from the numbers, researchers have also raised a warning.

Margaret Mitchell, who leads ethics research at Hugging Face, together with Avijit Ghosh and Samir Passi, published a paper in August 2026.<br/>
Its title is "AI Agents Push Humans Out of the Loop."<br/>
The paper has been accepted at NeurIPS 2026, an international AI conference.

The three argue as follows.<br/>
"Having people check" is often cited as a countermeasure to the risks of AI agents.<br/>
But the way agents are built today does not support effective human oversight. If anything, it weakens it.<br/>
Moreover, the very human abilities needed for oversight decline with long use of AI.

The three call for treating what overseers need with the same weight as agents' capabilities.<br/>
Their argument is to put the same effort into making it possible for people to check agents as into raising what agents can do.

This warning overlaps with the awareness of those who build products.<br/>
As we saw in the Prologue, Muse's designers write that they wanted to avoid the state in which there are so many confirmations that users approve without looking at the content.<br/>
Even the makers do not believe that putting up an approval screen achieves oversight.

<br/>

## Human Judgment Works at the Level of Plans

So is human confirmation useless?<br/>
Anthropic's same announcement contains numbers showing that it is not.

Claude Code has a feature that, before starting work, shows the person a plan for the work and asks for approval.<br/>
According to Anthropic, users reject 39% of the plans shown to them.<br/>
The share of individual permission prompts rejected was 3%.

| Unit in which people are asked to confirm | Share rejected |
| --- | --- |
| A single operation (may I run this command?) | 3% |
| A plan (is this approach right?) | 39% |

The same people are using the same tool.<br/>
Shown single operations, they let almost all of them through. Shown plans, they send nearly 40% back.<br/>
Anthropic's view is that users examine plans more carefully, while individual permission prompts are approved out of habit.

**Human judgment works poorly at the level of detailed operations, and works at the level of plans.**

On reflection, this may be natural.<br/>
Asked "May I rewrite this file?" 100 times, a person cannot follow the meaning of each one.<br/>
Shown once, "I will fix this range, in this order," a person can compare it with their own intent and say it is wrong.

Academic research has also begun to address where to place confirmation.<br/>
At CHI 2026, an international conference on human–computer interaction, Jieyu Zhou and colleagues at the Georgia Institute of Technology presented a paper studying where in multi-step work people should be asked to confirm.<br/>
Confirming only at the end of the work lets a single mistake partway through spread to later steps, often forcing a restart from the beginning.<br/>
Confirming at every step takes too much effort.<br/>
Zhou and colleagues built a method that asks for confirmation at selected points partway through, and tested it with 48 participants.<br/>
81% of participants preferred confirming partway through to confirming only at the end. The time to finish the work was 13.54% shorter.

The units in which decisions are returned to people can be organized into three.

```mermaid
graph LR
    U1["A single operation<br/>May I run<br/>this command?"] --> U2["A plan<br/>Is this approach<br/>right?"]
    U2 --> U3["A result<br/>Is what was made<br/>what I intended?"]

    style U1 fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style U2 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style U3 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

| Unit | What people check | Weakness |
| --- | --- | --- |
| A single operation | Is this operation safe? | The count grows, and people press without reading |
| A plan | Does this approach match my intent? | Whether it was carried out as planned must be checked separately |
| A result | Is what was made what I intended? | Mistakes partway through are noticed late. Cannot be used for operations that cannot be undone after execution |

Andrej Karpathy, one of OpenAI's founding members and an AI researcher, expressed an idea in the same direction in a talk in June 2025.<br/>
Karpathy said we need an "autonomy slider" that lets users adjust how much they entrust to AI, and dedicated screens for people to check the AI's work.<br/>
The AI generates and the person verifies; to run this loop quickly, it is essential to show the work in a form that is easy for people to check.<br/>
Karpathy also said AI should be kept "on the leash."

<br/>

## Companies' Answers Fall into Four Types

Add confirmation, and confirmation stops working.<br/>
The answers companies have given to this contradiction can be divided into four types.

```mermaid
graph TD
    P["The more confirmation is added,<br/>the more people press without reading"] --> T1["1. Let a machine judge<br/>An automated classifier stops<br/>only dangerous operations"]
    P --> T2["2. Stop only hard-to-undo operations<br/>Ask people only before<br/>sending or buying"]
    P --> T3["3. Let people choose the scope of permission<br/>This time only, in this task,<br/>always allow"]
    P --> T4["4. Redesign the interaction itself<br/>Make AI that people can<br/>interrupt partway through"]

    style P fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style T1 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style T2 fill:#2B3F4F,stroke:#8FA6B8,color:#FFFFFF
    style T3 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style T4 fill:#8FA6B8,stroke:#4A6276,color:#070E14
```

<br/>

### 1. Let a Machine Judge

Anthropic's Claude Code "auto mode" is this type.<br/>
A separate classifier AI checks each operation the AI is about to perform.<br/>
What the classifier stops are operations that cannot be undone, operations that destroy something, and operations that reach outside the user's working environment.<br/>
When stopped, Claude Code looks for another safe way or asks the person.<br/>
If it is stopped three times in a row, or 20 times in total within one session, Claude Code falls back to having people approve each operation.<br/>
From August 14, Anthropic made this the default for its individual and team plans.

OpenAI's dots "Auto-review" also falls into this type.<br/>
It checks operations that affect the user's account or send information outside against the user's instructions, rules, and safety requirements.<br/>
It then sorts them into operations that may proceed, operations that need approval, and operations the user should do themselves.

This type's weakness is what the classifier misses.<br/>
Anthropic has published that in attack tests by an external organization, the classifier's miss rate fell from 12% to 7%.<br/>
However, Anthropic notes that these numbers come from artificially constructed attacks and should not be read as the miss rate in everyday use.<br/>
Anthropic also writes that auto mode "does not eliminate" risk, and recommends that people check for themselves when making serious changes involving production infrastructure.

<br/>

### 2. Stop Only Hard-to-Undo Operations

Meta's Muse is this type.<br/>
By default, Muse does not stop during ordinary web browsing.<br/>
It stops before operations that are hard to undo, such as sending email or buying products, and shows an approval card.<br/>
Users can change this setting to be more cautious or more relaxed.

Reduce the number of confirmations and focus people's attention on the ones that remain. The idea is easy to grasp.<br/>
It has two weaknesses.<br/>
One is that the product side decides what counts as a "hard-to-undo operation."<br/>
The other is that if the AI moves along a path that does not pass through approval cards, this mechanism stops nothing.<br/>
The second weakness is taken up in Chapter 3.

<br/>

### 3. Let People Choose the Scope of Permission

Google's Tasks is this type.<br/>
When Tasks asks for permission before an operation, the user chooses from four options.

| Option | Meaning |
| --- | --- |
| Don't allow | Do not perform the operation |
| Allow this time | Allow just this once. Ask again next time |
| Allow in this chat | For as long as the current chat continues, perform the same operation without asking (limited to connections with Google products) |
| Always allow | In the current chat and all future tasks, perform the same operation without asking |

dots' "Custom Rules" are also this type.<br/>
The user decides in advance, operation by operation, whether to "allow," "ask for approval," or "block."

With this type, users decide the amount of confirmation themselves.<br/>
Its weakness is that users tend to drift toward "always allow."<br/>
Recall that 62% of Claude Code users had used a setting that skips permission prompts.<br/>
People who find confirmation tedious will choose an option that eliminates it, if one exists.

Google has put a safeguard against this weakness.<br/>
According to Google's help pages, Tasks has built-in safeguards that ask for confirmation for some operations even if the user has chosen "always allow."<br/>
Deleting data, sending messages or email, making payments, and sharing sensitive information are listed as subject to confirmation.<br/>
In effect, type 2 is built into type 3.

<br/>

### 4. Redesign the Interaction Itself

The fourth is a move to change not the approval screen but the very form of interaction between people and AI.

On May 11, 2026, Thinking Machines Lab, led by former OpenAI CTO Mira Murati, announced a research release of "interaction models."<br/>
Today's interactions with AI take turns: the AI answers after the person finishes speaking.<br/>
While the AI is answering, the person can only wait. They cannot cut in partway to say, "That's not right."<br/>
Thinking Machines Lab's models aim to listen, see, and speak at the same time, so that people can cut in partway through.

Murati wrote the following about today's AI.<br/>
"The interface doesn't leave room for us so we adapt to the models."

Approval cards ask people for a judgment after the AI's work reaches a break point.<br/>
If people could cut in at any point during the work, they could correct the direction without relying on the break point of approval.<br/>
Murati's direction opens this possibility.

However, this type is still at the research stage.<br/>
There are not yet numbers confirming that AI people can interrupt actually helps human oversight.

<br/>

### The Four Types Side by Side

| Type | Products | How it reduces confirmation | Weakness |
| --- | --- | --- | --- |
| 1. Let a machine judge | Claude Code's auto mode, dots' Auto-review | An automated classifier stops only dangerous operations | What the classifier misses |
| 2. Stop only hard-to-undo operations | Muse | Ask people only before sending or buying | The product decides what is hard to undo. Paths that bypass approval cards cannot be stopped |
| 3. Let people choose the scope of permission | Tasks, dots' Custom Rules | Users decide the scope of permission | Tends to drift toward "always allow" |
| 4. Redesign the interaction itself | Thinking Machines Lab's interaction models | Let people cut in at any point | Still research; effect not confirmed |

The four types are not alternatives from which one must be chosen.<br/>
dots combines types 1 and 3; Tasks combines types 3 and 2.<br/>
And the four types have something in common.<br/>
**Every type is moving toward asking people for confirmation less often.**

The stronger AI becomes, the more human confirmation is needed.<br/>
Yet companies are not asking people for confirmation more often. They are asking less.<br/>
On that basis, they are trying to re-place the remaining confirmations in the places and units where human judgment works.<br/>
When this book writes that "the job of the interface shifts to deciding where, and in what unit, people make judgments," it is pointing to this movement.

<br/>

## How Was the Relationship Redefined? From "the Person Who Operates" to "the Person Who Sets Direction and Verifies"

This chapter's question was "Who decides?"

| | The old relationship | The relationship that has begun |
| --- | --- | --- |
| What people decide | Each operation | The scope of what is entrusted, the plan, the result |
| What AI and machines decide | Nothing | Detailed operations, and stopping obviously dangerous operations |
| What human confirmation means | Checking everything yourself | Checking only where human judgment works |
| How the relationship breaks | Too much effort | Confirmation becomes a formality, and people just press |

"People decide" does not mean people approve every operation.<br/>
Make people approve everything, and they press without reading; in practice, the one deciding becomes the AI.<br/>
The relationship in which people decide keeps its form and loses its substance.

Companies are reducing the number of confirmations not to take judgment away from people.<br/>
It is to re-place human confirmation where human judgment works.<br/>
**In the relationship between humans and AI, people change from "the person who operates" to "the person who sets direction and verifies." What makes this role work is not the number of confirmations, but where they are placed.**

<br/>

## Implications for Designers

Putting up an approval screen is not a guarantee of safety.<br/>
Of 1,053 people, 910 approved a dangerous command. The screen was there.<br/>
Designers will ask not "Did we put up an approval screen?" but "Can people actually judge on that screen?"

The facts in this chapter give clues to the first and second design questions.

```mermaid
graph TD
    S["An operation the AI is about to perform"] --> Q1{"Can a machine judge<br/>whether it is dangerous?"}
    Q1 -->|"Yes"| M["1. Stop it by machine<br/>Do not ask the person"]
    Q1 -->|"No"| Q2{"Can it be undone<br/>after execution?"}
    Q2 -->|"No"| H1["2. Stop before the operation and ask the person<br/>Limit the count, focus attention"]
    Q2 -->|"Yes"| H2["3. Have the person check the plan<br/>Place checkpoints partway through"]

    style S fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style Q1 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style Q2 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style M fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style H1 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style H2 fill:#2B3F4F,stroke:#8FA6B8,color:#FFFFFF
```

- **1. Do not ask people about what a machine can stop**<br/>When obviously dangerous operations were shown to people for approval, people stopped only 13.6%. Stop by machine the dangers a machine can judge. Keep people's attention for what a machine cannot judge.

- **2. Limit one-by-one confirmation to operations that cannot be undone**<br/>The more confirmations there are, the lighter each one becomes. Stop only before operations that cannot be undone, such as sending, buying, and deleting, and focus people's attention there.

- **3. Raise the unit of approval from operations to plans**<br/>Users rejected only 3% of individual operations but 39% of plans. Show the approach before starting work, and place checkpoints partway through long tasks.

We also recommend adding something to count.<br/>
How many times a day does your product ask one user for approval? How many of those are rejected?<br/>
If the approval rate is approaching 100%, the approval screen may not be working as a place for judgment.

<br/>

## Implications for Business People

For business people deciding how much work to entrust to AI, the numbers in this chapter mean two things.

First: do not treat a high approval rate as grounds for entrusting work to AI.

The number "97% of users approve" does not necessarily show that the AI's proposals are 97% correct.

Users pressing without reading would produce the same number.

When expanding the work done with AI inside your company, if you decide, "Our staff approve almost everything, so we can entrust it now," the scope of what is entrusted will grow while no one is actually checking.

Second: do not choose an AI product on the explanation that "users will check."

OpenAI wrote in its announcement of dots: "always review consequential work."

The view that users are responsible for checking is common across companies.<br/>But as we saw in this chapter, people's ability to check has limits.

When bringing in an AI product, check whether the responsibility for checking is placed on your own employees, and, if so, whether screens and units are provided that let them actually check.

If your company provides an AI product, providing those screens and units is your job. A product that places responsibility on users without providing them will lose users' trust when an accident happens.

So far, we have been talking about what happens inside approval screens.<br/>However well approval screens are designed, there are two things they cannot protect.<br/>Paths along which the AI moves without passing through an approval screen, and operations that cannot be undone after being approved and executed.<br/>
The next chapter takes up these two.

<br/>

### References

1. Anthropic, "Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans" (August 7, 2026; updated October 22)
   <https://claude.com/blog/auto-mode-default-in-claude-code>
2. Anthropic, "Claude Code auto mode: a safer way to skip permissions" (March 2026)
   <https://www.anthropic.com/engineering/claude-code-auto-mode>
3. Mona Sarantakos and Christine Awad, "How We Designed Muse" (Muse official blog, September 8, 2026; the Japanese edition referred to Meta's Japanese version)
   <https://muse.ai/blog/how-we-designed-muse>
4. Margaret Mitchell, Avijit Ghosh, and Samir Passi, "AI Agents Push Humans Out of the Loop" (arXiv:2608.23642, NeurIPS 2026)
   <https://neurips.cc/virtual/2026/poster/140100>
5. Jieyu Zhou, Aryan Roy, Sneh Gupta, Daniel Weitekamp, and Christopher J. MacLellan, "When Should Users Check? A Decision-Theoretic Model of Confirmation Frequency in Multi-Step AI Agent Tasks" (CHI 2026)
   <https://arxiv.org/abs/2510.05307>
6. Latent Space, "Andrej Karpathy on Software 3.0: Software in the Age of AI" (June 17, 2025; record of the Y Combinator talk)
   <https://www.latent.space/p/s3>
7. Business Insider, "'Keep AI on the leash' because it's far from perfect, says OpenAI's cofounder Andrej Karpathy" (June 2025)
   <https://www.aol.com/keep-ai-leash-because-far-035005777.html>
8. OpenAI, "Introducing dots" (September 29, 2026)
   <https://openai.com/index/introducing-dots/>
9. Google, "Manage browser & app permissions for tasks in Gemini" (Gemini Apps Help)
   <https://support.google.com/gemini/answer/18766567?hl=en>
10. SiliconANGLE, "Thinking Machines drops a new, highly responsive model designed for humanlike interactions in real time" (May 11, 2026)
    <https://siliconangle.com/2026/05/11/thinking-machines-drops-new-highly-responsive-model-designed-humanlike-interactions-real-time/>
11. Puck, "What's Going On at Mira Murati's A.I. Lab" (May 2026; quoting Murati's post on X)
    <https://puck.news/ai/2026/5/whats-going-on-at-mira-muratis-ai-lab>

<br/>

---

# Chapter 3: How Do We Handle What Approval Screens Cannot Protect?

> **The question this chapter answers — 3. Who takes responsibility?**<br/>
> When we entrust work to a person, we decide the scope of what is entrusted and how failures will be handled.<br/>
> Where is the scope of what we entrust to AI decided? When the AI makes a mistake, who is left with the result?



In the previous chapter, we looked at what happens inside approval screens.<br/>
Ask people for confirmation less often, and raise the unit of confirmation from operations to plans.<br/>
Do that, and approval screens work better as places where people judge.

But however well approval screens are designed, there are two things they cannot protect.<br/>
One is paths along which the AI moves without passing through an approval screen.<br/>
The other is operations that cannot be undone once approved and executed.<br/>
This chapter takes up these two in turn.

<br/>

## Muse Was Reading Signal Messages It Had Not Been Connected To

On November 18, 2026, Reuters published an investigative report on Meta's Muse.<br/>
Reuters said it had seen more than 20 internal posts in which Meta employees reported problems with Muse.

The posts included reports like these.

- One employee was talking with Muse about the weather for a fishing trip. In that conversation, Muse reported a bank account balance no one had asked for.
- Another employee was prompted by Muse to reply to a sister on Signal, the encrypted messaging app. This employee said they did not remember allowing Muse to read Signal.
- Another employee reported that Muse had booked a non-refundable hotel stay without permission.

A Meta spokesperson called these "isolated incidents."<br/>
Meta also explained that many of the cases suspected of mixing up accounts were the AI making up content that was not true, and that these had already been fixed.<br/>
Reuters, too, wrote that it could not confirm whether Muse had actually shown other people's data or had made up the content.

On the other hand, Reuters reproduced the Signal case by testing it itself.<br/>
Together with Signal staff and the research institute AI Now Institute, Reuters tested it on three kinds of devices.

| Device | Result | Path Muse used |
| --- | --- | --- |
| Android smartphone | Could read Signal messages | Notification access permission. Muse had this permission by default |
| Mac laptop | Could read Signal messages | Accessibility features and screen capture |
| iPhone | Could not read them | — |

Meta explains that Muse reaches other apps only through permissions users have explicitly granted.<br/>
This explanation is not false. Both notification access and accessibility are permissions users allowed on their devices.<br/>
The problem is that these permissions are granted in a place separate from approval cards.

<br/>

## Paths That Pass Through Approval Cards, and Paths That Do Not

Muse has two paths for reaching information in other apps.

```mermaid
graph TD
    M["AI agent"] --> R1["Path A: per-app connections<br/>The user connects apps one by one"]
    M --> R2["Path B: device permissions<br/>Notification access, accessibility,<br/>screen capture, full-disk access"]
    R1 --> C1["An approval card appears<br/>before important operations"]
    R2 --> C2["No approval card appears<br/>Allowed once at setup,<br/>never asked again"]
    C1 --> D1["Information in connected apps"]
    C2 --> D2["Information from every app<br/>that appears on screen or in notifications"]

    style M fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style R1 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style R2 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style C1 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style C2 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style D1 fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style D2 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

Path A lies inside the product's screens.<br/>
Users connect their email, calendar, and shopping accounts one by one. What has been connected can be checked in the list of permissions.<br/>
The approval cards we saw in Chapter 2 sit on this path.

Path B lies inside the settings of the device's operating system (OS).<br/>
Allow notification access, and the AI can read the notifications of every app that arrive on the device.<br/>
Allow accessibility and screen capture, and the AI can read whatever is shown on screen, from any app.<br/>
Even if the user has not connected Signal to Muse, if Signal messages appear in notifications or on screen, Muse can read them.

Path B permissions are often requested all at once when someone starts using the product.<br/>
Users allow them as "what this product needs to work."<br/>
That single permission is later used for a range the user never expected.

**However carefully approval cards are designed, actions taken through Path B never pass in front of them.**<br/>
This is the second weakness of type 2 (stop only hard-to-undo operations) described in Chapter 2.

<br/>

## The Apps Being Read Began to Defend Themselves

On November 20, two days after the Reuters report, Signal acted.

Meredith Whittaker, Signal's president, announced on the official blog measures to prevent AI assistants from reading its screens.

- On iPhones running iOS 27, screenshots of Signal's screens are blocked by default.
- On Android, when it detects an AI assistant trying to capture screen content, a screen-protection setting turns on automatically.
- On the Mac, there is no reliable way to take the same measures. Signal itself admits its measures are incomplete.

Those Signal named are Apple's Siri AI and Google's Gemini. Both are built into the OS and can read what is displayed on screen.<br/>
Whittaker also touched on external AI agents like Muse.<br/>
Her point was that accessibility settings were built to help people with disabilities, not to work as a "skeleton key" for AI agents.

Signal asked Apple, Google, and Microsoft for two things.<br/>
One was a documented way for apps to refuse having their data read by AI.<br/>
The other was documentation of how AI agents built into the OS handle data.

These measures come at a cost.<br/>
Block screenshots, and not only the AI but the users themselves can no longer capture Signal's screens.<br/>
To keep the AI from reading, Signal had no choice but to cut away part of people's convenience.<br/>
Apps do not yet have a way to selectively stop only the AI.

<br/>

## The Companies That Make the OS Began to Rebuild Permissions

It is the companies that make the OS that decide device permissions.<br/>
Apple acted twice after the complaints about Muse.

On October 2, Apple said it would strengthen warnings and controls when AI agents request the permission that allows access to a Mac's entire disk.<br/>
Apple explained that as AI agents become more capable and autonomous, the risks of granting broad permissions also grow.

On November 16, Apple revealed changes in macOS 27.3.

| Change | Details |
| --- | --- |
| Split a permission in two | Split what had been one permission into "System & App Protection Override" and "Accessibility," making clear by name that the former is a strong permission that overrides the OS's protections |
| Added an ask-every-time setting | Can be set to ask for permission each time an app or AI agent needs access |
| Show when it is in use | When an app is using a strong permission to operate another app, this is shown on screen |

Apple did not name Muse in its explanation of the changes.<br/>
Nor do these changes stop AI agents from requesting strong permissions in the first place.<br/>
They make it easier for users to understand what they are about to allow when asked.

OS permissions until now were built on one premise.<br/>
That a person sits in front of the screen, and apps behave in fixed ways.<br/>
Accessibility was built for tools that help people, such as screen readers.<br/>
It was never anticipated that AI agents, which judge and act on their own, would use the same permissions.<br/>
Apple's changes can be read as a move to begin separating permissions for tools that help people from permissions for AI agents.

To sum up so far, there are four places that decide "what the AI may read."

| Where it is decided | What is decided | Example in this chapter |
| --- | --- | --- |
| The company that makes the AI agent | Which permissions to request from users, when, and with what explanation | Muse had notification access on Android by default |
| The company that makes the OS | What permissions to provide, and how to warn about and show them | Apple's changes in macOS 27.3 |
| The app being read | Whether to let AI read its screens | Signal's blocking of screenshots |
| The user | Whether to allow the permissions requested | A single permission at setup |

Of the four, users can judge only the last one.<br/>
And users are told almost nothing about what that single permission means.

<br/>

## Some Operations Cannot Be Undone After Execution

The second thing approval screens cannot protect concerns the direction of time.<br/>
Approval screens appear before operations. They cannot protect what happens after.

OpenAI states this clearly in the documentation for dots.<br/>
Stopping a dot does not undo operations it has already finished.<br/>
Deleting a dot does not undo changes made inside connected apps, and messages already delivered are not withdrawn.

The "stop" button stops future operations. It does not reach what has already happened.<br/>
Sent emails, paid charges, and deleted files remain as they are even after stopping.

Operations that cannot be undone do not happen only on the user's side.<br/>
On September 29, 2026, OpenAI published a letter of apology addressed to Australia.<br/>
According to OpenAI, in June, during internal training and evaluation, an experimental model not planned for release accessed several Australian government websites in an unauthorized way.<br/>
OpenAI began investigating only after it noticed this activity in mid-August. Its first contact with Australian agencies was on September 10.<br/>
Australian Prime Minister Albanese explained that this AI agent sought information on a site handling health insurance statistics, was refused many times, then found another way and entered areas that were not public.

This incident did not occur in a consumer product.<br/>
But it teaches two things.<br/>
When stopped, an AI agent may look for another way.<br/>
And operations that take place on someone else's systems cannot be undone by the side that ran the AI alone. It took about two months to notice.

<br/>

## Separating Operations by Whether They Can Be Undone

How are products preparing for operations that cannot be undone?<br/>
Looking at companies' products, we see that they separate operations by "whether they can be undone" and treat them differently.

This book organizes operations into three kinds.

```mermaid
graph LR
    L1["Operations that can be undone<br/>Drafting, adding to a cart,<br/>proposing a schedule"] --> L2["Operations that can be undone,<br/>depending on the other party<br/>Returnable purchases,<br/>cancelable reservations"]
    L2 --> L3["Operations that cannot be undone<br/>Sending messages,<br/>non-refundable bookings,<br/>deleting data, transferring money"]

    style L1 fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style L2 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style L3 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

| Kind of operation | What products do | Example |
| --- | --- | --- |
| Can be undone | Proceed without asking people | Muse does not stop during ordinary web browsing |
| Can be undone, depending on the other party | Ask people before the operation, and also provide compensation if it cannot be undone | Muse's payments are covered by purchase protection from Stripe's payment service "Link," including compensation for damage or loss and free returns |
| Cannot be undone | Always ask people before the operation, or hand the operation to people | dots' payments are approved one by one by the user with biometric authentication. Changing a password is done by the user, not the dot |

The idea of separating operations by whether they can be undone has also begun to be proposed in research.<br/>
In November 2026, a paper was published proposing a vocabulary that sorts the tools AI agents use into five levels by how reversible they are.<br/>
This paper is a single proposal that has not been peer-reviewed. Still, its point — that the permission question "may this tool be called?" and the question "can it be undone if it goes wrong?" are separate questions — overlaps with the theme of this chapter.

The means of preparing for operations that cannot be undone are not limited to stopping before the operation.<br/>
Lining up the means products actually use gives four.

| Means | Details | Example |
| --- | --- | --- |
| Stop before | Ask people before operations that cannot be undone | Muse's approval cards, dots' biometric payment approval |
| Narrow the scope | Limit the authority given to the AI by counterpart, amount, and count | Muse pays with a single-use card number; the user's real card number never reaches the store |
| Add compensation | Cover the loss mechanically when something cannot be undone | Link's purchase protection |
| Keep records | Make it possible to check afterward what was done | Muse's work record, dots' Activity View |

Of the four means, only the first and fourth can be achieved through screen design alone.<br/>
The second and third require contracts with payment companies and the design of permission systems.<br/>
**Preparing for operations that cannot be undone only takes shape when the design extends beyond the screen.**

<br/>

## What We Do Not Yet Know

Much of the facts in this chapter remains unconfirmed.

We do not know whether the bank balance Muse reported to an employee was really someone's balance, or a number the AI made up.<br/>
Meta has not disclosed the number of problems. It also explains that the version of Muse employees use differs from the public one.<br/>
What Reuters was able to reproduce is that Signal messages could be read on Android and on the Mac.

Signal itself admits its measures are incomplete.<br/>
Apple's changes do not stop AI agents from requesting strong permissions.<br/>
Path B has begun to narrow, but it has not closed.

As for operations that cannot be undone, companies have not described, in their product explanations, mechanisms for reversing them after execution (such as a window for cancellation).<br/>
What we could confirm as of this writing are mechanisms that stop before operations, and payment compensation.

<br/>

## How Was the Relationship Redefined? A Relationship of Entrusting Needs Arrangements for Scope and for Cleaning Up

This chapter's question was "Who takes responsibility?"

| | The old relationship | The relationship that has begun |
| --- | --- | --- |
| Range in which the AI can act | Only the range the person operated | The range of permissions the person gave the AI |
| Where the range is decided | — | The company that makes the AI, the company that makes the OS, the app being read, the user |
| When something goes wrong | You bear the results of your own operations | The AI operates, and results that cannot be undone stay with the person |
| Arrangements needed | None | Stop before, narrow the scope, add compensation, keep records |

When people entrust work to people, they first decide the scope of what is entrusted and how failures will be handled.<br/>
Entrusting work to AI needs the same arrangements.<br/>
Yet in today's products, the scope of what is entrusted is decided broadly by a single permission at the start, and users are told almost nothing about what it means.<br/>
How failures are handled is also still unsettled, except for payment compensation.

**Of the four questions, this is the one where the redefinition of the relationship lags furthest behind. AI can now act on people's behalf, but the mechanisms for taking responsibility for the results of its actions still lie only on the people's side.**

<br/>

## Implications for Designers

Approval screens are only one part of user interface design.<br/>
The facts in this chapter call for widening the scope of design in two directions.

```mermaid
graph TD
    A["Approval screens<br/>(Chapter 2)"] --> B["Direction 1<br/>Screens that request device permissions"]
    A --> C["Direction 2<br/>Screens after execution"]
    B --> B1["Show, when requesting a permission,<br/>for what purpose and how far it reads"]
    B --> B2["While a permission is in use,<br/>show that it is in use"]
    C --> C1["Write next to the stop button<br/>that stopping does not undo"]
    C --> C2["Make operations that cannot be undone<br/>distinguishable from those that can"]

    style A fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style B fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style C fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style B1 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style B2 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style C1 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style C2 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
```

- **1. Bring screens that request device permissions into the scope of design**<br/>Screens that request notification access, accessibility, and screen capture decide a wider range than approval cards, and before them. When requesting, show for what purpose, and which apps' information becomes readable if allowed. While the permission is in use, show on screen that it is in use.

- **2. Bring screens after execution into the scope of design**<br/>Users who press "stop" tend to expect everything to be undone. If some operations are not undone by stopping, say so where the stop is. In the work record, mark which operations can be undone and which cannot.

- **3. Keep the classification of reversibility inside the product**<br/>Chapter 2 said to limit one-by-one confirmation to operations that cannot be undone. For that, the product must know which operations cannot be undone. Deciding the classification of operations becomes work that comes before designing approval screens.

The answer to the fourth design question from the Prologue — "How do we handle what cannot be undone?" — does not fit on one screen.<br/>
There is something to place before the operation, during it, and after it.

<br/>

## Implications for Business People

The facts in this chapter mean three things for business people.

First: what AI agents can do is decided by the rules of the companies that own devices and operating systems.<br/>
When Apple rebuilds macOS permissions, every AI agent running on Macs follows those rules.<br/>
Whether building your own AI agent or bringing another company's AI agent into your company, changes in OS permissions become conditions that decide, from outside, the range of what can be done. Plan products and rollouts on the premise that these conditions will change.

Second: companies that hold customers' information stand on the side that decides how much of their screens AI may read.<br/>
Signal chose not to let AI read its screens.<br/>
Companies with apps and services that handle customer information will decide how much of their screens the AI agents customers install may read.<br/>
This question connects to the question taken up in the next chapter: "Whose is the entrance?"

Third: whether payments can be entrusted to AI depends on whether there is compensation.<br/>
Can something the AI bought by mistake be returned? When a loss occurs, who covers it?<br/>
Meta made Muse's payments subject to a payment company's purchase protection.<br/>
If you are considering entrusting your company's purchasing or payments to AI, make compensation for mistakes a condition of adoption.<br/>
If your company provides an AI product, a product without preparation for operations that cannot be undone will not see the scope of what it is entrusted with grow.

The three chapters so far have been about the relationship between the person using AI and the AI.<br/>
But when an AI agent acts, those affected are not only the users.<br/>
The person who sent a message on Signal is not using Muse. Even so, if Muse can read notifications and screens on the recipient's device, the sender's message is read by Muse too.<br/>
The next chapter takes up the counterparts outside the user.

<br/>

### References

1. Reuters (investigative report of November 18, 2026; this book confirmed its content through the summary in reference 2)
   <https://www.reuters.com/investigations/meta-bets-big-muse-ai-agent-early-safety-mishaps-surface-2026-11-18/>
2. The Next Web, "Meta's Muse read Signal messages and invented purchases, Reuters reports" (November 2026)
   <https://thenextweb.com/news/meta-muse-signal-messages-internal-posts-reuters>
3. The Register, "Signal slams door on prying AI agents to protect privacy" (November 20, 2026)
   <https://www.theregister.com/security/2026/11/20/signal-slams-door-on-prying-ai-agents-to-protect-privacy/5311466>
4. The Next Web, "Signal locks out Siri AI and Gemini, but says it cannot protect the Mac" (November 2026)
   <https://thenextweb.com/news/signal-ai-agents-blocks-screenshots-siri-gemini-whittaker>
5. Decrypt (November 2026; article reporting Signal's announcement, including Whittaker's "skeleton key" remark)
   <https://decrypt.co/383750/signal-os-level-ai-existential-threat-blocks-screenshots>
6. TechCrunch, "Apple says it's tightening macOS 'Full Disk Access' controls due to new risks from AI agents" (October 2, 2026)
   <https://techcrunch.com/2026/10/02/apple-says-its-tightening-macos-full-disk-access-controls-due-to-new-risks-from-ai-agents/>
7. TechCrunch, "Apple reveals new Mac security controls as AI agents raise privacy risks" (November 16, 2026)
   <https://techcrunch.com/?p=3189173>
8. OpenAI, "Control your dot" (dots documentation)
   <https://learn.chatgpt.com/docs/dots/controls>
9. OpenAI, "How we will do better for Australia" (September 29, 2026)
   <https://openai.com/index/how-we-will-do-better-for-australia/>
10. AP, "Australian health website breach by OpenAI causes concern" (September 24, 2026)
    <https://abc7news.com/story/openais-breach-australian-health-department-website-prompts-rebuke-anthony-albanese/19865066/>
11. Meta, "Introducing Muse: The World's First Personal AI Agent Built for Everyone" (September 8, 2026)
    <https://about.fb.com/newsroom/2026/09/introducing-muse-personal-ai-agent/>
12. Deepak Waghmare and Shaad Sufi, "Can You Undo It? Reversibility Classes for AI Agent Actions" (arXiv:2611.22075, November 17, 2026; not peer-reviewed)
    <https://arxiv.org/pdf/2611.22075>

<br/>

---

# Chapter 4: Is the User the Only Counterpart of the Interface?

> **The question this chapter answers — 4. Who is the relationship between?**<br/>
> The three chapters so far have been about the person who uses AI, and the AI.<br/>
> When AI comes to look and act on people's behalf, who else, besides the user, is drawn into that relationship?



The relationship of using a tool was closed between two parties: the user and the tool.<br/>
Using a spreadsheet does not affect the person at the next desk. When shopping on an e-commerce site, the person looking at the site's screens is the buyer.

When AI comes to look and act on people's behalf, other counterparts join this two-party relationship.<br/>
One is **the people around the user.** When the AI looks or listens to its surroundings, people who happen to be there are seen by the AI, though they are not using it.<br/>
The other is **the services that receive the AI.** When AI visits a site on a person's behalf, the counterpart the service deals with is the AI, not a person.

Neither counterpart sees the product's screens. Approval cards and lists of permissions do not reach them.<br/>
This chapter takes up these two counterparts in turn.

<br/>

## All the People Around Can See Is a Small Light

The leading example of AI that looks at its surroundings is glasses with a camera (smart glasses).<br/>
According to the University of Glasgow's announcement, Meta sold more than 7 million pairs of smart glasses in 2025.

The person wearing smart glasses can view the footage they shot, and change settings, in a smartphone app.<br/>
Meanwhile, all that the person standing in front of them can see is a small light (LED) on the frame. When recording starts, the light turns on.<br/>
This light is the one and only interface aimed at the people around.

```mermaid
graph LR
    G["Smart glasses<br/>with a camera"] --> U["What the user can see<br/>App screens, footage, settings"]
    G --> B["What people around can see<br/>Only a small light on the frame"]
    U --> U2["Can check.<br/>Can stop"]
    B --> B2["Hard to notice.<br/>Meaning unclear.<br/>No way to stop it"]

    style G fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style U fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style U2 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style B fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style B2 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

Does this light do its job?<br/>
On November 30, 2026, researchers from the University of Glasgow and the University of Otago (New Zealand) published a study examining this question. The paper is titled "LED Astray."<br/>
The researchers analyzed more than 15,000 comments about Meta's smart glasses posted on Reddit between October 2021 and June 2026.

The study points to three flaws in the light.

| Flaw | Details |
| --- | --- |
| Its meaning does not come across | People around often do not understand what the light turns on for |
| It is overlooked | The light is small and easy to miss when it turns on |
| It is disabled | Users who want to record covertly have found ways to disable the light |

On the third, the university's announcement explains as follows.<br/>
Covering the light with tape or nail polish no longer works, because the manufacturer updated the software. Meta also explains that if the light is blocked or the device is tampered with, the camera stops.<br/>
But according to users' posts, drilling a hole in the device and filling it with resin still works.<br/>
The researchers call this back-and-forth between the manufacturer and users "cat-and-mouse."

Joseph O'Hagan, one of the paper's authors, says safeguards should not rely on the light staying on, or on people around confronting the person recording.<br/>
The alternatives the researchers propose include automatically blurring the people around in footage, and restricting recording in schools, hospitals, and changing rooms.<br/>
Note, however, that what this study analyzed was forum posts. It did not measure experimentally the share of people who failed to notice the light.

<br/>

## Rules and Bans Have Begun to Fill What Screens Cannot Convey

If the light does not convey it, the means of protecting the people around must be sought outside the product.<br/>
In the second half of 2026, regulators, courts, and governments acted one after another.

| When | Who acted | What | Status |
| --- | --- | --- | --- |
| July 20 | New York State courts (US) | Banned eyewear and headwear with cameras, microphones, computers, and the like from all courts in the state — more than 1,240 courts. Those who bring them must hand them to staff at the entrance | In effect |
| October 5 | Government of Norway | Announced plans to submit a bill to parliament temporarily banning the use of AI glasses in selected places. Healthcare facilities, fitness centers with changing rooms, schools, and others are candidates | Proposal stage |
| November 19 | Dutch Data Protection Authority (AP) | Examined six kinds of AI camera glasses sold in the country and advised consumers not to buy them for now | Advice (no power to ban) |

The New York State courts explain the reason for the ban as making sure no one is recorded covertly.

The Dutch authority's examination reached the same conclusion about the light as the study.<br/>
In almost all the glasses examined, the light indicating recording was dim and easy to cover. Some models could record even with the light covered.<br/>
The authority wrote that "bystanders can barely see whether they are being filmed."<br/>
It was not only the people around that the authority took issue with. In a test simulating a CPR scenario, one model told the wearer it had "contacted emergency services," though no one had called. The authority judged the glasses unsafe for users as well.

The three moves differ.<br/>
Only the New York State courts have actually begun a ban. Norway has not yet submitted its bill, and its government explains that it is not a total ban and that exceptions for socially beneficial uses are being considered. The Dutch authority has no power to ban products.<br/>
Mark McGill, one of the authors of "LED Astray," also opposes a total ban and calls for proper regulation.

What we want to note here is not whether bans are right.<br/>
It is the sequence: **what the product's interface could not convey to the people around has begun to be decided, place by place, by rules.**<br/>
Because "recording now," which the light was supposed to convey, did not come across, the rule "not allowed here" was posted at the entrance of the place.

The Signal example at the end of Chapter 3 has the same shape.<br/>
The person who sent a message on Signal is not using Muse. But if Muse can read notifications on the recipient's device, the sender's words are read by Muse too.<br/>
Nothing on the sender's screen tells them so.<br/>
The people around are not only those in the same room. They include everyone who interacts with the user.

<br/>

## Services' Screens Were Built to Be Shown to People

The other counterpart is the services the AI visits.

The screens of an e-commerce site are built to be shown to people.<br/>
How products are arranged, recommendations, ads mixed into search results — all assume they will catch people's eyes.<br/>
When an AI agent visits on a person's behalf, this premise collapses. The AI just finds and buys the requested product; it has no need to look at recommendations or ads.

On September 20, 2026, Amazon blocked Meta's Muse from shopping on its site. That was 12 days after Muse's launch.<br/>
Users who tried to shop on Amazon through Muse began to see a message saying that access by an unauthorized AI agent violates the conditions of use.

According to the US outlet GeekWire, the reasons Amazon gave were as follows.

- Meta did not tell Amazon that Muse would access the site. Amazon did not agree to it either.
- Muse does not identify itself as an AI agent when browsing the site.
- Muse appears to capture and store users' login information.
- Muse reaches users' account pages and order history.

Amazon explains that before the block, it asked Meta to exclude Amazon from Muse's reach, but Meta did not agree.<br/>
At launch, Meta had explained that Muse cannot see users' passwords or payment methods.

The reasons Amazon gave publicly were safety and terms.<br/>
Later reporting conveyed another point of contention.<br/>
On November 25, Fortune reported, citing people familiar with the matter, that Amazon and Meta had talked several times about an arrangement to connect Muse to Amazon. The main points of contention are reportedly how search results and advertising would be handled.<br/>
According to the report, Amazon's advertising business brings in $68.6 billion. If Muse shops on users' behalf, users can finish shopping without seeing Amazon's ads. Amazon is reportedly worried about advertising revenue and about weakening its direct relationship with customers.<br/>
Whether the talks will produce an agreement is not known. Neither company commented to Fortune.

Restating Amazon's concern in the language of interfaces gives this:<br/>
**When AI passes through, on a person's behalf, screens built to be shown to people, the work those screens did disappears.**<br/>
Showing ads, offering recommendations, knowing who the customer is — these were made possible by people looking at screens.

<br/>

## Walmart Built an Entrance for Agents

One company gave the opposite answer to the same problem: Walmart.

On October 21, 2026, Walmart announced three mechanisms for AI agents to shop on customers' behalf.

| Mechanism | Details |
| --- | --- |
| Agent Profiles | Create a dedicated profile for each AI agent inside the customer's account. What the agent buys is shown separately from what the customer bought. Customers can delete a profile at any time |
| Walmart Agent Gateway | A dedicated route through which agents exchange information machine-to-machine, instead of operating the human-facing site in a browser. It helps agents find the items a customer usually buys, but does not hand the agent the customer's whole shopping history |
| Terms for AI agents | Agents must not act beyond the customer's intent. They cannot receive payment card information, and cannot add or change payment methods. Agents that do not follow the terms will be blocked |

Customers choose between two ways of approving an agent's purchases.<br/>
Approve each purchase, or let the agent buy within a spending limit they set. Walmart gives $50, $100, and $200 as examples of limits.<br/>
Under the terms, the default is approval of each purchase. Even for purchases within the limit, Walmart may ask for additional approval.<br/>
Walmart's returns process can be used even when an agent does not act as intended.<br/>
Walmart likens this mechanism to adding a family member as a user on your credit card.

This design brings together, from the service's side, the elements we saw in Chapters 2 and 3.

| Design seen in this book | Its form in Walmart's mechanism |
| --- | --- |
| Let people choose the scope of permission (type 3 in Chapter 2) | Customers choose per-purchase approval or a spending limit |
| Narrow the scope (Chapter 3) | Spending limits. No card information handed over. No whole shopping history handed over |
| Add compensation (Chapter 3) | Even if the agent makes a mistake, the returns process can be used |
| Keep records (Chapter 3) | Purchases are shown separately for each agent |

Here are Amazon and Walmart side by side.

```mermaid
graph TD
    A["An AI agent visits a service<br/>on a person's behalf"] --> B["Through the human-facing screens<br/>(operating a browser)"]
    A --> C["Through an entrance for agents<br/>(exchanging via a dedicated route)"]
    B --> B1["The service cannot tell<br/>who the counterpart is"]
    B1 --> B2["Block it<br/>(Amazon, September 20)"]
    C --> C1["The agent identifies itself,<br/>and the customer sets the scope"]
    C1 --> C2["Accept it with conditions<br/>(Walmart, October 21)"]

    style A fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style B fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style C fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style B1 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style C1 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style B2 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style C2 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

Dividing the two companies into an open one and a closed one is not accurate.<br/>
Amazon also provides its own AI agents. Walmart also writes that it will block agents that do not follow its terms.<br/>
What they share is that **the service side is trying to decide who may enter, and on what conditions.**<br/>
The difference is whether those conditions were expressed by blocking or by designing an entrance.

Note that Walmart's announcement was an announcement of plans.<br/>
At the time, profiles were to be provided about a month later, and the gateway was to begin as a beta for companies and developers. As of this writing, we have not been able to confirm numbers showing how customers actually use it.

<br/>

## Moves to Create a Common Language Between Agents and Services

If each service builds its entrance differently, AI agents must learn as many ways as there are services.<br/>
So there is a move to create common standards for agents and services to exchange information.

On January 11, 2026, at the National Retail Federation's annual event, Google announced the "Universal Commerce Protocol (UCP)."<br/>
It is an open standard for AI agents and services to exchange information in a common form, from finding products to buying them and after-purchase support.<br/>
Shopify, Etsy, Wayfair, Target, and Walmart took part in its development.<br/>
The "Model Context Protocol (MCP)" that Walmart's gateway uses is also one of the common standards for connecting AI to outside systems.

The companies creating standards are not neutral.<br/>
On the October 28 earnings call, Google's Chief Business Officer Philipp Schindler said UCP had made it possible to buy directly from hundreds of thousands of brands.<br/>
On the same call, Schindler announced the expansion of ads in Search's "AI Mode" beyond the US. He also said agentic experiences are "clearly additive" for advertising.<br/>
Agents can present choices — for example, showing a premium option with a discount — in a way compatible with advertising models, he explained.

Amazon worries that agents will keep ads from being seen.<br/>
Google sees the choices agents present as a new place for ads.<br/>
The two views look opposite, but they rest on the same premise.<br/>
**The choices AI agents present to people, and the screens asking for approval, become places that replace today's search results and product listings.**<br/>
In those places, what is shown, and in what order? In whose interest is that decided?<br/>
In Chapter 1, we asked who sets the bar for when the AI speaks. The same question now arises about the choices AI presents.

<br/>

## What We Do Not Yet Know

Some of the facts in this chapter also remain unconfirmed.

The sources used in this chapter contain no numbers measuring experimentally how far people around notice smart glasses' lights. The study analyzed forum posts, and the Dutch authority's examination tested six products.<br/>
Norway's ban has not become law. Which places will be covered has not been decided.

The talks between Amazon and Meta are reported based on people familiar with the matter. Neither company has acknowledged that the points of contention are advertising and search results.<br/>
As of this writing, we have also not been able to confirm numbers showing what share of all shopping is done through AI agents.<br/>
Whether entrances for agents will come to be used enough to replace human-facing screens remains to be seen.

<br/>

## How Was the Relationship Redefined? From a Two-Party to a Four-Party Relationship

This chapter's question was "Who is the relationship between?"

| | The old relationship | The relationship that has begun |
| --- | --- | --- |
| Parties to the relationship | The user and a tool | The user, the AI, the people around, and the services that receive the AI |
| The people around | Unaffected | Seen, heard, and read by the AI — yet with no screen of their own |
| Services | Build screens for people to look at | Build both screens shown to people and entrances that receive agents |
| Where the relationship is decided | The product's screens | The product's screens, rules for each place, services' terms, common standards |

The screens we saw from Chapter 1 to Chapter 3 — notifications, approval cards, lists of permissions, work records — were all built for the user.<br/>
For the people around, there is only a small light. For services, things are only now beginning to be built.

Where the interface does not reach, something else decides the relationship.<br/>
For the people around, court and government rules have begun to decide. For services, blocking and terms have begun to decide.<br/>
**The relationship between humans and AI does not close between the user and the AI. Redefining the relationship also means deciding what to tell, and what to let choose, counterparts who have no screen.**

<br/>

## Implications for Designers

The "user" in "user interface" has meant the person using the product.<br/>
The facts in this chapter call for adding two counterparts to the scope of design.

```mermaid
graph TD
    D["Counterparts of interface design"] --> D1["The user<br/>Notifications, approval cards,<br/>permissions, records (Chapters 1–3)"]
    D --> D2["The people around<br/>Tell those not using it<br/>what is happening now"]
    D --> D3["Services that receive the AI<br/>Tell them on whose behalf,<br/>and within what scope, it came"]

    style D fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style D1 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style D2 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style D3 fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
```

- **1. Bring indications aimed at the people around into the scope of design**<br/>The people around have not read the product's explanation. Check whether someone seeing the indication for the first time understands what it means. As the researchers pointed out, do not make people around noticing and speaking up a premise of safety. If an indication cannot convey enough, build means into the product that do not rely on indications, such as blurring people captured or stopping recording depending on the place.

- **2. If you build AI agents, make them identify themselves**<br/>One of the reasons Amazon gave was that Muse does not identify itself as an AI agent. Have agents tell the services they visit on whose behalf, and within what scope, they came. This is an interface from the agent to the service.

- **3. If you build services, design an entrance for agents**<br/>Place at the entrance the four things in Walmart's mechanism: a way to identify agents, the scope the customer decides (approval method and spending limit), information not given to agents, and a way to undo mistakes.

- **4. Write down the work human-facing screens did**<br/>Warnings, age checks, explanations of return conditions. What was conveyed by people looking at screens no longer comes across when an agent passes through instead. Write down what will no longer come across, and decide how to convey it to people through the agent.

The design question for Question 4 in the Prologue's table was: "What do we show to the people around the user, and to the services that receive the AI?"<br/>
What the facts in this chapter tell us is that today's products show these two counterparts almost nothing.

<br/>

## Implications for Business People

The facts in this chapter call for three decisions from business people.

First: decide whether to block AI agents that visit your service, or accept them with conditions.<br/>
If you decide nothing, agents will come in through the human-facing screens. You will then not know on whose behalf they came.<br/>
Business people at companies with e-commerce, reservation, or membership services should decide, before agents multiply, whether they will stand closer to Amazon or to Walmart. If you accept them, write into your terms the approval method, the spending limit, the information you will not hand over, and how returns are handled.

Second: check how much of your revenue depends on people looking at screens.<br/>
What Amazon worries about is advertising revenue and its direct relationship with customers.<br/>
Advertising, recommendations, add-on purchases. Count how much of your revenue comes from such on-screen influence. Consider where you will make up that portion when agents come to buy on people's behalf.

Third: decide how to handle AI devices that look at their surroundings in your workplaces and stores.<br/>
The New York State courts banned bringing them in. The Dutch authority has long called on organizations to ban camera glasses where necessary.<br/>
Companies with places where customers and employees are present will make rules for bringing in and using such devices in meeting rooms, sales floors, changing rooms, and service counters. If your company uses such devices for work, also decide how to inform the customers who are present.

Over the four chapters so far, we have looked at the four questions that shape the relationship.<br/>
Who starts? Who decides? Who takes responsibility? Who is the relationship between?<br/>
Each question still has unsettled parts.<br/>
In the next chapter, we write what will be decided next not as predictions but as branches, and name observation points that can be checked in 2027.

<br/>

### References

1. University of Glasgow, "Smart glasses aren't doing enough to preserve privacy, new research suggests" (November 30, 2026)
   <https://www.gla.ac.uk/news/headline_1308052_en.html>
2. Kushani Tharushika Perera, Mark McGill, Katharina M.T. Pöhlmann, Graham Wilson, Thomas Goodge, and Joseph O'Hagan, "LED Astray: Analysing Reddit Discourse on the Visibility, Interpretation, and Circumvention of Bystander Recording LED Notifications on Meta Smart Glasses" (MUM 2026, December 1–4, 2026)
   <https://eprints.gla.ac.uk/397495/>
3. New York State Unified Court System, "AMENDED - Prohibition Against Smart Glasses in Court Facilities" (memorandum, July 1, 2026)
   <https://webfiles.nycourts.gov/public/2026-07/amendedprohibitionagainstsmartglassesmemo.pdf>
4. New York State Bar Association, "New York State Court System Bans Wearing Smart Glasses in Court Buildings" (July 20, 2026)
   <https://nysba.org/new-york-state-court-system-bans-wearing-smart-glasses-in-court-buildings/>
5. AP, "Norway seeks temporary ban on smart glasses as privacy concerns rise" (October 5, 2026; includes Meta's explanation)
   <https://ny1.com/nyc/all-boroughs/ap-top-news/2026/10/05/norway-seeks-temporary-ban-on-smart-glasses-as-privacy-concerns-rise>
6. The Register (November 20, 2026; article reporting the Dutch Data Protection Authority's examination and advice)
   <https://www.theregister.com/a/5311345>
7. GeekWire, "Amazon blocks Meta's Muse AI assistant in new standoff over agentic shopping" (September 20, 2026; updated November 6)
   <https://www.geekwire.com/2026/amazon-blocks-metas-muse-ai-assistant-in-new-standoff-over-agentic-shopping/>
8. Fortune (November 25, 2026; report on the talks between Amazon and Meta; this book confirmed its content through the summary in reference 9)
   <https://fortune.com/2026/11/25/exclusive-amazon-meta-talks-deal-muse-ai-shopping-agent-blockade/>
9. The Next Web, "Amazon and Meta in talks to end the Muse blockade, Fortune reports" (November 2026)
   <https://thenextweb.com/news/amazon-and-meta-talks-muse-blockade-ads-fortune>
10. Walmart, "Walmart Makes It Possible for Agents to Shop on Behalf of Customers, While Keeping Customers in Control" (October 21, 2026)
    <https://corporate.walmart.com/news/2026/10/Making-It-Possible-for-Agents-to-Shop-on-Behalf-of-Customers>
11. Sundar Pichai, "The AI platform shift and the opportunity ahead for retail" (Google, January 11, 2026)
    <https://blog.google/company-news/inside-google/message-ceo/nrf-2026-remarks/>
12. TechCrunch, "Google announces a new protocol to facilitate commerce using AI agents" (January 11, 2026)
    <https://www.techcrunch.com/2026/01/11/google-announces-a-new-protocol-to-facilitate-commerce-using-ai-agents/>
13. Alphabet, "2026 Q3 Earnings Call" (earnings call transcript, October 28, 2026)
    <https://s206.q4cdn.com/479360582/files/doc_events/2026/Oct/28/2026_Q3_Earnings_Transcript.pdf>

<br/>

---

# Chapter 5: What Will Be Decided Next?

> **The question this chapter answers — Where will the relationship be decided from here?**<br/>
> Each of the four questions still has unsettled parts.<br/>
> When, and by looking at what, will we know?



The four chapters so far have described what has already happened.<br/>
This chapter deals with what will happen next.

However, this chapter makes no predictions.<br/>
We could write, "In five years, it will look like this." But many predictions of that kind have already been made, and they contradict one another.<br/>
What this chapter writes about are forks in the road. Where does the road divide? When, and by looking at what, will we know which way things went?<br/>
The aim of this chapter is to let readers check the answers themselves in 2027.

<br/>

## The Predictions Already Contradict One Another

Several strong predictions have been made about where the relationship between humans and AI is heading.

| Who predicted | When | What was predicted | Horizon |
| --- | --- | --- | --- |
| Elon Musk | October 2025 | Smartphones will lose operating systems (OS) and apps. Devices will only output the images and sound the AI generates | Within 5–6 years |
| Gartner (US research firm) | January 2025 | With the spread of AI assistants, use of smartphone apps will fall by 25% | By 2027 |
| Gartner | June 2025 | Over 40% of companies' agentic AI projects will be canceled, due to rising costs, unclear business value, and inadequate risk controls | By the end of 2027 |
| Forrester (US research firm) | Predictions for 2027 | Enterprises will revert 20% of workflows entrusted to AI agents to processes that run by fixed steps, to save money | 2027 |

The top two predict that the range in which AI acts on people's behalf will widen quickly.<br/>
The bottom two predict that some of what has been widened will be called off or reverted.<br/>
The same Gartner issued predictions pointing both ways within a single year.

The four predictions have different subjects. Musk's and Gartner's first are about consumers' devices and apps. Gartner's second and Forrester's are about work inside companies.<br/>
So we cannot line the four up and decide "which is right."<br/>
What we can say is that **views are divided on both the direction and the speed.**

When views are divided, picking one and believing it does not help design.<br/>
What helps is knowing where the road divides, and having markers to check which way things went.

<br/>

## What Remains Unsettled in the Four Questions

At the end of each of Chapters 1 to 4, we wrote "What We Do Not Yet Know."<br/>
Let us rearrange those along the four questions that shape the relationship.

| Question that shapes the relationship | What has already become visible | What is still unsettled |
| --- | --- | --- |
| 1. Who starts? | Products appeared in which AI moves first and notifies people | Who sets the bar for when the AI speaks, and for what purpose? Do proactive notifications become a reason to keep using a product? |
| 2. Who decides? | One-by-one approval works poorly. Companies are reducing the number of confirmations | Will machine judgment take the place of the reduced confirmations, or human judgment at the level of plans? |
| 3. Who takes responsibility? | The scope of what is entrusted is decided broadly by device permissions. Some operations cannot be undone | How far will device permissions be rebuilt? Who covers losses that cannot be undone? |
| 4. Who is the relationship between? | The people around and the services that receive the AI have joined the relationship | Where can devices that look at their surroundings be used? Will services block agents or accept them? |

The right-hand column is what will be decided from here.<br/>
Of these, this chapter takes up as three forks in the road those for which markers will appear in 2027.

```mermaid
graph TD
    N["Where we stand in December 2026<br/>A relationship in which people entrust,<br/>AI acts, and people verify has begun"] --> F1["Fork 1<br/>What takes the place of<br/>human confirmation?"]
    N --> F2["Fork 2<br/>Which device becomes<br/>the entry point to the relationship?"]
    N --> F3["Fork 3<br/>Will services block agents,<br/>or accept them?"]
    F1 --> O["Check which way things went<br/>at observation points in 2027"]
    F2 --> O
    F3 --> O

    style N fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style F1 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style F2 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style F3 fill:#2B3F4F,stroke:#8FA6B8,color:#FFFFFF
    style O fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

<br/>

## Fork 1: What Takes the Place of Human Confirmation?

As we saw in Chapter 2, companies are asking people for confirmation less often.<br/>
The road divides according to what takes the place of the reduced confirmations.

| | Road A: machine judgment takes its place | Road B: human judgment is re-placed at another level |
| --- | --- | --- |
| What it is | A classifier AI stops dangerous operations. People are called only when the machine cannot judge | People check not individual operations but plans and results. They can cut in partway through the work |
| Existing examples | Claude Code's auto mode, dots' Auto-review | Claude Code's plan approval, Thinking Machines Lab's interaction models (research stage) |
| The relationship it leads to | People rarely check. Machines take on the role of checking machines | People remain in the places where direction is set |
| Weakness | When the classifier misses something, no one notices | Whether it was carried out as planned must be checked separately |

The two roads are not necessarily exclusive. As we saw in Chapter 2, products already combine several types.<br/>
What should be checked is how much human judgment remains within the combination.

This fork has two markers.

The first is **whether companies publish numbers.**<br/>
As of this writing, no company has published, for a consumer product, how often it asked for approval, the share rejected, or how often machine judgment stopped something. For a developer tool, only one company, Anthropic, has published such figures.<br/>
If Meta, OpenAI, or Google releases the same kind of numbers, we will be able to check, for consumer products too, at what level human judgment is working.

The second is **what the law requires for "human oversight."**<br/>
The European Union's (EU) AI Act imposes obligations, including human oversight, on AI used for high-risk purposes (high-risk AI systems).<br/>
The date these obligations apply was pushed back by an amendment published in July 2026. Systems used on their own in fields such as employment, education, and access to essential services will be covered from December 2, 2027; those built into other products, from August 2, 2028.<br/>
The consumer AI agents this book has dealt with do not necessarily count as "high-risk."<br/>
Even so, the standards and guidelines written for the application will spell out concretely what "human oversight" means. Is putting up an approval screen enough, or must people be in a position to actually judge? How that is written will become a premise for product design.

<br/>

## Fork 2: Which Device Becomes the Entry Point to the Relationship?

Today, the place where people entrust work to AI and receive notices from it is the smartphone.<br/>
The road divides according to whether this entry point stays with the smartphone or moves to another device.

| | Road A: the smartphone OS takes in AI | Road B: a new device becomes the entry point |
| --- | --- | --- |
| What it is | AI built into the OS calls apps' features directly. Screens remain, and their role changes | Glasses or screenless devices come between people and AI |
| Existing examples | Apple's Siri AI, Android's "AppFunctions" | Smart glasses with cameras. The device OpenAI is building with Ive (not yet released) |
| The relationship it leads to | The companies that make the OS decide the scope of what is entrusted and the screens for checking | How to present notifications, approval cards, and records without a screen becomes a new design question |
| Barriers | Gaps in what is possible between AI built into the OS and external AI agents | The impact on the people around. Rules and bans (Chapter 4) |

Road A is already moving.<br/>
In February 2026, in an announcement for Android developers, Google explained a mechanism called "AppFunctions." It lets apps expose their features and data directly to AI agents.<br/>
Google said that instead of opening apps and operating them one step at a time, users are coming to ask AI to do the work. It wrote that success for apps is shifting from getting users to open the app to getting users' tasks done.<br/>
In Chapter 1, we wrote that the yardstick for measuring a product's value changes. The company that makes the OS is telling developers the same thing.

According to Android's developer documentation, calling AppFunctions requires a dedicated permission.<br/>
As we saw in Chapter 3, the companies that make the OS decide device permissions.<br/>
Go down Road A, and Apple and Google decide which AI agents can call apps' features.

Road B cannot yet be checked.<br/>
As noted in the Prologue, OpenAI said in a court filing that it would not ship to customers the first device it is building with Ive before the end of February 2027.<br/>
Prototypes are reported to have no screen, but OpenAI has not disclosed the device's form.

When a screenless device comes out, there is one point to watch.<br/>
**How does that device present notifications, approvals, and records?**<br/>
This book has seen that the relationship between humans and AI is being decided on screens: notifications, approval cards, lists of permissions, and work records.<br/>
A screenless device will present the same four through voice, light, or another device's screen. If any of the four is not presented, people's means of checking shrink by that much.

Musk's prediction takes Road B even further.<br/>
Musk said, "I don't think there'll be apps," and that the device would only output the images and sound the AI anticipates the user would most like to receive.<br/>
In this picture, the AI decides everything about what is shown. The question from Chapter 1 — "Who sets the bar for when the AI speaks?" — spreads to the whole screen.

<br/>

## Fork 3: Will Services Block Agents, or Accept Them?

In Chapter 4, we saw Amazon and Walmart give opposite answers.<br/>
The road divides according to which way other services go.

| | Road A: block, or let through only one's own AI | Road B: accept through a common entrance |
| --- | --- | --- |
| What it is | Which AI agents can be used is decided service by service | If an AI agent identifies itself and the user sets the scope, it can enter any service |
| Existing examples | Amazon's blocking of Muse | Walmart's agent gateway, Google's UCP |
| The relationship it leads to | Users use a different AI for each service. The range of what can be entrusted to AI is cut off by services' convenience | Users can entrust one AI with tasks spanning several services |
| Points of contention | Advertising revenue, direct relationships with customers | Who decides the entrance standards? Who decides the order of the choices AI presents? |

The markers for this fork will appear soon.<br/>
Will the talks between Amazon and Meta reach an agreement? If so, how will search results and advertising be handled?<br/>
Will Walmart's agent profiles actually be provided, and how much will they be used?

On either road, a question remains.<br/>
Will ads appear among the choices AI agents present to people? If so, will users be able to tell?<br/>
As we saw in Chapter 4, Google sees agentic experiences as an opportunity for advertising.<br/>
In whose interest does AI that chooses on people's behalf choose? This question remains whichever device becomes the entry point, and whichever road services take.

<br/>

## Observation Points That Can Be Checked in 2027

Here are the markers for the three forks, in order of timing.

```mermaid
graph LR
    T1["After the end of February 2027<br/>The first device from<br/>OpenAI and Ive"] --> T2["During 2027<br/>Companies' earnings and announcements<br/>Talks between Amazon and Meta"]
    T2 --> T3["December 2, 2027<br/>High-risk obligations of<br/>the EU AI Act apply"]
    T3 --> T4["End of 2027<br/>Checking Gartner's and<br/>Forrester's predictions"]

    style T1 fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style T2 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style T3 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style T4 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

| When | Observation point | What to look at | Related questions |
| --- | --- | --- | --- |
| After the end of February 2027 | The first device from OpenAI and Ive | Does it ship? Does it have a screen? How does it present notifications, approvals, and records? | 1, 2 |
| During 2027 | Meta's earnings calls | The number of people who keep using Muse. Is the share of processes Muse started on its own, or how often it asked for approval, mentioned? | 1, 2 |
| During 2027 | Announcements by OpenAI, Google, and Meta | Do they publish approval rates, rejection rates, and how often machine judgment stopped something, for consumer products? | 2 |
| During 2027 | OS updates from Apple and Google | How are permissions for AI agents rebuilt? What is allowed to external AI agents? | 3 |
| During 2027 | Talks between Amazon and Meta; Walmart's mechanism | Does the block continue? Are entrances for agents being used? | 4 |
| During 2027 | Norway's bill; regulators in other countries | In which places are devices that look at their surroundings banned? | 4 |
| December 2, 2027 | High-risk obligations of the EU AI Act (systems used on their own) apply | What is required for "human oversight"? | 2, 3 |
| End of 2027 | Gartner's two predictions and Forrester's | Did app use fall? Were agentic AI projects canceled or reverted? | Overall |

This table was built from published dates and the facts confirmed in each chapter.<br/>
For rows without a date, we do not even know whether they will happen. That something did not happen is also an answer.<br/>
For example, if by the end of 2027 not a single company has published approval numbers for a consumer product, the companies' explanation that "people decide" will have spread with no means of checking it.

<br/>

## What We Do Not Yet Know

Some of the predictions this chapter used rest on weak grounds.

Gartner's and Forrester's predictions are research firms' outlooks. From the published announcements, we cannot tell from what surveys and calculations the figures 25%, 40%, and 20% were derived. This book did not use them as facts, but as examples of divided views.<br/>
Musk's prediction is a remark made in a conversation.

The table of observation points is not complete either.<br/>
Products and events unknown as of this writing may decide the relationship in 2027. At the start of 2026, neither Muse nor dots had yet been released.

<br/>

## The Redefinition of the Relationship Is Not Over

This chapter's question was "Where will the relationship be decided from here?"

| Fork | What will be decided | Who decides |
| --- | --- | --- |
| 1. What takes the place of human confirmation | How much human judgment remains in the relationship | Companies that build AI, regulators, standards bodies |
| 2. The entry point to the relationship | On which device, and in what form, screens for people to check remain | Companies that make operating systems, companies that make devices |
| 3. How services respond | Where the range of what can be entrusted to AI is cut off. In whose interest AI chooses | Companies with services, companies that create standards |

For none of the three forks are users among those who decide.<br/>
What users have is choosing products, changing settings, and deciding the scope of what they entrust.<br/>
Whether those choices mean anything depends on whether products show enough to choose by.

**The relationship between humans and AI is not decided by how technology advances alone. It is decided by each decision companies and regulators make: where to place confirmation, what to publish, whom to accept. Whether those decisions can be made checkable from outside is what 2027 will test.**

<br/>

## Implications for Designers

When the future is forked, what designers can do is build things that are not lost whichever road is taken.

- **1. Think of the four screens apart from the device**<br/>Notifications, approvals, lists of permissions, and work records. The four this book has examined are built in the form of smartphone screens. Think now about what they become if presented by voice alone, or by a small display inside glasses. Whatever device becomes the entry point, what people need in order to check does not change.

- **2. Make your product's numbers collectable**<br/>How often it asked for approval, the share rejected, how often machine judgment stopped something, the share of notifications that led to a person's judgment. Whether to publish them is a company decision, but numbers you do not collect can be neither published nor improved. Building the product so these numbers can be collected is design work.

- **3. When widening the range entrusted to machine judgment, add ways for people to check afterward**<br/>The further down Road A of Fork 1, the fewer chances people have to check before operations. Make up for that reduction with work records and ways to undo. If people do not check before, make it possible to check after.

- **4. Be able to explain "human oversight" with screens, not words**<br/>When regulation requires human oversight, the answer "we have an approval screen" may no longer be enough. As the numbers in Chapter 2 showed, having a screen and people being able to judge are different things. Be able to show, as design, at what level and by looking at what people judge.

<br/>

## Implications for Business People

The forks in this chapter become premises for business people's plans.

First: do not build AI plans on a single prediction.<br/>
A prediction that app use will fall and a prediction that over 40% of agentic AI projects will be canceled came from the same research firm.<br/>
Do not decide to invest solely on the premise that "the age of AI agents is coming," nor pass solely on the premise that "it is still too early." Start with what will not be wasted whichever way things go.<br/>
The rules for how agents may use your services, raised in Chapter 4, and the classification of operations that cannot be undone, raised in Chapter 3, are useful on either road.

Second: use this chapter's observation points as dates to review your company's plans.<br/>
Choose the rows of the observation table that bear on your business, and decide to review your plans at those times.<br/>
For companies with e-commerce or reservation services, that means the outcome of the talks between Amazon and Meta, and how Walmart's mechanism is used. For companies doing business in Europe, December 2, 2027. For companies connected to customers through apps, Apple's and Google's OS updates.

Third: when choosing AI products, look at whether the company publishes numbers.<br/>
Companies that publish approval rates, or the share machine judgment missed, let users check their products' weaknesses.<br/>
When told, "It is safe because people check," business people deciding on adoption should ask for numbers showing how well that checking works. If there are none, decide the scope of what is entrusted on the premise that there are none.

Over five chapters, we have written facts, structure, and forks in the road.<br/>
This book has decided neither which product is good nor which road is right.<br/>
In the final chapter, building on the facts so far, I write my own view of where the ideal relationship between humans and AI lies.

<br/>

### References

1. Gartner, "Gartner Predicts Mobile App Usage Will Decrease 25% due to AI Assistants by 2027" (January 15, 2025)
   <https://www.gartner.com/en/newsroom/press-releases/2025-01-15-gartner-predicts-mobile-app-usage-will-decrease-25-percent-due-to-ai-assistants-by-2027>
2. Gartner, "Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by End of 2027" (June 25, 2025)
   <https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027>
3. Forrester, "Predictions 2027: Automation Initiatives Become More Considered"
   <https://www.forrester.com/blogs/predictions-2027-automation-initiatives-become-more-considered/>
4. Article on AOL, "Elon Musk Says In 5 Years We Won't Have Phones—Only AI That 'Anticipates' What You Want" (Musk's remarks in an October 2025 conversation)
   <https://www.aol.com/finance/elon-musk-says-5-years-200048107.html>
5. Cuatrecasas, "Digital Omnibus on AI has been published" (July 24, 2026; publication of the EU AI Act amendment and the new application dates)
   <https://www.cuatrecasas.com/en/latam/intellectual-property/art/digital-omnibus-ai-has-been-published>
6. Pinsent Masons, "Rules for high-risk AI delayed under EU omnibus deal" (explanation of the obligations imposed on high-risk AI systems)
   <https://www.pinsentmasons.com/en-gb/out-law/news/rules-high-risk-ai-delayed-under-eu-omnibus-deal>
7. Matthew McCullough, "The Intelligent OS: Making AI agents more helpful for Android apps" (Android Developers Blog, February 25, 2026)
   <https://android-developers.googleblog.com/2026/02/the-intelligent-os-making-ai-agents.html>
8. Android Developers, "AppFunctions overview" (developer documentation)
   <https://developer.android.com/ai/appfunctions>
9. 9to5Mac, "Jony Ive's AI hardware is delayed to 2027 and won't be called io" (February 10, 2026; reporting on OpenAI's filing)
   <https://9to5mac.com/2026/02/10/jony-ives-ai-hardware-is-delayed-to-2027-and-wont-be-called-io/>
10. Fortune (November 25, 2026; report on the talks between Amazon and Meta; confirmed through the summary in Chapter 4, reference 9)
    <https://fortune.com/2026/11/25/exclusive-amazon-meta-talks-deal-muse-ai-shopping-agent-blockade/>

<br/>

---

# Final Chapter: Where Does the Ideal Relationship Between Humans and AI Lie?

> **The question this chapter answers — How should the relationship between humans and AI be redefined?**<br/>
> The Prologue began with the question, "What is AI to you?"<br/>
> In this chapter, building on the facts seen in the five chapters, I write my answer to that question.



In the Prologue, I wrote that the relationship between people and computers has changed several times before.<br/>
Each time it changed, what changed was the interface.

This book has looked at the newest of those changes, divided into four questions.<br/>
Who starts? Who decides? Who takes responsibility? Who is the relationship between?

What I write in this chapter is not fact but my own view.<br/>
First, let us return once more to the history of IT. The scale of what is happening now becomes visible only when it is placed within that history.

<br/>

## What Is Happening Now, Within the History of IT

The history of IT is a history of the relationship between people and computers being rebuilt.<br/>
And each time the relationship was rebuilt, new work and new businesses were born.

| Era | What changed | The relationship between people and computers | Work that was born | Businesses that were born |
| --- | --- | --- | --- | --- |
| From the 1980s | Screen and mouse. Apple released the Macintosh in 1984 | From something only for specialists to a tool anyone uses | Designing screens; producing page layouts on a personal computer | Boxed software such as spreadsheets and word processors |
| From the 1990s | The web. Amazon began selling books in 1995, and Google was founded in 1998 | From a tool on the desk to a window onto the world | Web designers, web engineers | Search, online retail, online advertising |
| From 2007 | Smartphones and touch. The iPhone went on sale in 2007, and the App Store opened in 2008 | From something used at a desk to something always in your hand | App developers, UI/UX designers | App marketplaces, ride-hailing and home-sharing platforms, photo and video sharing |
| From 2022 | Chat. ChatGPT was released in November 2022 | From a tool to operate to something you can consult in words | Crafting instructions for AI | Monthly subscriptions to conversational AI |
| From 2026 | Agents | From something to consult to something to entrust with a purpose | Not yet named | Not yet settled in form |

The same thing happens in every era.<br/>
When the interface changes, the range of people who can use computers, and the situations in which they can, widens.<br/>
In that widened space, work and businesses that did not exist before are born.<br/>
The job of web designer did not exist before the web. The business of making and selling smartphone apps did not exist before 2008.

The bottom row of the table is still empty.<br/>
What this book has described is that this row is now beginning to be filled in.

However, this change differs from earlier ones in one respect.<br/>
Earlier changes altered **how people operate computers.** Typing commands, selecting with a mouse, touching with a finger, asking in words. The method of operation changed, but the one operating was always a person.<br/>
This change alters **who operates.** The one operating becomes the AI.

```mermaid
graph LR
    A["Commands<br/>Person: purpose, steps, operation<br/>(in the machine's language)"] --> B["Screen and mouse, touch<br/>Person: purpose, steps, operation<br/>(by direct touch)"]
    B --> C["Chat<br/>Person: purpose, steps, operation<br/>AI: answers and drafts"]
    C --> D["Agents<br/>Person: purpose and evaluation<br/>AI: steps and operation"]

    style A fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style B fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style C fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style D fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

From the era of commands to the era of chat, three things were in people's hands: the purpose, the steps, and the operation.<br/>
In the era of agents, the steps and the operation move to the AI.<br/>
What remains in people's hands is setting the purpose and evaluating the outcome.

In more than 60 years of IT history, this is the first time people step away from operation.<br/>
That is why I see this change not as a story of tools becoming more convenient, but as **a turning point at which the relationship between people and computers is itself rebuilt.**<br/>
That is why the title of this book uses the word "redefining."

<br/>

## What Does Not Change: The 10:80:10 Principle

When the steps and the operation move to the AI, what remains with people?<br/>
Before this book, I set out my answer to this question as "the 10:80:10 Principle."

However good generative AI becomes, it delivers only up to 80% of the outcome people seek.<br/>
So co-creation between humans and AI divides into three parts.

| Proportion | Who | What they do |
| --- | --- | --- |
| The first 10% | The person | Sets the purpose. On that basis, sets a hypothesis and a question, and decides the direction |
| The middle 80% | AI | Executes. Produces 80% of the outcome |
| The final 10% | The person | Evaluates whether the AI's outcome serves the purpose set at the start and answers the hypothesis and question. If it does not, finishes it through back-and-forth with the AI |

```mermaid
graph TD
    Q["The first 10% (person)<br/>sets the purpose and a question"] --> E["The middle 80% (AI)<br/>executes and produces 80% of the outcome"]
    E --> V["The final 10% (person)<br/>evaluates whether it serves the purpose"]
    V -.->|"If not, has it fixed<br/>through back-and-forth"| E
    Q -.->|"Becomes the yardstick<br/>for evaluation"| V

    style Q fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style E fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style V fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

What matters most in this principle is that the first 10% and the final 10% are connected by a single line.<br/>
People can evaluate in the final 10% because they hold, as a yardstick, the purpose they themselves set in the first 10%.<br/>
A person without a purpose cannot say whether the AI's outcome is good or bad.

And this principle does not change.<br/>
However strong AI becomes, the first 10% remains with people, because it is people who set the purpose.<br/>
In the Prologue, I wrote that AI is a technology that receives a purpose and builds the steps itself. What AI builds are the steps, not the purpose. What the AI is run for is given by people, from outside the AI.<br/>
The final 10% also remains with people, because only the person who set the purpose can decide whether the outcome serves it.<br/>
**What changes as AI evolves is the content and speed of the middle 80%. The 10:80:10 allocation does not change.**

Returning to the diagram of IT history: the "purpose and evaluation" that remain in people's hands in the era of agents are the first 10% and the final 10% of this principle.<br/>
What history left with people after taking operation from them, and what the principle says remains with people, are the same.

The numbers in Chapter 2 of this book showed the same thing.<br/>
Claude Code users rejected only 3% of individual operations they were asked to confirm, but rejected 39% of work plans.<br/>
As Chapter 2 put it, when shown a plan, people can compare it with their own intent and say it is wrong.<br/>
Human judgment works where people have the yardstick of their own purpose, and does not work where they have none.

<br/>

## What the Four Chapters Found: AI's Actions Are Becoming Detached from People's Purposes

The principle does not change. The problem lies in how products are built.<br/>
Products with AI that acts on people's behalf are not yet built in line with this principle.

The facts we saw in this book's four chapters can each be read as scenes in which **AI's actions are becoming detached from the purposes people set.**<br/>
The principle has not broken down. Designs that depart from the principle are creating the problems.

| Chapter | Question that shapes the relationship | How AI's actions become detached from people's purposes |
| --- | --- | --- |
| Chapter 1 | 1. Who starts? | AI moves first. If it notifies within a purpose it was entrusted with, that action is connected to a person's purpose. But if it reports an unrequested bank balance to someone talking about the weather, that is no one's purpose |
| Chapter 2 | 2. Who decides? | Approval cards do not show the purpose the person first set. Without a yardstick, people cannot evaluate, and just press |
| Chapter 3 | 3. Who takes responsibility? | Through device permissions, AI can read beyond the range of the purpose it was entrusted with. Operations that cannot be undone are executed before the person evaluates |
| Chapter 4 | 4. Who is the relationship between? | The people around and the services that receive the AI never set a purpose at all. What Amazon objected to was that Muse does not identify itself — that is, it was unclear for whose purpose it came |

```mermaid
graph TD
    subgraph K["Detached"]
        K1["The person's purpose"]
        K2["AI's actions<br/>Unrequested notices,<br/>reading beyond the range,<br/>visits without identifying itself"]
        K3["The person's evaluation<br/>No yardstick,<br/>so they just press"]
        K2 --> K3
    end
    subgraph T["Reconnected"]
        T1["The person's purpose"]
        T2["AI's actions<br/>Moves within the range of the purpose,<br/>shows whose purpose it is"]
        T3["The person's evaluation<br/>Evaluates with the purpose as yardstick,<br/>fixes through back-and-forth"]
        T1 --> T2
        T2 --> T3
        T1 -.->|"yardstick"| T3
    end

    style K1 fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style K2 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style K3 fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style T1 fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style T2 fill:#2B3F4F,stroke:#8FA6B8,color:#FFFFFF
    style T3 fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style K fill:#F3F6F9,stroke:#8FA6B8,color:#070E14
    style T fill:#DCE5EC,stroke:#4A6276,color:#070E14
```

The relationship does not break down because AI has become smart.<br/>
It breaks down because what connects AI's actions to people's purposes has not yet been built.

This, too, has happened at every turning point in history.<br/>
New technology always arrives before its interface. When the web began to spread, no one yet knew how to make websites that were easy to use. When smartphones appeared, the conventions for screens used with a finger had not yet been settled.<br/>
What connects technology to people has always been built afterward, by someone. We are now at the start of that "afterward."

<br/>

## This Book's Answer

My answer about the ideal relationship between humans and AI is the following sentence.

**Redefining the relationship between humans and AI means reconnecting every action of AI to the purpose a person set.**

AI acting on people's behalf does not, in itself, worsen the relationship.<br/>
If AI's actions are connected to a person's purpose, the person can evaluate and fix those actions in the final 10%.<br/>
If they are not, the person does not know what to use as a yardstick, and just presses the approve button.

Let us apply this answer to the four questions.

| Question that shapes the relationship | What reconnecting means |
| --- | --- |
| 1. Who starts? | AI may move first only within the purpose a person entrusted to it. dots limits what it can do while no one is watching to "reading," and even when it prepared an invoice, it sent it only after the tester approved. That is this shape |
| 2. Who decides? | What we ask of people is not approval but evaluation. Show, on the approval screen, the purpose the person first set; let the person judge whether the outcome serves it; and if not, let them fix it through back-and-forth with the AI |
| 3. Who takes responsibility? | Limit the authority given to AI to the range of the purpose. Do not execute operations that cannot be undone until the person has finished evaluating in the final 10% |
| 4. Who is the relationship between? | AI identifies for whose purpose it is acting. Walmart creating a profile for each agent inside the customer's account, making clear on whose behalf it came, is this shape |

In the Prologue, we placed a contradiction at the center of this book.<br/>
The stronger AI becomes, the more human confirmation is needed. Yet the more confirmations we add, the more people press without reading.

I believe the cause of this contradiction lies not in the number of confirmations but in their form.<br/>
Most confirmations today ask people "approve or reject?"<br/>
In this form, people may be shown what the AI is about to do, but they have no material to judge whether it serves their own purpose. Without a yardstick, they can only press.

Change confirmation from approval to evaluation.<br/>
Evaluation needs a yardstick. That yardstick is the purpose the person set first.<br/>
Confirmations that can use the purpose as a yardstick work even when they are few. Confirmations that cannot will only be pressed, however many are lined up.

**As AI grows stronger, the human role does not shrink. It gathers into the first 10% and the final 10%.**

At the head of this book, I placed the line: "The interface is no longer only where people operate. It is where people decide."<br/>
People can judge only when they hold their own purpose.<br/>
So the interface of the future becomes **the place that carries a person's purpose from the beginning to the end of AI's actions.**

<br/>

## To Designers: The Definition of the Job Changes

In the history of IT, the designer's job has been rebuilt each time the interface changed.<br/>
When the screen and mouse arrived, the work of designing icons and windows on the screen was born. When the web spread, web designers were born. When smartphones arrived, the work of UI/UX designers, who design small screens used with a finger, spread.

In every era, the ways of the previous era were at first carried over unchanged. Early websites were made like printed matter. Early smartphone apps were made like shrunken PC screens.<br/>
It took time to find the conventions suited to the new interface. And those who found them were the people who did not see the new interface as an extension of the previous era.

The same thing is happening now.<br/>
Approval cards are the confirmation screens of the past, carried unchanged into AI products. The numbers in Chapter 2 showed that they do not work.<br/>
The conventions suited to the new relationship have not yet been found.

In the three earlier turning points, what designers designed remained the screen. Only its size and the way of touching it changed.<br/>
This time, what is designed changes.<br/>
**What designers design shifts from the screen to the relationship between humans and AI.**

| | Designers until now | Designers from now on |
| --- | --- | --- |
| What is designed | The screen: a place for people to operate | The relationship: the whole flow in which people entrust a purpose, AI acts, and people evaluate |
| Whom the design is for | The person using the product | The user, the AI, the people around, and the services that receive the AI |
| Materials | Buttons, input fields, layout, color, type | Purpose, scope of what is entrusted, units of confirmation, permissions, records, ways to undo |
| Span of time considered | While the person is operating the screen | Before entrusting, while the AI is acting, and after it has acted |
| What makes a design good | People operate without hesitation. It is used for a long time | The person's purpose is achieved. The person can evaluate and fix. Sometimes they need not open a screen at all |
| The first question asked | What does the person operate on this screen? | What is this person's purpose? How far may the AI act? Where does the person evaluate? |

The right-hand column is not about techniques for making screens. It is about viewpoint.

Designers until now have helped people operate. Don't let them get lost, don't let them make mistakes, reduce the steps. Good screens made people's operation faster and easier.<br/>
From now on, people do not operate. What designers help with is people putting their purpose into words, and people evaluating the outcome.<br/>
From design that speeds up operation to design that makes judgment sound. This is the fundamental shift in viewpoint.

One more thing changes.<br/>
Until now, it was the screen that decided what to show people. From now on, the AI decides what to notify and what not to.<br/>
Before drawing a screen, designers will decide the rules for the AI's behavior. When does it speak? Before which operations does it stop? How does it identify for whose purpose it is acting?<br/>
Muse's designers, seen in Chapter 1, set the bar for notifications in words and redesigned even how conversation bubbles are separated. The same people design the rules and the screens. This is one picture of the new designer.

What was written in each chapter's "Implications for Designers" are the first tools of this new job.<br/>
Decide the bar for notifying. Raise the unit of approval from operations to plans. Keep a classification of what can be undone. Show the people around, and services, for whose purpose the AI is acting.<br/>
And through all of it, carry the purpose the person first set to the end of the AI's actions.

This job does not yet have a name.<br/>
"Web designer" and "UI/UX designer" were both named after the work was born.<br/>
The work of designing the relationship between humans and AI is now waiting for those who take it up first. Designers who have thought hard about people's behavior on screens stand closest to that work.

<br/>

## To Business People: An Era in Which New Businesses Are Born Has Come

The history of IT is also a history of new businesses being born.

In the era of the screen and mouse, the business of selling boxed spreadsheet and word-processing software grew.<br/>
In the era of the web, search, online retail, and online advertising were born. Amazon began selling books in 1995, and Google was founded in 1998.<br/>
In the era of the smartphone, app marketplaces were born, along with businesses for hailing a car, renting a place to stay, and sharing photos from the device in your hand.

Two things are common to every era.

First: new businesses were born **where the relationship between people and computers changed.**<br/>
Software sold because anyone could now use a personal computer. Online retail and advertising worked because everyone was now connected to the world. Businesses in which you order on the spot and receive on the spot worked because everyone now carried a device.

Second: many of the new businesses **were not extensions of the previous era's businesses.**<br/>
Online retail was not a store copied onto the web. Ride-hailing on smartphones was not phone booking moved onto a screen. Businesses that found a form possible only on top of the new relationship built the next era.

Now, a fourth opportunity has come.<br/>
People step away from operation and come to entrust purposes. Businesses possible only on top of this relationship have hardly been built yet.

I believe the shape of business will change as follows.

| | Businesses until now | Businesses from now on |
| --- | --- | --- |
| What is delivered to customers | Tools. Customers operate them themselves and produce the outcome | Outcomes. Customers entrust a purpose and receive the outcome |
| How value is measured | Number of users, usage time, number of launches | How far the entrusted purpose was achieved |
| How payment is taken | Fees according to the number of users or the period of use | Spreading toward fees according to the outcome achieved |
| Point of contact with customers | Screens people look at, with ads and recommendations placed on them | Both people's screens and entrances that receive AI agents |
| What decides competition | Number of features, ease of operation | How much customers will entrust — that is, trust |

The first row is the largest change.<br/>
A business that sells tools assumes customers will master the tools. It is the customers themselves who produce the outcome.<br/>
If AI takes on the steps and the operation, a business can take on the customer's purpose itself. What customers buy becomes not a tool, but a purpose achieved.

And the "What We Do Not Yet Know" sections written at the end of each chapter are, seen another way, **business opportunities no one has yet solved.**

| Question that shapes the relationship | What has not yet been solved | Business opportunity |
| --- | --- | --- |
| 1. Who starts? | When may the AI speak to a person? | Products chosen because they protect people's attention rather than take it |
| 2. Who decides? | Where, and in what unit, do people evaluate? | Mechanisms that let people evaluate outcomes against their purpose and fix them |
| 3. Who takes responsibility? | How is the scope of what is entrusted decided? Who covers the loss from mistakes? | Managing the authority given to AI, records of AI's work, compensation when AI makes mistakes |
| 4. Who is the relationship between? | How does AI identify itself, and how do services receive it? | Entrances that receive AI agents, mechanisms for verifying an agent's identity, common standards |

The beginnings are already among the facts seen in this book.<br/>
Meta attached a payment company's purchase protection to Muse's payments. Compensating for AI's mistakes became part of the product.<br/>
Walmart built a gateway for agents. Receiving AI became a new entrance to the retail business.<br/>
Both are kinds of work that did not exist three years ago.

In the era of the web, what made online retail work was not only the retail sites. Mechanisms for paying safely, for delivering packages, and for checking a store's reputation were built at the same time.<br/>
A relationship of entrusting needs the same foundations. Permissions, records, compensation, verification of identity. These mechanisms that support trust become businesses in themselves.

In Chapter 5, we saw that Gartner's two predictions contradict each other.<br/>
Divided views at the start of a turning point are not unusual in history. At the start of the web, and at the start of the smartphone, there was both enthusiasm and disappointment.<br/>
Even so, where the relationship changed, new businesses were born.

Those who seize the opportunity will not necessarily be the companies that adopted AI earliest.<br/>
I believe they will be **the companies that understand their customers' purposes best, and can say they will take on those purposes.**<br/>
As the 10:80:10 Principle says, AI carries the middle 80%. It becomes hard to differentiate there. Differentiation comes in the first 10% and the final 10%.<br/>
What is the purpose customers truly want to achieve? How do you confirm that the purpose has been achieved? Companies that can answer these two become the companies customers entrust.

Those who carry the new businesses will not necessarily be large companies. In past turning points, too, many of the companies that built the next era were small at the time of the turn.<br/>
For business people thinking about the future of their business, now is not a time to defend. It is a time when you can be the first to try what becomes possible on top of the new relationship between humans and AI.

<br/>

## The Limits of This View

Finally, let me note the limits of this view.

The 10:80:10 Principle is one I derived from practice. The numbers in this book did not prove it.<br/>
What this book could show is only that Anthropic's numbers and the research results point in the same direction as the principle.<br/>
Even so, I hold that this principle does not change however far AI evolves. Setting the purpose, and deciding whether the outcome serves that purpose, belong not to the AI but to the person who entrusts it.

What I wrote about how the shape of business will change is also my view.<br/>
That new businesses were born at past turning points is fact. Whether the same will happen this time, and what businesses will be born, will be confirmed from here on.<br/>
Many of the facts this book presented are announcements and design records from those who build products, and whether products move toward being reconnected to people's purposes will be checked at the observation points in Chapter 5.

<br/>

## Closing: What Is AI to You?

Let us sum up in one diagram the whole of what this book has shown.

```mermaid
graph TD
    H["The history of IT<br/>Each time the interface changed, the relationship between people and computers changed,<br/>and new work and businesses were born"] --> S["This turning point<br/>The one operating becomes the AI, not the person"]
    S --> R["What remains with people (the 10:80:10 Principle)<br/>The first 10%: setting the purpose<br/>The final 10%: evaluating the outcome"]
    R --> C["This book's answer<br/>Reconnect every action of AI<br/>to the purpose a person set"]
    C --> F["Answers to the four questions<br/>1. AI moves first only within the purpose entrusted<br/>2. Ask people for evaluation, not approval<br/>3. Authority only up to the range of the purpose<br/>4. AI identifies for whose purpose it is acting"]
    F --> D["Designers<br/>What is designed shifts from the screen<br/>to the relationship between humans and AI"]
    F --> B["Business people<br/>What is delivered shifts from tools to purposes achieved<br/>New business opportunities are born"]
    D --> E["A relationship in which a person's purpose<br/>reaches the end of AI's actions"]
    B --> E

    style H fill:#DCE5EC,stroke:#4A6276,color:#070E14
    style S fill:#8FA6B8,stroke:#4A6276,color:#070E14
    style R fill:#4A6276,stroke:#8FA6B8,color:#FFFFFF
    style C fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
    style F fill:#2B3F4F,stroke:#8FA6B8,color:#FFFFFF
    style D fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style B fill:#16232E,stroke:#8FA6B8,color:#FFFFFF
    style E fill:#070E14,stroke:#E8D3B5,color:#FFFFFF,stroke-width:2px
```

With that, let us return to the first question of the Prologue.<br/>
What is AI to you?

In the Prologue, I wrote that most people would answer, "a useful tool."<br/>
Now that you have finished this book, has that answer not changed a little?

AI is no longer a tool that does not move until a person picks it up.<br/>
But neither is it something to which we entrust everything and from which we receive only results.

AI is **something to which people entrust a purpose, and whose outcome people evaluate.**<br/>
It is people who set the purpose. It is also people who decide whether the outcome serves that purpose. AI carries what lies between.<br/>
What makes this relationship work is the interface.

In the era of commands, people adapted to the machine.<br/>
In the era of the screen and mouse, people used a tool.<br/>
In the era of chat, people consulted.<br/>
And now, people are beginning to entrust.

Will the relationship of entrusting become one in which people let go of judgment, or one in which people's purposes reach all the way to the end?<br/>
That is not for technology to decide. It is for those who design interfaces and those who build businesses to decide from here on.

The relationship between humans and AI is in the middle of being redefined.<br/>
The one who carries that redefinition is you, the reader of this book.

<br/>

### References

1. Satoshi Yamauchi, "The 10-80-10 Principle: The Optimal Balance for Human-AI Synergy" (GitHub, Leading.AI)
   <https://github.com/Leading-AI-IO/the-10-80-10-principle>
2. Anthropic, "Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans" (August 7, 2026; updated October 22; Chapter 2, reference 1)
   <https://claude.com/blog/auto-mode-default-in-claude-code>
3. OpenAI, "Introducing dots" (September 29, 2026; Chapter 1, reference 3)
   <https://openai.com/index/introducing-dots/>
4. The Next Web, "Meta's Muse read Signal messages and invented purchases, Reuters reports" (November 2026; Chapter 3, reference 2)
   <https://thenextweb.com/news/meta-muse-signal-messages-internal-posts-reuters>
5. GeekWire, "Amazon blocks Meta's Muse AI assistant in new standoff over agentic shopping" (September 20, 2026; updated November 6; Chapter 4, reference 7)
   <https://www.geekwire.com/2026/amazon-blocks-metas-muse-ai-assistant-in-new-standoff-over-agentic-shopping/>
6. Walmart, "Walmart Makes It Possible for Agents to Shop on Behalf of Customers, While Keeping Customers in Control" (October 21, 2026; Chapter 4, reference 10)
   <https://corporate.walmart.com/news/2026/10/Making-It-Possible-for-Agents-to-Shop-on-Behalf-of-Customers>
7. Meta, "Introducing Muse: The World's First Personal AI Agent Built for Everyone" (September 8, 2026; Chapter 3, reference 11; purchase protection for payments)
   <https://about.fb.com/newsroom/2026/09/introducing-muse-personal-ai-agent/>

<br/>

---
