12-08-2026 2:55 AM -06:00 — Project setup

I am going to use Python for this. The header gets the first 512 bytes of the file and each B tree node gets its own block after that. I want to get the header working first so I have a file I can open again when I start writing nodes.

I still need to work out how to split a full node with only three nodes in memory. I can start with inserts into one node and come back to splits once I can read back what I wrote.
