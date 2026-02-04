## General guidelines 

The [masterlist](https://docs.google.com/spreadsheets/d/1YhK-3i2KwuVabo1GbZSgVjAUbavEICCMKi5v-EhNq80/edit?gid=954203120#gid=954203120&fvid=1572076839) is the simplest way that MycetOS shares data on compounds being screened against *M. mycetomatis*. 

Anyone is welcome to add data, but please follow the rules outlined below:

- Make sure to add compounds to the MyOS compounds tab (normally the default screen).
- Always add compounds using the lowest available MYOS codes!
- Please use Ctrl + F to search the list before adding a new compound - we suggest looking up the SMILES string and ChemDraw generated name.
- Include **at least** the SMILES or chemical name for your compounds to ensure there is no ambiguity. More data is always better, though!
- Do not delete any data added by another user without consulting the broader group. If you think there is an error, e.g. duplication, highlight the relevant info and add a comment, and if possible mention it on GitHub or at a meeting. 
- When new screening data is uploaded, the relevant lines will be highlighted in **yellow**. The highlight should be removed once the data has been processed / incorporated into more permanent forms, e.g. added to the SAR charts on the Wiki. 

*If possible, make updates while signed into a google account - this makes it easier to trace what's going on if something does go wrong!*

## Naming conventions for MYOS codes 

**Format:** MYOS_XXXXX_YY_ZZ

*Note that we generally refer to compounds by the truncated code, i.e. MYOS_00304_00_01 is called MYOS304.*

(i) The XXXXX 5-digit code is assigned to unique chemical structures. For this naming purpose, stereoisomers of a compound are considered unique structures. (eg: racemic mix and enantiomerically pure versions of a compound will receive unique XXXXX codes.)

(ii) YY is the salt form

(iii) ZZ is the batch number suffix and starts from 01. A compound that is re-synthesied will receive a unique incremental batch number suffix ZZ but the same XXXXX_YY prefix as the compound from the first batch, if its structure and salt form are the same as the first batch compound. Otherwise, just assign a new XXXXX and/or YY if either/both deviates from the first batch; the ZZ then resets to “01”.

(iv) If the **same batch** of the same compound (i.e. MYOS code is identical) is re-tested for biological activity, the result will be put on a separate line. The re-tested compound will receive the same MYOS code as the first time it was tested, but will acquire a new ascending number (as it is on a new line).

### Example

![MYOS masterlist formatting example](https://github.com/user-attachments/assets/3e85349f-c65f-4112-9e26-df1b8e4d1968)

