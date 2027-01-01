# Prompts

Use these in one conversation, in order. They were written for Claude with code
execution enabled, but [other AI services](README.md#using-a-different-ai-service)
should work too. If yours can't compile LaTeX, leave out the requests to compile
and do it yourself. Replace everything in `[brackets]`. They are fuller versions of the short prompts used
for the original transcript, with the conventions written in.

## 1. Review the raw transcript

Attach: the raw transcript and your thesis PDF. No thesis to hand? Paste the
names and terms from your [worksheet](worksheet.md) instead.

```text
Here is a raw, automatically generated transcript of my PhD defence ceremony,
and the thesis I was defending. Please review the transcript against the thesis.

List every likely recognition error in a table: what was heard, what was
probably said, and how sure you are. Include names, places, institutions and
technical terms. Don't change the transcript yet. Mark anything you can't
resolve, so that I can check it against the recording.
```

Check the table, listen to the recording where Claude is unsure, and save the
result in your worksheet.

## 2. Convert to structured LaTeX

Attach: `template.tex`.

```text
Convert the transcript to LaTeX using the attached template. Keep its preamble
and dialogue commands, and replace all of its fictional content.

Details: [your name], [thesis title], [date], [time], [venue].

- Use the sections Instructions to the Audience, Layman's Talk, The Defence and
  Laudatio.
- Keep the layman's talk as one \candidate block.
- Give each committee member an \opponentsection. Split long runs of questions
  and answers into separate turns, with \exchange between them.
- Apply the corrections we agreed, and report every correction you make.
- Correct only mishearings. Keep the speakers' actual wording, including spoken
  asides. Don't summarise, shorten or leave anything out.
- Where you can't tell who is speaking, say so rather than guessing.

Compile it with pdflatex and give me both the .tex file and the PDF.
```

## 3. Attribute the speakers

```text
Now credit every line of ceremony business to the right speaker.

- Opening instructions to the audience: [announcer], with \stage
- "All rise, please" and "Hora est": the beadle, with \beadle
- Welcomes, hand-offs, the committee's decision and closing: [chair], with \stage
- Time warnings: the chair, with \chair
- Questions the chair asks as a questioner: [chair], with \opponent
- Conferral of the degree and laudatio: [supervisor], with \opponent

Look for lines where the transcript has merged two speakers, and split them.
Don't mistake speech for a speaker label: if someone says "Dr. [surname]", that
may be part of what they said. List every line whose speaker you are unsure of.
Then recompile.
```

## 4. Check for lost text

A long conversion can drop or smooth over passages, so ask for this check and
then read the PDF against the recording yourself.

```text
Compare the finished LaTeX with the raw transcript from start to finish. List
every passage that was omitted, shortened, reworded or moved, apart from the
corrections already reported. Restore the original wording in each case, and
recompile.
```
