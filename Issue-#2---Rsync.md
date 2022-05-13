# Rsync ([#510](https://github.com/withfig/autocomplete/issues/510))
## Issue description & Requirements
In contrast to the implementation of Cloudflared, we wanted to select a previously opened issue by someone else and attempt to implement autocomplete for a tool with which we were unfamiliar.

We chose issue [#510](https://github.com/withfig/autocomplete/issues/510), which requested the inclusion of autocomplete for the rsync tool and had been opened since August 23, 2021.

Rsync is a free software application that copies files and directories between hosts on Unix and Linux-like systems. Rsync is called a lightweight application because file transfers are incremental; after the initial full transfer, only modified bits in files are transmitted. By syncing data to a remote machine located outside a firewall, Rsync is frequently used to provide offsite backups. It is also used for website mirroring.

Many websites regard the `man` page to be a frightening, therefore we want to incorporate autocomplete to make it simpler and less prone to user error.

We needed to pay close attention to all commands, subcommands, options, and default values in the CLI's documentation and `man` file in order to provide the most accurate autocomplete suggestions available. We had to dig deep through a large number of pages in this sort of way:

```
rsync  version 2.6.9  protocol version 29
Copyright (C) 1996-2006 by Andrew Tridgell, Wayne Davison, and others.
<http://rsync.samba.org/>
Capabilities: 64-bit files, socketpairs, hard links, symlinks, batchfiles,
              inplace, IPv6, 64-bit system inums, 64-bit internal inums

rsync comes with ABSOLUTELY NO WARRANTY.  This is free software, and you
are welcome to redistribute it under certain conditions.  See the GNU
General Public Licence for details.

rsync is a file transfer program capable of efficient remote update
via a fast differencing algorithm.

Usage: rsync [OPTION]... SRC [SRC]... DEST
  or   rsync [OPTION]... SRC [SRC]... [USER@]HOST:DEST
  or   rsync [OPTION]... SRC [SRC]... [USER@]HOST::DEST
  or   rsync [OPTION]... SRC [SRC]... rsync://[USER@]HOST[:PORT]/DEST
  or   rsync [OPTION]... [USER@]HOST:SRC [DEST]
  or   rsync [OPTION]... [USER@]HOST::SRC [DEST]
  or   rsync [OPTION]... rsync://[USER@]HOST[:PORT]/SRC [DEST]
The ':' usages connect via remote shell, while '::' & 'rsync://' usages connect
to an rsync daemon, and require SRC or DEST to start with a module name.

Options
 -v, --verbose               increase verbosity
 -q, --quiet                 suppress non-error messages
     --no-motd               suppress daemon-mode MOTD (see manpage caveat)
 -c, --checksum              skip based on checksum, not mod-time & size
 -a, --archive               archive mode; same as -rlptgoD (no -H)
     --no-OPTION             turn off an implied OPTION (e.g. --no-D)
 -r, --recursive             recurse into directories
 -R, --relative              use relative path names
     --no-implied-dirs       don't send implied dirs with --relative
 -b, --backup                make backups (see --suffix & --backup-dir)
     --backup-dir=DIR        make backups into hierarchy based in DIR
     --suffix=SUFFIX         set backup suffix (default ~ w/o --backup-dir)
 -u, --update                skip files that are newer on the receiver
     --inplace               update destination files in-place (SEE MAN PAGE)
     --append                append data onto shorter files
 -d, --dirs                  transfer directories without recursing
 -l, --links                 copy symlinks as symlinks
 -L, --copy-links            transform symlink into referent file/dir
     --copy-unsafe-links     only "unsafe" symlinks are transformed
     --safe-links            ignore symlinks that point outside the source tree
 -k, --copy-dirlinks         transform symlink to a dir into referent dir
 -K, --keep-dirlinks         treat symlinked dir on receiver as dir
 
 ...
```

Due to the fact that fig is only available for MacOS, all testing were conducted on a MacOS-based device.
## Changes to the source code files
The feature was added in `rsync.ts`.

Rsync as two arguments: `src` and `destination`.  
![image](https://user-images.githubusercontent.com/39312512/168230742-d05793c5-8086-4c37-a768-ccfd3bd248d6.png)

But what makes it difficult is the number of possible options and their interdependencies. For instance, the `—acls` command can be used in conjunction with `—perms`:

![image](https://user-images.githubusercontent.com/39312512/168230796-9cd3f0fe-2372-4b3b-a2c7-10612bf5ee8c.png)
## Design of the fix
Fig went to considerable lengths to ensure that any new autocomplete features were consistent and adhered to the same `type`.

The first thing we needed to establish was how rsync could be added to the autocomplete. For it, we began by analyzing existing tools on fig, such as `deno`, `git`, and `node`. Then, we examined some of the recently closed PRs to see if the core contributors had any recommendations or pointed out common issues.

We were optimistic that by taking this method, we could learn with all the information provided in the project and that we could assist and add the autocomplete for `fig`.

**Plan of action:**

We began by comprehending the structure of several rsync commands in order to comprehend the dependencies and correlations between options. We examined the man/help pages thoroughly and began by arranging the options.

While adding new choices, we had to test to ensure that everything was being added correctly and that some options were being introduced with additional functionality. For instance, some options required that a directory be added subsequently, and we needed to have this tested and operational.

After ensuring that everything was operating well, we opened the PR ([#1094](https://github.com/withfig/autocomplete/pull/1094/)) and were required to adhere to all of the guidelines.

![image](https://user-images.githubusercontent.com/39312512/168230858-ace4cfa0-2034-48f8-a861-5cd89923650b.png)

After the PR was opened the pipeline started verifying the added completion and passed with all green.

![image](https://user-images.githubusercontent.com/39312512/168230891-7d0e3750-8b0c-49a5-bbd2-46751cd035b5.png)

One of the core contributors gave some feedback and requested some changes, after all was resolved he proceeded to merge the PR.

![image](https://user-images.githubusercontent.com/39312512/168230933-8c4c5c80-9e1a-4b90-bbea-601b0d6c038f.png)

After fixing everything, he accepted and thanked us for our efforts:

![image](https://user-images.githubusercontent.com/39312512/168230982-023b0416-bffd-4004-a3e5-b43865e9cc7f.png)

This work and contribution reinforced our belief in the value of contributing to open source projects. If anything is missing and you require it, you may simply add it yourself. The fig community is so friendly and helpful that you forget about the massive mountain ahead of you! This effort aided in the thorough understanding of the rsync and revealed capabilities that we were unaware existed.

In the end rsync addition was mentioned in fig newsletter:

![image](https://user-images.githubusercontent.com/39312512/168231007-a574d0a1-4004-4faf-9cee-3d9bdf5de284.png)