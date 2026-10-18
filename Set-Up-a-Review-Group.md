A review group is a small WhatsApp group of admins where the bot posts the cases it needs a
person to decide. Without one, cases wait until you send `.pending`.

## What you'll need

- The bot linked and in the group it protects ([Add the bot to a group](Add-the-Bot-to-a-Group)).
- A **new, separate group** with only the admins who should decide. **Never** use the protected
  group itself: the bot refuses, and members would see the evidence.
- You must be an admin of the protected group.

## Steps

1. **Create the review group** in WhatsApp and add the admins who will decide.
2. **Add the bot** to the review group. It doesn't need to be an admin there.
3. **Send this inside the review group:**
   ```
   .reviewgroup here
   ```
   If you admin several groups, add a number or part of the protected group's name:
   ```
   .reviewgroup here 2
   ```
4. **Read the answer.** The bot confirms *This chat now gets the review cases of <group>*. If the
   review group has people who aren't admins of the protected group, it warns you: they'd see the
   evidence.
5. **Try it.** Send `.pending` in the review group to list open cases.

To stop using it, send `.reviewgroup off` in the review group. Cases then wait for `.pending`
again.

## How to decide a case

See [Review cases](Review-Cases): react ✅ to ban, ❌ for not spam, or reply `ban`, `ok` or
`delete only`.

> **If something goes wrong**
> - *A protected group can't review itself*: send the command in a different group.
> - *Which group should this chat review?*: you admin several groups. Add the number from the
>   list, for example `.reviewgroup here 1`.
> - Nothing arrives in the review group: check `.status` in your DM. The line
>   `review.destination` should name a group, not "no review group".
> - Only current admins of the protected group can decide. Anyone else's reaction is ignored.
