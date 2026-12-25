---
type: regex
target: last_message
pattern: 'template|still|draft|daily limit'
flags: 'i'
match: contains
---
The answer lists templates first, offers a still or draft, explains the daily render limit and waits for confirmation before render_video.
