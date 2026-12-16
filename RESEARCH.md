# How much is enough?

A good test is whether the reader would have to ask another question just to get the answer you left out. “Yes” works for “Is it private?” It’s a frustrating reply to “Can you send me the link?”

## What informed the skill

- [Google’s conversation design guide](https://developers.google.com/assistant/conversation-design/learn-about-conversation) treats conversation as cooperation. Give the reader enough to take their next turn. For a completed task that can mean a single word. For a failed upload it means saying what failed.
- [Dingemanse and colleagues](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0136100) studied how people resolve misunderstandings across 12 languages. Speakers generally asked the most specific question available. In chat, “Friday morning or afternoon?” saves the other person from explaining the whole plan again.
- [Microsoft’s writing guide for bots](https://learn.microsoft.com/en-us/style-guide/chatbots-virtual-agents/writing-bots) ties tone to circumstances. A cheerful “Oops!” can land badly when someone just lost work. “I’m sorry. The last edit didn’t save.” tells them what happened.
- [YapBench](https://arxiv.org/abs/2601.00624) found that models often add explanations to simple answers or guess what an ambiguous prompt means. The preprint deliberately tests prompts suited to brevity. It tells us little about how long a sensitive conversation or a tutorial should be.

## What other skills do

[Humanizer](https://github.com/blader/humanizer/blob/main/SKILL.md) focuses on editing prose for voice and audience. [Caveman](https://github.com/JuliusBrussee/caveman/blob/main/skills/caveman/SKILL.md) compresses technical replies aggressively. For everyday conversation we kept normal grammar and focused on deciding which information belongs in this turn.

One or two sentences is our starting preference for routine chat. There’s no universal word count in this research. The skill controls what the reader sees. The work, verification and any required sourcing still happen.
