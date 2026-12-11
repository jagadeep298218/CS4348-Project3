12-08-2026 2:55 AM -06:00 — Project setup

I am going to use Python for this. The header gets the first 512 bytes of the file and each B tree node gets its own block after that. I want to get the header working first so I have a file I can open again when I start writing nodes.

I still need to work out how to split a full node with only three nodes in memory. I can start with inserts into one node and come back to splits once I can read back what I wrote.

12-08-2026 2:55 AM -06:00 — Session 1 start

I am starting with create. It should write one block with 4348PRJ3 at the front. The root id is zero since there are no nodes yet. The next block id is one since block zero is already taken by the header.

I will check that the file is 512 bytes and that the next block id reads back as one in big endian. Then I will run create again on the same file. It should give an error and leave the file alone.

12-08-2026 10:02 AM -06:00 — Session 1 end

Create works now. I checked that the file is 512 bytes and read back the magic bytes and both ids. I tried create on a file that already had some text in it. It gave an error and the text was still there. I also checked what happens with missing arguments and a missing folder.

Getting the first two commits onto GitHub took longer than writing create. The push went through after signing in with the GitHub CLI. Next session I want to write one node and read it back from block one before I try inserting into it.

12-08-2026 10:49 AM -06:00 — Session 2 start

Create works so I will write one node to block one and read it back. Then I will insert a few keys out of order and check that they come back sorted with the right values. Splits can wait.

12-08-2026 2:11 PM -06:00 — Session 2 end

I counted the fields wrong at first so the node would not pack. I fixed the count and checked the file after inserting 19 keys out of order. They were sorted and the values still matched. A full node gives an error for now. Next I want to add search.

12-08-2026 2:32 PM -06:00 — Session 3 start

Insert works for one node now. I will add search and try it after closing and reopening the index. I want to check that it prints the right key and value and gives an error if the key is missing.

12-08-2026 5:34 PM -06:00 — Session 3 end

Search works for one node. I ran it after the insert command had closed the file and got the right values back. I checked a missing key and an empty file made by create. Both gave an error and search left the index bytes alone. Next I want to split the root when it fills up.

12-08-2026 8:53 PM -06:00 — Session 4 start

Search works for one node now. I will split the root when it fills up and then handle full child nodes too. I want to check that search still finds the keys after a split and that the parent ids are right. I need to keep it to three nodes in memory.

12-08-2026 10:21 PM -06:00 — Session 4 end

Root and child splits work now. I tried 1500 keys in each of three different orders. Search found them all and the parent ids matched. I updated the parent ids for moved children right in the file so I did not have to load a fourth node. Next I want to add csv load.

12-08-2026 11:18 PM -06:00 — Session 5 start

Insert can split nodes now so I can use the same code for csv load. I will read one row at a time and check that each row has a key and a value before passing it to insert.

I want to load enough pairs to split a node and then use search to check a few values. I will also try a row with a bad number and see if the error tells me which line went wrong.

12-09-2026 1:51 AM -06:00 — Session 5 end

Csv load works now. I loaded 500 shuffled pairs and checked that the root had split. Search found the values I tried.

I put a bad number on line two and the error showed the line. The first row was still in the index and the row after the error did not get loaded. Next I want to walk the tree in order for print and extract.

12-10-2026 6:06 PM -06:00 — Session 6 start

Csv load works now. I want to walk the tree in key order and use the same walk for print and extract. I need to check that the keys moved up during splits show up too.

I will load some pairs out of order and compare what print shows with what extract saves. I will also try extracting to a file that already exists and make sure it stays the same.

12-10-2026 10:19 PM -06:00 — Session 6 end

Print and extract use the same walk now. I loaded 1501 shuffled pairs and both outputs matched the sorted list. The walk keeps track of where to go back using block ids so it only needs one node at a time.

I tried extracting over a file with text in it and the text stayed there. An empty index gave empty output too. Next I want to run through all the commands together and check more bad inputs.

12-11-2026 12:01 AM -06:00 — Session 7 start

All six commands are in place now. I want to run them together on a fresh index. I will load enough rows to split the tree. Then I will search for a few keys and check that print and extract give me the same pairs in order.

I will also try a damaged index and a few bad inputs. For the commands that write files I want to check that an error leaves existing files alone where it should.

12-11-2026 2:46 AM -06:00 — Session 7 end

I ran all six commands together. I extracted 2401 pairs and loaded them into a fresh index. Print gave me the same sorted list from both indexes.

I cut one byte off a copy of the index and the commands gave errors. Bad numbers and a duplicate key were rejected too. Create and extract left the files that were already there alone. I did not need to change the code. Next I want to finish the readme and check the submission zip.

12-11-2026 4:35 PM -06:00 — Session 8 start

The commands passed the full run last session. I will write the readme with examples for each command and explain what files are in the repo. Then I will try the examples on a fresh index to make sure they work as written.

I will also check that the working tree is clean and make the submission zip with the Git history included. I want to open the zip and check that the program and devlog are both there.

12-11-2026 5:37 PM -06:00 — Session 8 end

I finished the readme and ran all six examples in a fresh folder. Search printed the pair I expected and the print and extract outputs matched.

I unpacked a test zip and checked that it had the Git history and that the program could still run as an executable. I will make the final zip after committing this entry so it has the whole devlog.
