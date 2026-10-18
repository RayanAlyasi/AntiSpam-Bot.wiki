A new bot starts with an empty memory of spam. If you already have examples of the spam your groups
get (an export of a spam-only group, a spreadsheet), import them so near-copies are caught from day
one. Preparing the file is your job: the bot doesn't collect anything, and the file should never be
shared or committed anywhere.

## What you'll need

- The bot running, with `HASH_KEY` set (phone numbers in the spam are stored only as hashes made
  with it).
- A file of spam examples, as **JSONL** (one JSON object per line) or **CSV with a header row**.
  Only a `text` column is required.
- SSH access to the server.
- A fresh [backup](Back-Up-and-Restore), to be safe.

## Prepare the file

Each record can have these fields. Only `text` is required.

| Field | Meaning |
|---|---|
| `text` | The message text. |
| `label` | `spam` (default) or `ham` (a normal message, used only to check for false alarms). |
| `kind` | `text`, `link`, `image`, `video`, `sticker`, `document`, `audio`, `voice`, `contact`, `channel_share`, `invite`, `poll`, `location` or `event`. Guessed if missing. |
| `urls` | Extra links. Links in `text` are found anyway. |
| `category` | Free-form, such as `crypto`, `jobs`, `promo`. |
| `cluster_id` | A campaign name. Records with the same id stay together when the test set is split off. |
| `language`, `source`, `media_sha256`, `phash` | Optional. |

A JSONL example (made-up text):
```json
{"text":"Earn 500 USD a day from home, no experience needed!","category":"jobs","cluster_id":"jobs-01"}
{"text":"Join our VIP crypto signals group","category":"crypto"}
```

The full format is in
[`docs/CORPUS_FORMAT.md`](https://github.com/RayanAlyasi/AntiSpam-Bot/blob/main/docs/CORPUS_FORMAT.md).

## Steps

1. **Copy the file to the server.**
2. **Try it first with a dry run.** It writes nothing. The image has no shell, so the file goes in
   through standard input (the `-`):
   ```bash
   docker compose exec -T bot /antispam corpus import - --scope instance --dry-run < spam.jsonl
   ```
   On Coolify, or anywhere without Compose, use the container's name:
   ```bash
   docker exec -i <bot container> /antispam corpus import - --scope instance --dry-run < spam.jsonl
   ```
3. **Read the report.** It shows records read, lines rejected (with line numbers), entries to
   import, duplicates merged, and how the held-out test set would have fared: how many would be
   deleted, sent to admins or missed.
4. **Run it for real**, the same command without `--dry-run`:
   ```bash
   docker exec -i <bot container> /antispam corpus import - --scope instance < spam.jsonl
   ```
5. **Note the batch ID** in the report. You need it to undo the import.
6. A running bot picks up the new entries within 30 seconds.

## Options

- `--scope instance` applies the entries in every group. `--scope group:<group JID>` limits them to
  one group.
- `--holdout 0.2` (the default) keeps 20% of the campaigns out of the corpus and tests them, so the
  report can say how well the bot would do on spam it hasn't seen.
- `--holdout-clusters FILE` holds out exactly the `cluster_id`s listed in the file, one per line.
- Records labelled `ham` are never stored. `--allow-ham` (group scope only) also adds their
  fingerprints, never their text, to the group's allow-list.

Importing the same file twice stores nothing new. Stored text is redacted like any confirmed spam.

## Undo an import

```bash
docker exec <bot container> /antispam corpus remove --import <batch ID>
```
This deletes the batch's entries, its test set and its allow-list fingerprints.

> **If something goes wrong**
> - Lines rejected: the report names each line and the reason. The rest of the file is still
>   imported. Fix the lines and import the file again: only new records are added.
> - `docker compose exec` says the input device isn't a TTY: use `-T`, as shown.
> - The import finishes but nothing is caught: tight near-copies of imported spam count as known
>   spam. Messages that aren't close copies still go through the normal checks.
