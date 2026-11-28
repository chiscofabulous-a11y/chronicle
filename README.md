# Chronicle

A small command line "on this day" brief. Each run it pulls notable events and births
for today's calendar date, plus a quote of the day, then has an AI model weave them into
a short, accurate brief. It prints on screen. With no model key set it still prints a
clean plain list.

All data sources are free and need no key. The only key you add is a free Gemini key
for the write up.

## Sources

| Signal | Source | Key |
|---|---|---|
| Events and births today | Wikipedia On this day (en.wikipedia.org REST) | none |
| Quote of the day | ZenQuotes (zenquotes.io) | none |
| Brief write up | Google Gemini (free tier), Claude optional | free |

## Setup

```
cd chronicle
py -3 -m pip install -r requirements.txt
py -3 -m chronicle init       # creates config.toml
notepad config.toml           # paste your free Gemini key under [keys]
```

Get a free Gemini key at https://aistudio.google.com/apikey.

## Run it

```
py -3 -m chronicle today      # pull today's history and write the brief
py -3 -m chronicle check      # test each source and show which work
py -3 -m chronicle init       # create config.toml
```

## Everyday skills

On top of its own speciality, Chronicle does the day to day things a real assistant does.
All of these are free. The weather and lookup are keyless; answering uses your Gemini key.

```
py -3 -m chronicle ask "how far is the moon"     # ask it anything, answered honestly
py -3 -m chronicle weather "London"               # current conditions and today's range
py -3 -m chronicle remember "call the bank"      # save a quick note
py -3 -m chronicle notes                         # show your saved notes
py -3 -m chronicle forget                        # clear your notes
```

`ask` pulls a quick reference before answering and is told to say when it is unsure
rather than guess. `weather` works for any place name. Notes are kept in a small local
`notes.json` next to the tool, which git ignores.

## Learns as you go

Chronicle grows on you. Each run it keeps a small local `profile.json` next to the tool
(git ignored, yours alone, on your machine only) and shapes itself around how you use it.

```
py -3 -m chronicle profile      # see what it has learned about you
py -3 -m chronicle reset        # wipe everything it has learned
```

It notices the topics you keep asking about and leans the write up gently that way, while
still reporting only real data. It remembers the places you check weather for, so `weather`
with no place named uses your usual one.

## How it is built

```
chronicle/
  core.py      config, web requests, the model write up, logging
  sources.py   events, births, quote (each isolated)
  abilities.py the shared everyday skills (ask, weather, notes)
  learn.py     the learning layer: the growing local profile
  brain.py     Chronicle's identity, the prompt, and the no-model fallback
  cli.py       the init / today / check commands
```

Design notes:

- **Graceful.** If one source is down the brief still prints with the rest.
- **Model fallback.** Gemini model, then a backup if it is overloaded, then Claude if a key
  is set, then a plain list. Something always prints.
- **Honest.** The model is told to keep every year accurate and never to invent an event, a
  name or a quotation.
- **No secrets in the repo.** Keys live only in `config.toml`, which git ignores.

## Licence

Released for personal and educational use.
