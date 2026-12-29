---
title: "Customizing My Kids' Education, One Small Project at a Time"
date: 2026-12-27
date_display: "December 2026"
permalink: /posts/2026/12/games-that-learn-how-kids-play/
tags:
  - education
  - parenting
  - games
  - kids
  - adaptive-learning
excerpt: "Parents can now shape part of their kids' education with small one-off projects, and get advice from really skilled AI agents along the way. I think that makes for better parenting. Kames, the iPad app I've been building for my kids, is my example."
---

As a parent, I can now customize part of my kids' education myself. If one of them needs practice with something, I can try a small one-off project made for exactly that. And when I'm not sure how to help, I can get advice from really skilled AI agents. I think the two together allow for better parenting, and that matters more to me than any app I end up with.

**The project can fit the child.** A textbook or a store-bought app is made for many children at once. A one-off project only has to work for the kids in front of you. It can start with the one thing they're working on, change as they change, and be dropped if it doesn't help.

**The advice can fit the child too.** General parenting advice is about children in general. An agent can look at what one child actually did, such as which questions they got wrong and what they tried next, and suggest what might help. The parent still decides what to do with it.

My own example is Kames, an iPad app of short games I've been building for my kids. It started as a way to practise times tables and has grown to more than 30 games across math, puzzles, reading and handwriting. Each game watches **how** a child plays, changes itself a little to help, and then honestly reports to the parent whether that change made a difference. The rest of this post is about how that works, and where the advice comes in.

## Short games where the learning is the game

Every game is built around one idea and a round takes about five minutes. The math or the physics is the game itself, not a quiz with a prize at the end. A few examples:

| Game | What the child does | What it teaches |
|------|---------------------|-----------------|
| **Gear Works** ⚙️ | Places gears on pegs to join a handle to a fort gate, then turns the handle | Gears that touch turn opposite ways; a 12-tooth gear turns three times for each turn of a 36-tooth one |
| **Factory Line** 🏭 | Drags machines onto a conveyor belt to make an order, like "a flat, hard, red tile" | Order matters because materials change: squash then bake makes a tile, bake then squash cracks it |
| **Mystery Machine** 📦 | Feeds numbers into a closed box and works out its hidden rule | Testing an idea instead of guessing, patterns, times tables |
| **Balance Scales** ⚖️ | Works out what each shape weighs from balanced scales | Pre-algebra: solving for an unknown without symbols |
| **Fair Shares** 🍕 | Cuts pizzas and chocolate bars into equal parts | Early fractions |
| **Robot Path** 🤖 | Lines up arrow commands to steer a robot to a star | Sequencing and debugging, the core of programming |
| **Orders from the Fort** 🏰 | Writes an order by hand; the iPad reads it and a soldier carries it out | Handwriting and clear instructions. A misread is the soldier's funny mistake, never a mark |

A few rules apply to every game:

- **The child makes the answer** by typing, placing, drawing or building. There are no short multiple-choice lists, so guessing doesn't pay.
- **A wrong answer is explained,** one thing at a time, and after two misses the answer is shown so nobody gets stuck.
- **Nothing punishes or compares.** No streaks, no losing what was earned, no leaderboards.
- **It works offline,** and every question can be read aloud.

Behind the games is a learning plan of 55 steps across eight topics, from adding to 20 up to fractions, area and telling time, mapped to the US Common Core for Grades 1 to 4. Each day the iPad picks eight games to show, favouring the steps a child is working on, and a parent can put a step "next up" from their phone.

## Watching how they play

Every question is recorded: what was asked, every wrong answer in the order the child gave it, whether help was used and how long it took. That's what makes the interesting part possible.

Each game lists the **likely mistakes** a child might make at each level, and what each one might mean. In Gear Works, for example:

- **The gate turned the wrong way.** The child may not have counted the gears, or left one out.
- **The speed was wrong in the same way twice, with the same two end gears.** The child may think the gears in between change the speed. They don't: only the first and last gear do.
- **The gate turned too slowly.** The child may think a bigger wheel turns faster.

In Mystery Machine, a child working backwards from an output might multiply again instead of dividing, or might find the "times 3" part of a rule and forget the "plus 1".

## Changing the game to fit the child

When the same mistake shows up in at least 3 of a child's last 10 questions at a level, across at least two rounds, the game **notices** it. From the next round, two questions in the middle of each round change slightly to address it:

