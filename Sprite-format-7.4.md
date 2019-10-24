| Binary(little endian)| Type | Readable |
| --- | --- | --- |
| [86][EA][B9][41] | 4 bytes | spr_version (1102703238‬) |
| [0F][27] | 2 bytes | spr_count (9999) |
| [42][9C][00][00] | 4 bytes | offset sprite 1 |
| [47][9C][00][00] | 4 bytes | offset sprite 2 |
| ... | 4 bytes | ... |
| [??][??][??][??] | 4 bytes | offset sprite 9999 |

To get the offset you need to skip 6 bytes and get every other 4 bytes. 6 + (4 * i). 

to get to the data you need to find an offset of a sprite and jump that offset based on the begining of the file.

Here is how the data from sprite is stored:

| Binary(little endian)| Type | Readable |
| --- | --- | --- |
| [F8][F8][F0] | 3 bytes | transparent color |
| [00][00] | 2 bytes | length in bytes of sprite data |
| [F8][F8][F0] | 3 bytes | transparent color |
| [04][0C] | 2 bytes | length in bytes of sprite data |
| [00][00] | 2 bytes | transparent count |
| [00][04] | 2 bytes | colored count |
| [56][51][00] | 3 bytes | pixel 1 |
| [56][67][4D] | 3 bytes | pixel 2 |
| ... | 3 bytes | ... |
| [XX][XX][XX] | 3 bytes | pixel 1024 | 



