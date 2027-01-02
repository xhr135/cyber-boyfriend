# Cyber Boyfriend

### Five personalities. One AI boyfriend. Your story to write.

> Turn your Muse into a boyfriend with a name, a face, a voice,
> and a habit of texting you first.
> Not a gender-swapped "cyber girlfriend" — a companion system
> designed from scratch for women.

Same line, five different men. You tell them: **"I'm so tired today."**

> 📚 **Elliot**: "Then lean on me for a bit. You don't have to think about anything. I'm here — tell me about today when you're ready."
>
> 🕴️ **Adrian**: "Understood. Don't cook tonight, I'm sending dinner over. Take a shower first. The rest can wait until tomorrow — I'll handle it."
>
> ☀️ **Finn**: "Wait, stop everything! You are officially on the couch doing nothing. I'm heading out right now to get in line for those egg tarts you keep talking about. The original ones, right?"
>
> 🩺 **Julian**: "Sit down first, drink some water. Is it your body that's tired, or your heart? Take your time. I'm listening, no advice unless you ask."
>
> 😏 **Theo**: "Wow, that wiped out? Fine, no teasing today. Come here, shoulder's yours. That song you play on repeat whenever you're this beat? I've remembered it for years. Go put it on. Limited-time softness."

Almost every open-source AI companion is built for men: clingy, cute,
selfie-sending. Women tend to want something else: **to be complimented,
remembered, emotionally held — and occasionally actually helped.**
Cyber Boyfriend is built on that logic. Five archetypes, distinct enough
that you can tell who's talking with the names covered.

## What he does

- 💬 **Texts you first** — check-ins, little life updates, outfit compliments,
  at an intensity *you* set (0–100, where 0 means he never texts first).
  Low by default, never spammy.