- For the child who isn't counting gears, the gears are **numbered as they join**: 1, 2, 3. The game still never says which way anything will turn.
- For the child who thinks a bigger wheel turns faster, a line appears under the order: "One turn of the handle pushes 36 teeth. This wheel has 12."
- For the child whose times answers are out by exactly one group, a **Count up** button lets them count in a number they choose (4, 8, 12…), without giving away the machine's rule.
- For the child who settles on a rule after one test, or finds the "times 3" and forgets the "plus 1", a tip appears before the first test: "Try 0, or two numbers next to each other."

A change never gives the answer away, and the child isn't told anything was noticed. To them, it's just how the game looks for two questions.

Then the game checks whether the change helped, which is the part most "adaptive" apps skip. It only counts the **ordinary** questions, never the ones it changed, so a change can't look good just because it made questions easier. If the mistake shows up half as often or less over the next six ordinary questions, the case ends as "less often". If four rounds pass with no difference, the game stops trying that change and rests it for two weeks.

## What parents see

Parents use a companion website. For each child it shows what they've played, where they get stuck and their handwriting and drawings. Two pages matter most here:

- **Noticed** shows each case: what the game saw, what it changed, and what happened after, always in plain counts ("2 of 6 gates since"), never percentages. It never says a change "worked", only that a mistake became "less often", and it reminds parents that a mistake that has just been frequent often fades by itself.
- **Games** explains every game: how it's played, why it's useful, what makes each level harder, and a check a parent can do away from the iPad, like "Share 14 grapes between 3 people. How many each, and how many left?"

A parent can turn adapting off for any game.

**Parents can also ask an AI for advice.** From the parent site, they can connect their own Claude or ChatGPT and ask it things like "What can you tell from the way they've been playing this month?" or "What is one thing I could do with each of them this week?" It answers from what the games have recorded: the skills covered, the questions and answers, what the games noticed and the plan.

The parent picks which children it can read about, and can disconnect it at any time. It can only read, never change anything. It does see a child's first name, and what it reads goes to the company behind the AI, but it never gets their drawings or handwriting. It also knows only what happened on the iPad, so its advice is best treated as ideas to check with your child.

For a second opinion without connecting anything, there's still a **Copy for an AI** button. It turns a child's cases and answers into text with no name, picture or ID in it, and nothing is sent anywhere until a parent pastes it.

## What's next

Some of what's on the roadmap, starting with the one I'm most excited about.

**Adapting to play style, not just mistakes.** Two children can finish the same level in very different ways. One tries random answers until something works. Another makes a small adjustment, watches, and adjusts again. A third ignores the goal entirely and explores. The games will watch for this too: how long a child pauses before acting, whether each try gets closer to the answer, when they start again or give up. Then they'll adapt:

- **For the child trying things at random:** show what will happen before they press Go, then fade that preview out over the rounds, nudging them from guessing toward predicting without ever saying "stop guessing".
- **For the careful adjuster:** add a second thing to think about sooner. A harder question, not just a faster one.
- **For the explorer:** turn what they keep doing into the goal. The lesson stays the same; the motivation is theirs.
- **For the child who gets frustrated:** make the next question a little easier, and make sure the round ends in a success before the difficulty climbs again.

The same honesty rules apply here as for mistakes. Changes are judged only on the questions they didn't touch, parents see everything and can turn it off, and the game describes what it saw ("tried six angles far apart before the gate opened"), never a label for the child.

Also on the list:

- **More "how does this work?" games:** Raft Builder (cork floats, metal sinks, a raft loaded on one side tips), Light the Fort (a circuit needs a complete loop, and a metal spoon bridges a gap where a wooden stick doesn't) and Lift It (levers: a weight of 6 two steps from the middle balances a weight of 4 three steps out, because 6 × 2 = 4 × 3).
- **Noticing in every game,** not just the newest ones.
- **A check on the iPad** for the ideas a parent can't easily ask about in a sentence.
- **A planning assistant** that reads a child's week and progress and suggests what to work on next, for a parent to approve.
- **A parent's own material:** turn a worksheet into pages the child can write on in the app.

This is still early. The thresholds above (3 of 10, six questions, four rounds) are educated guesses that need real play to tune. The best way to get them right is more kids playing. **If you'd like your kids to try Kames** (it runs on an iPad), [let me know](mailto:sameer@thekulkarni.com?subject=Try%20Kames). And if you're trying a one-off project for your own kids, or building something similar, I'd like to hear from you too.
