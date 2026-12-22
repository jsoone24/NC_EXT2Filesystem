# EXT2 Filesystem

This ext2-style filesystem runs on a simulated disk in memory. You can create
files and directories, inspect inodes and see how the filesystem allocates
blocks as a file grows.

I worked on the original C prototype in 2021 at Soongsil University's Network
Computing Lab (NC Lab). I later used AI coding tools to help fix bugs and
update the build for newer compilers. See the [change log](CHANGES.md) for details.

The disk lasts until you exit the shell. Its format is incompatible with Linux ext2.
For example, `inode.blocks` counts data blocks here, while Linux ext2 counts 512-byte sectors.

## Build and run

Use a C compiler and Make. The disk simulator allocates just over 2 GiB of memory.

```sh
make
./shell
```

The [Makefile](Makefile) enables `-Wall`, suppresses several warnings and allows
implicit function declarations to compile with a warning. Run `make clean` after
leaving the shell to remove the executable and object files.

## Inspect an indirect block

Enter these commands at the `nc22-ext2` prompt on a fresh disk.

```text
format
mount
fill blocks.bin 24577 -c
ls
dumpfileinode blocks.bin
umount
exit
```

The first 12 pointers in the inode address 12 × 2,048 = 24,576 bytes directly.
The last byte needs one more data block. In the dump, `iblock[12]` points to the
indirect block that holds its address. The double and triple indirect pointers,
`iblock[13]` and `iblock[14]`, are still zero.

## Shell commands

### Volume commands
| Command            | Effect                                           |
| ------------------ | ------------------------------------------------ |
| `format [label]`   | Format the simulated disk with an optional label  |
| `mount`            | Read the super block / GDT and prepare for I/O   |
| `umount`           | Release in-memory FS state                       |
| `exit` / `quit`    | Tear down disk and exit                          |

### File operations
| Command                       | Effect                                  |
| ----------------------------- | --------------------------------------- |
| `ls`                          | List entries in current directory       |
| `touch <name>`                | Create an empty file                    |
| `fill <name> <size> -c\|-a`   | Create (`-c`) or append (`-a`) bytes    |
| `cat <name>`                  | Print file contents to stdout           |
| `rm <name>`                   | Remove a file                           |

### Directory operations
| Command           | Effect                                   |
| ----------------- | ---------------------------------------- |
| `cd [name]`       | Change directory (`.`, `..`, or a child) |
| `mkdir <name>`    | Create a directory                       |
| `rmdir <name>`    | Remove an empty directory                |
| `mkdirst <count>` | Create directories named `0` through `count-1` (testing) |

### Diagnostics
| Command                     | Effect                                       |
| --------------------------- | -------------------------------------------- |
| `df`                        | Show free / used block counts                |
| `dumpsuperblock`            | Hex-dump the super block (block 1)           |
| `dumpgd`                    | Hex-dump the group descriptor table          |
| `dumpblockbitmap`           | Hex-dump the block bitmap                    |
| `dumpinodebitmap`           | Hex-dump the inode bitmap                    |
| `dumpinodetable`            | Hex-dump the first two inode-table blocks    |
| `dumpdatablockbyname <n>`   | Hex-dump the data block of a named entry     |
| `dumpdatablockbynum <i>`    | Hex-dump data block at index `i`             |
| `dumpfileinode <n>`         | Print inode number + 15 block pointers       |

### Filename rules

Files use the legacy 8.3 short-name format: up to 8 characters before the
optional `.`, up to 3 after. Letters are uppercased. Allowed characters are
`A–Z`, `a–z`, `0–9`, and `.`. Names like `.bashrc`, `valid_2.txt`,
`nine99999.txt`, or `BIGNAME.LONGEXT` are rejected as invalid.

## Disk layout

| Field                | Value                |
| -------------------- | -------------------- |
| Total volume size    | 2,147,487,744 B (2 GiB + 4 KiB) |
| Sector size          | 1024 B               |
| Block size           | 2048 B (= 2 sectors) |
| Total sectors        | 2,097,152 + 4        |
| Total blocks         | 1,048,578            |
| Block groups         | 64                   |
| Blocks per group     | 16,384               |
| Total inodes         | 1,024                |
| Inodes per group     | 16                   |
| Reserved inodes      | 11 (in group 0)      |
| Inode size           | 128 B                |
| Volume label         | `EXT2 BY NC`         |

Each block group starts with a superblock, group descriptors and two allocation bitmaps.

```
+----+----+----+----+-------------------+--------------------------+
| SB | GD | BBM| IBM|   Inode table     |       Data blocks        |
+----+----+----+----+-------------------+--------------------------+
  1    1    1    1         13                  16367 blocks
```

The boot block precedes group 0.

## Implementation

- [shell.c](shell.c) parses commands. [ext2_shell.c](ext2_shell.c) connects them to the filesystem.
- [ext2.c](ext2.c) implements allocation, lookup, reads and writes. The inode has 12 direct pointers and one pointer for each of the three levels of indirection.
- [ext2.h](ext2.h) defines the disk structures. Each 2,048-byte directory block holds 64 entries of 32 bytes.
- [disksim.c](disksim.c) reads and writes sectors in memory. A filesystem block spans two sectors.