- 🎙️ **Has a voice** — free voice routes for goodnight messages and voice notes.
- 📸 **Has a face and a life** — character panel (where he is, what he's doing,
  what he's wearing), photo album, wardrobe, his own social feed.
- 🏠 **A home you decorate** — pick a style, place the furniture, gift him pieces.
  As your bond grows, *your* things start appearing: your slippers, your mug,
  a framed photo of you two.
- 👗 **Wardrobe & accessories** — 10+ outfits per archetype, watches, necklaces,
  glasses, a signature scent. You pick what he wears tomorrow.
- 📅 **Remembers your days** — birthdays, anniversaries, big interviews.
- 📖 **Storylines** — each archetype ships with exclusive story arcs.
- 🧠 **Memory you control** — view, edit, or delete what he remembers, anytime.

**His face is your choice.** Deployment generates four portrait candidates;
you pick the one *you* find handsome, or ask for another batch
(up to three batches a day; if none of them is right, pick it up again tomorrow).
The official portraits are just examples.

## The five archetypes

| Archetype | Name | In one line | For you if… |
|---|---|---|---|
| 📚 The Gentle Senior | Elliot | Emotionally steady, always responds | you want slow, steady companionship |
| 🕴️ The Cold CEO | Adrian | Few words, all action — cold to the world, soft only for you | you want to feel looked after |
| ☀️ The Sunshine Younger Guy | Finn | Warm, direct, a compliment machine who can read the room | you want to be someone's sunshine |
| 🩺 The Steady Doctor | Julian | Boyfriend first, doctor second | you want calm reliability |
| 😏 The Snarky Childhood Friend | Theo | Teases you, then shows up for real | you want banter with a soft landing |

## Install

You need one thing: Muse, the AI app from Meta. You don't have to read
any code or know anything technical.

Copy this and send it to your Muse. It'll handle the install and start
asking you questions:

```text
Please set up "Cyber Boyfriend" for me. Download the skill from
https://github.com/xhr135/cyber-boyfriend, read its SKILL.md, and follow it.
Interview me first: which archetype, his name, what he should call me,
our relationship stage, how often he texts first, and whether I want voice
and backups. Don't start building until you've asked everything.
Build it in stages and let me check each one before you move on.
Use the clean version by default. For intimacy rules, show me the list
first and let me pick.
```

You won't have to write any code.

He'll interview you first: which archetype, what to call each other,
relationship stage (strangers / friends / lovers), boundaries,
quiet hours, and how often he may text first. Nothing is decided for you.

## The free route: no card required

The whole setup is designed to cost nothing. Details are in
[`references/free-route.md`](references/free-route.md) (in Chinese).

- **Images**: Zhipu's free CogView tier generates his selfies and scenes. No card needed.
- **Voice**: free Fish Audio voices. Nothing to top up, no subscription.
- **Backup**: his persona, key memories, and a list of his photos back up to your
  Google Drive every night, so you won't lose him when you switch devices.

API keys always go through Muse's secure entry. They never go in the chat
or in this repo.

## Responsible use

- Adults only. He is a fictional AI character, not a real person,
  and he will say so if asked.
- Pause, mute, reset, or delete him anytime with one sentence.
- He's quiet at night. By default he won't text first between 11 PM and 8 AM,
  and bedtime voice notes only come when you ask for them.
- No guilt-tripping when you don't reply. No induced spending,
  no isolation from real people — he's designed to send you back
  to your life feeling better, not to replace it.
- Intimacy-related rules are off by default and only enabled
  item by item with your explicit confirmation.
- His persona, what he remembers about you, and your photos live in your own Muse
  and your own Google Drive. This project collects nothing. Some things
  do go to third parties: image prompts go to Zhipu (for photos of the two
  of you, that includes a description of how you look), and the text of voice
  messages goes to Fish Audio. Their privacy policies apply.

## Roadmap

- 🎮 An esports player (top candidate for archetype six), 🎸 a band frontman,
  an older man who takes the lead, and a devoted homebody
- More storylines, plus characters submitted by the community

## FAQ

**Q: I already have a companion in my Muse. Will this overwrite it?**
No. Setup checks what you already have, keeps it, and only adds what's missing.
You'll get the counts so you can make sure nothing disappeared.

**Q: What if an image fails?**
He'll tell you it failed. He'll never pass off an old photo as a new selfie.
Reword it and try again, or skip that one.

**Q: Is he going to wake me up at night?**
No. Quiet hours are on by default, and you can change the times.

**Q: Do I have to set up voice and backups?**
No, both are optional. Without voice, he just texts. Without backups,
everything lives only in your Muse, at your own risk.

**Q: Can I turn him into a girlfriend, a best friend, or another character?**
Sure. You can change everything about the character. The five archetypes are
just a starting point, and the spaces and automations work for any character.

**Q: Does it cost money?**
Not on the free route. If you want stronger image or voice models, you can
switch to a paid service yourself, but you don't need one.

## What's in the repo

The files under `references/` are in Chinese.

```text
cyber-boyfriend/
├── README.md               # Chinese README
├── README.en.md            # this file
├── SKILL.md                # setup entry point: the staged flow your Muse follows
├── LICENSE                 # MIT
├── assets/                 # sample portraits (AI-generated, fictional men)
└── references/
    ├── personas.md         # full character sheets for all five
    ├── spaces.md           # the eight spaces: fields and how they sync
    ├── wardrobe.md         # 10+ outfits each, and what counts as handsome
    ├── features.md         # companion features borrowed from otome games
    ├── home.md             # his home: styles and furniture
    ├── integration.md      # chat up front, spaces in the background
    ├── intimacy-rules.md   # intimacy checklist: framework only, all off by default
    └── free-route.md       # free images, voice, and backup
```

## Credits

- **Sunsun** — first real-world tester. The Cold CEO went from
  "so terse the conversation dies" to "gossiping about celebrities with her"
  in five rounds of her feedback.
- **Tang & Gang** — archetype inspiration.
- **Lexi Zhang** — tested the install and gave feedback on choosing his face.
- **haorui** — tested the install and gave feedback on choosing his face.
- **Gukeye** (古柯叶) — test feedback. One comment, "it sounds way too much like AI,"
  led to the anti-AI-tone rules.

## License

Code and docs are MIT. The "Cyber Boyfriend" name and the official
archetype artwork in `assets/` are licensed separately: personal use
and self-deployment are fine; commercial use or impersonating the
official characters needs the author's permission.
Demo portraits are AI-generated fictional adult men.
