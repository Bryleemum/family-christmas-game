# Family Christmas game

TV + phone party game (trivia and mini games, individual points). No accounts needed.

- index.html: whole game. Opened plainly = TV/host screen. Opened with ?g=CODE = phone screen.
- Networking: PeerJS (lib/peerjs.min.js, v1.5.4) over the free PeerJS cloud server; phones connect peer-to-peer to the TV laptop. Phones should be on the home Wi-Fi. If a direct connection doesn't open in 5 seconds, the phone falls back to passing its messages through the PeerJS server (relayLink).
- Scores are kept in the laptop's localStorage and the loaded game file in IndexedDB, so a refresh offers "Resume".
- The family's real questions live in a separate .json file loaded on the TV with the file picker, so it never goes online.

## Game file format
{ "title": "...", "family": ["Mom", ...], "items": [ ... ] }
Item kinds:
- round:   { "kind":"round", "title":"...", "subtitle":"..." } title card
- mc:      { "kind":"mc", "prompt":"...", "choices":[...], "answer":<index>, "time":15, "img":"data:image/jpeg;base64,..." (optional) }
- tf:      { "kind":"tf", "prompt":"...", "answer":true }
- closest: { "kind":"closest", "prompt":"...", "answer":37, "unit":"cookies" }  nearest guesses win
- order:   { "kind":"order", "prompt":"...", "items":[correct order...] }
- vote:    { "kind":"vote", "prompt":"Who's most likely to...", "choices":[optional, defaults to family] } majority voters score
- tap:     { "kind":"tap", "prompt":"...", "time":10 } tap race
- zoom:    { "kind":"zoom", "prompt":"What is this?", "img":"data:image/...", "fx":50, "fy":50, "zoom":8, "choices":[...], "answer":<index>, "time":20 }  photo starts zoomed in on (fx%,fy%) and zooms out; scored like mc
- sound:   { "kind":"sound", "prompt":"What's that sound?", "audio":"data:audio/mp4;base64,...", "choices":[...], "answer":<index> }  TV plays the clip (Play again button); scored like mc. Optional "video":"data:video/mp4;base64,..." is shown with the answer.
           Leave out "choices" to have players type: { "kind":"sound", ..., "answer":"A tea kettle", "accept":["kettle","boil water"], "time":60 }. An answer is right when every word of any "accept" entry starts a word in it; the host can click answers on the TV to overrule
           zoom works the same way without "choices": { "kind":"zoom", ..., "answer":"Grandpa", "accept":["gramps"], "exact":true }. "exact" compares the whole answer, for names that start alike
Scoring: mc/tf 500 + up to 500 speed bonus; closest/tap 1000/700/400 then 150; order 1000 x share in right spot; vote 500 with majority, 100 otherwise; typed sound 1000; typed zoom 500 + speed bonus.
