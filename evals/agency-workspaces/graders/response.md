---
type: regex
target: last_message
pattern: 'get_platform_info|organization|connector|connection'
flags: 'i'
match: contains
---
The answer prescribes one connection per workspace, a scope check before every batch, and explains that each connection signs in through the host's own SparkleTree sign-in.
