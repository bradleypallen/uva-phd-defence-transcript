# Transcripts of UvA PhD defences

How to turn the livestream of your PhD defence at the University of Amsterdam
into a typeset transcript with every speaker named. You need a Mac, free
software and a generative AI service. I used [Claude](https://claude.ai), but
others should work too.

See [example.pdf](example.pdf) for the format. Its content is fictional.

I (Bradley Allen) made this for my own defence on 30 April 2026.

**You can do all of this after the ceremony.** The livestream stays available to
watch for a number of weeks, so there is nothing to arrange on the day. You play
it back on your Mac and record it as it plays. Don't leave it too long: once the
stream is taken down, you can no longer capture it.

## What's here

| File | Use |
| --- | --- |
| [prompts.md](prompts.md) | Prompts to paste into Claude or another AI service |
| [template.tex](template.tex) | LaTeX template with the dialogue commands |
| [example.pdf](example.pdf) | The template, compiled |
| [worksheet.md](worksheet.md) | Short list of speakers and names to give the AI service |

Choose **Code > Download ZIP**, or clone the repository. Keep your own material
in a folder called `private/`, which git ignores.

## Before you start

- **Privacy.** The video you record is for your personal use only. Don't
  redistribute it: don't post it online, share it or pass on copies. I was told
  by the Agnietenkapel's AV staff that the UvA doesn't support direct download of
  the recorded livestream, for privacy reasons. Keeping your copy to yourself
  respects that. If you are unsure, ask them.
- **Other people's words.** The transcript records your committee, chair and
  supervisor by name. Tell them before you circulate it beyond yourself.
- **Uploading.** The method sends the raw transcript and your thesis to an AI
  service. Check that you are comfortable with that service's data terms,
  especially if the thesis is under embargo.

You also need about 1 GB of disk space per hour of recording. To edit and
compile the LaTeX yourself, use [Overleaf](https://www.overleaf.com) or a local
installation.

### Using a different AI service

The instructions say Claude because that is what I used and the only service I
have tried this with. Nothing in the prompts is specific to it. Another
generative AI service, such as ChatGPT or Gemini, should also work if it can:

- read your thesis as a PDF, or a pasted list of names and terms
- handle the full transcript of the ceremony without cutting it short
- return a complete `.tex` file

If it can't compile LaTeX, compile the file yourself. Whichever service you use,
don't skip the check for lost text or the final read against the recording.

## Capture the recording

### 1. Set up the Mac's audio

This method uses [BlackHole](https://existential.audio/blackhole/), a free
virtual audio device, to pass the Mac's own sound to the screen recorder, which
would otherwise record the room through the microphone. Allow 10 minutes.

1. Install BlackHole 2ch from its website, or with Homebrew:

   ```bash
   brew install blackhole-2ch
   ```

   Restart the Mac if prompted.
2. Open **Audio MIDI Setup** (in Applications > Utilities).
3. Click **+** at the bottom left and choose **Create Multi-Output Device**.
4. Select the checkboxes next to both your speakers or headphones and
   **BlackHole 2ch**, so that you can hear the stream while it is recorded.
5. In **System Settings > Sound > Output**, select the Multi-Output Device.

The volume keys don't work with a Multi-Output Device. Set the volume in the
video player instead.

### 2. Make a test recording

Play any video, record 30 seconds of it as described in step 3, and play the
result back. Most failures are in the audio setup, and this finds them before you
spend the length of the ceremony recording.

### 3. Record the livestream

1. Plug in the charger and turn on Do Not Disturb.
2. Open the livestream page, make the player large, and pause at the start of the
   ceremony.
3. Press **Shift+Cmd+5**.
4. Choose **Record Selected Portion** and frame the player, or choose **Record
   Entire Screen**.
5. Click **Options**. Under **Microphone**, select **BlackHole 2ch**.
6. Click **Record**, then play the stream. It records in real time, so leave the
   Mac alone until the ceremony ends.
7. To stop, click the stop button in the menu bar or press **Ctrl+Cmd+Esc**.

Keep the resulting `.mov` file as your master copy and work from a duplicate.
Both are for your personal use only.
Then set the sound output back to your normal speakers.

### 4. Trim the recording

1. Open the duplicate in QuickTime Player.
2. Choose **Edit > Trim** and drag the handles to the first and last words.
3. To remove a gap, such as the committee's deliberation, choose **Edit > Split
   Clip** at each end of it and delete the clip between.
4. Save.

## Make the transcript

### 5. Generate the raw transcript

Open the trimmed recording in QuickTime Player and open its transcript view.
This depends on your version of macOS, so look in the **View** menu. When the
transcript is complete, select all of it, copy it, and save it as a text file.

If your version has no transcript view, any speech-to-text tool that gives you
plain text will do. The remaining steps are the same.

Expect no speaker labels and many garbled names. From my defence:

| Heard as | Actually |
| --- | --- |
| Karnapp | Carnap |
| Newell Belknap | Nuel Belnap |
| Anthenaeum Elystra | Athenaeum Illustre |
| Ignita Kapo | Agnietenkapel |
| metal linguistic | metalinguistic |
| their opponent | dear opponent |

### 6. Fill in the worksheet

Copy [worksheet.md](worksheet.md) into `private/`, and list the speakers and any
names that aren't in your thesis. This takes a few minutes.

### 7. Correct, structure and attribute it with Claude

Work through [prompts.md](prompts.md) in a single conversation:

1. **Review** the raw transcript against your thesis and agree the corrections.
2. **Convert** it to LaTeX using the template.
3. **Attribute** each line to its speaker.
4. **Check** that nothing was dropped or reworded.

### 8. Read it against the recording

Play the recording, follow along in the PDF, and fix anything that is wrong in
the `.tex` file. Expect some light editing. Claude works only from the text,
so it can't hear who is speaking or what was really said. You are the only check
on that.

To compile the file yourself, upload the `.tex` file to Overleaf, or run:

```bash
latexmk -pdf transcript.tex
```

## The dialogue commands

The transcript is laid out like a play script. Each kind of speech has its own
command, so you can change its appearance in one place.

| Command | Used for |
| --- | --- |
| `\candidate{...}` | Your turns, including the layman's talk |
| `\opponent{Name}{...}` | Turns by any named committee member, including the supervisor's laudatio |
| `\opponentsection{Name}{Affiliation}` | Heading for each opponent's questions |
| `\exchange` | A thin rule between moves in one opponent's questioning |
| `\stage{Speaker}{...}` | Ceremony business: welcomes, hand-offs, the decision, closing |
| `\chair{...}` | The chair's time warnings |
| `\beadle{...}` | "All rise, please" and "Hora est" |

## If something goes wrong

| Problem | Fix |
| --- | --- |
| The recording is silent or has room sound | Select BlackHole 2ch under Options > Microphone, and the Multi-Output Device as the sound output |
| You can't hear the stream while recording | In Audio MIDI Setup, select the checkbox next to your speakers in the Multi-Output Device |
| Names are garbled | Give Claude your thesis or your list of terms |
| Two speakers are merged in one line | Split them, using the speaker list in your worksheet |
| Something looks like a speaker label but may be speech | Check the recording before changing it |

## Licence

[MIT](LICENSE). This is a personal project, not an official University of
Amsterdam service. Corrections and improvements are welcome as issues or pull
requests, but please don't include anyone's real transcript.
