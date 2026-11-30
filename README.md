Jarvis for the Hosyond ES3C28P

Jarvis is a touchscreen voice assistant that runs on the Hosyond ES3C28P and uses Google Gemini to answer questions.
You can speak into the board’s built-in microphone or type a question on the touchscreen.
Jarvis displays Gemini’s answer and can read it aloud through the speaker supplied with the board.
It connects to the internet over 2.4 GHz Wi‑Fi. No SD card is required.

This guide explains what Jarvis can do, how to set it up, and how to combine its four compiled files into one Jarvis firmware file.
If you want to add another boot option just go to schematik.io and tell it to enter the other boot option

What Jarvis can do
Ask questions by voice. When Jarvis is online, configured, and the microphone is armed, it listens for sound loud enough 
to start recording a question. This is sound-triggered listening, not wake-word recognition. It can pick up background noise,
so mute it when you don’t want it listening.
Type questions on the touchscreen. The on-screen keyboard lets you ask a question without speaking.
You can also use it to enter Wi‑Fi details and your Gemini API key.
Read answers on the display. Jarvis makes the text available on-screen before requesting spoken playback.
If speech is slow or fails, you can still read the answer once Gemini has returned it.
Hear answers through the included speaker. Jarvis requests speech from Gemini after it gets the text answer.
Speech is a separate cloud request, so the text may appear before the audio starts.
Interrupt spoken playback. During playback, Jarvis monitors the microphone for sound above the normal playback level and can stop
speaking when it detects an interruption. This is not full echo cancellation: the speaker’s volume and background noise can affect
whether an interruption is detected.
Scan for nearby Wi‑Fi networks and reconnect. Select your network on the touchscreen, enter its password
and Jarvis saves the settings on the board. It tries to reconnect to the saved network on startup.
Use an optional browser portal. Connect your phone or computer to the Jarvis hotspot using the details shown on the display,
then open http://192.168.4.1. From there you can enter network settings, type a question, choose whether the answer is spoken,
or trigger a short recording using the board’s microphone. You don’t need the portal if you prefer using the touchscreen.

First-time setup

Take your CBD and put it into bootloader mode, it's screen will turn black then go to https://esptool.spacehuhn.com
and put your merged bin(or just flash firmware.bin) and then push the reset button on the back
On the touchscreen, select your 2.4 GHz Wi‑Fi network, enter its password, and add your own Gemini API key from Google AI Studio.
Once Jarvis connects, give it a moment to sync its clock. Then try a short typed question first.
That checks the connection and key without depending on microphone pickup. After that, arm the microphone and try asking a question
aloud.
Jarvis is not an offline assistant. Recorded voice clips and typed questions are sent to Google Gemini.
Use your own API key, check your project’s usage limits, and mute the microphone when you don’t want sound to trigger a request.

Combine the four .bin files into one on Windows

A compiled Jarvis download can contain several files because the ESP32-S3 needs more than the app itself to start.
firmware.bin contains the Jarvis app, bootloader.bin starts the board, partitions.bin describes the flash layout,
and boot_app0.bin supplies boot data used by this build. Merging them places each file at its proper position in a single flash
image. It does not merge two applications.

Extract your fresh, cleaned Jarvis build ZIP. Use all four .bin files from the same build. If the ZIP contains only source files,
it isn’t a compiled build.

Open the folder containing the four files in File Explorer. Click the address bar, type cmd, and press Enter.

With Python installed on Windows, run:

bat

py -m pip install --upgrade esptool
py -m esptool --chip esp32s3 merge-bin -o jarvis-merged.bin 0x0 bootloader.bin 0x8000 partitions.bin 0xe000 boot_app0.bin 0x10000 firmware.bin

Look for jarvis-merged.bin in the same folder. This command creates the file; it does not flash the board.

These addresses are for the Jarvis build described here. If a newer build lists different addresses in its Deploy log or flash
manifest, use that build’s addresses instead. The merged image is written at 0x0; the separate app-only firmware.bin is not.
If you just want to install Jarvis on your own board, Deploy is simpler than merging the files manually.

Troubleshooting and publishing

If the screen spends a long time on Listening or Thinking, mute automatic listening and submit a short typed question.
If typing is also slow, that points away from microphone capture and gives you a simpler way to check Wi‑Fi and Gemini.
If the display shows 429, mute Jarvis briefly before trying again. A temporary rate limit may clear on its own,
but an exhausted daily quota or a project without available quota needs attention in Google AI Studio.
Reflashing doesn’t reset Google’s limits.

Error -11: Jarvis timed out waiting for a reply. Jarvis sets a 15-second read timeout for its Gemini connection.
If the response takes too long, the board can show -11. Unlike 429, which is a rate-limit or quota response from Google,
-11 is a timeout reported by the board.

Mute automatic listening and try one short typed question. This tests the connection without recording or sending audio.
If the typed question also times out, check that the board has a strong 2.4 GHz Wi‑Fi signal and that the network has internet access.
Move closer to the router and try again.
If typed questions work but voice questions time out, try a shorter spoken question. Note whether the error appears before the
answer is shown or only when you expect spoken playback. That helps narrow down which step is slow.

Troubleshooting and publishing
If the screen spends a long time on Listening or Thinking, mute automatic listening and submit a short typed question. If typing is also slow, that points away from microphone capture and gives you a simpler way to check Wi‑Fi and Gemini. If the display shows 429, mute Jarvis briefly before trying again. A temporary rate limit may clear on its own, but an exhausted daily quota or a project without available quota needs attention in Google AI Studio. Reflashing doesn’t reset Google’s limits.
