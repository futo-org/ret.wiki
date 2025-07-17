ret is based on a tool I wrote many years ago for firmware hacking (https://s1.danielc.dev/re64). It was useful enough for us that I decided to rewrite it to be more useful, faster, smaller, and better in every way. Ret is the product of a few weeks of hacking.

ret is a replacement for tools like this:
- https://shell-storm.org/online/Online-Assembler-and-Disassembler/
- https://armconverter.com/

These tools are useful but not well polished. shell-storm fetches from a server and refreshes the page each time you run it. UI is not great.

Not only is Ret more polished, but it works completely client-side, meaning it won't connect to a server to do anything by default.

## Deployed version
The release version bundles 4 different ret binaries compiled for different architectures. This is done mainly to reduce page load times
(14mb to bundle all architectures, 1-2mb for one).