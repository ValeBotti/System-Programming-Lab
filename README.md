# System Programming in .NET

Teach myself how an application interact whit the operating system, the hard disk, the RAM and runtime in .NET.

## Concepts

1. File dimensions
2. Chunking and RAM management
3. Streams and Asynchronous I/O
4. Concurrency and parallelism
5. Benchmark and Performance Monitoring
6. Architecture and software design

## The exercise: Solution - File Processing Lab

I created two .NET console programs:
 1. **FileMaker**: this program will create n text files.
 2. **FileSeparatorFinder**: this program will read the files created by FileMaker, find the separator used in each file, and split them accordingly.

# FileMaker

 This console application will create n text files with random content.
 The content is composed of multiple txt files divided by a separator that serves as a delimiter which comes always at the beginning of the next txt file.

## File characteristics (200 files):

### 1. File size
Each file has a size ranging from 1 KB to 1 GB and 0.
File number distribution:

- 1% -> size 0.
- 10% -> from 1 KB to 10 KB.
- 20% -> from 10 KB to 1 MB.
- 50% -> from 1 MB to 10 MB.
- 15% -> from 10 MB to 100 MB.
- 3% -> from 100 MB to 500 MB.
- 1% -> from 500 MB to 1 GB.

### 2. New line
New line characters are control characters used to indicate the end of a line and the beginning of a new one.
When processing a text, we look for these characters to identify where each line ends. The line ending format depends on the operating system.

- [Linux] Line Feed (LF) -> e.g. 0A
- [Windows] Carrige Return + Line Feed (CR LF) -> e.g. 0D 0A
- [old MAC] Carrige Return (CR) -> e.g. 0D

### 3. Separator
The separator is a string that delimit the starting point of a new subfile.         
It usually contains ASCII control characters.

#### CONTROL CHARACTERS

They correspond to ASCII decimal codes 0–31 and 127 (DEL).

| DEC | HEX | SYMBOL |             NAME              |
|:---:|:---:|:------:|:-----------------------------:|
|  0  | 00  |  NUL   |        Null character         |
|  1  | 01  |  SOH   |       Start of Heading        |
|  2  | 02  |  STX   |         Start of Text         |
|  3  | 03  |  ETX   |          End of Text          |
|  4  | 04  |  EOT   |      End of Transmission      |
|  5  | 05  |  ENQ   |            Enquiry            |
|  6  | 06  |  ACK   |          Acknowledge          |
|  7  | 07  |  BEL   |          Bell, Alert          |
|  8  | 08  |  BS    |           Backspace           |
|  9  | 09  |  HT    |        Horizontal Tab         |
| 10  | 0A  |  LF    |           Line Feed           |
| 11  | 0B  |  VT    |      Vertical Tabulation      |
| 12  | 0C  |  FF    |           Form Feed           |
| 13  | 0D  |  CR    |        Carriage Return        |
| 14  | 0E  |  SO    |           Shift Out           |
| 15  | 0F  |  SI    |           Shift In            |
| 16  | 10  |  DLE   |       Data Link Escape        |
| 17  | 11  |  DC1   |  Device Control One (XON)     |
| 18  | 12  |  DC2   |       Device Control Two      |
| 19  | 13  |  DC3   |  Device Control Three (XOFF)  |
| 20  | 14  |  DC4   |      Device Control Four      |
| 21  | 15  |  NAK   |      Negative Acknowledge     |
| 22  | 16  |  SYN   |       Synchronous Idle        |
| 23  | 17  |  ETB   |   End of Transmission Block   |
| 24  | 18  |  CAN   |            Cancel             |
| 25  | 19  |  EM    |        End of Medium          |
| 26  | 1A  |  SUB   |          Substitute           |
| 27  | 1B  |  ESC   |            Escape             |
| 28  | 1C  |  FS    |        File Separator         |
| 29  | 1D  |  GS    |        Group Separator        |
| 30  | 1E  |  RS    |        Record Separator       |
| 31  | 1F  |  US    |         Unit Separator        |
| 127 | 7F  |  DEL   |            Delete             |

#### Separator variations
- Only non-printable ASCII characters.
- Mix of printable and non-printable ASCII characters.
- Very short (1-3 characters).
- Normal length (4-100 characters).
- Very long (more than 100 characters).
- Longer than the read buffer.
- Contains regex special characters (e.g. `.`, `*`, `|`, `\`).
- Made of repeated characters or patterns (e.g. `aaaa`, `abab`).
- Starts, ends, or is made only of spaces and tabs.
- Contains non-ASCII characters (e.g. accents, emoji).
- Spans multiple lines (contains `\n`).

### 4. Content
Random content of each file is generated using a combination of random words, sentences, and paragraphs. The content is designed to simulate real-world text data.

- Very long paragraphs (more than 1000 words).
- Very short paragraphs (1-10 words).
- Empty segments (separators with no text in between).
- Contains control characters (e.g. `\x00`, `\x1F`).
- Very long lines without line breaks.
- Leading or trailing blank lines and spaces in segments.
- Repeated paragraphs or lines.
- Only numbers or symbols.