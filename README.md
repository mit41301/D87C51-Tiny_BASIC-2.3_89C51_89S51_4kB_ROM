# 8051 with 4kB EPROM(FLASH)

<img width="982" height="654" alt="Github-1" src="https://github.com/user-attachments/assets/1ea64fbb-1379-431f-9644-cf026499901b" />

## D87C51 with 4kB EPROM

<img width="1488" height="992" alt="Github-3" src="https://github.com/user-attachments/assets/a41a942e-3a1a-4039-ba5b-b3a06ecfc70d" />

### AT89S51 with Tiny BASIC 2.3

<img width="1488" height="992" alt="Github-2" src="https://github.com/user-attachments/assets/cf0d3f0e-5488-4aa1-aff3-65e1e3e3d345" />


                           
                           Tiny Basic
                 Metalink-Compatible/Version 2.3

                         April 25, 1992


Tiny  Basic  was  originally  written  using  the  Intel  8031/51 
assembler.   The  latest  previous version  that  I've  found  is 
version 2.2, in the file TB-51.ZIP.  I've converted the  original 
TB51.SRC,  TBPARS.SRC,  and TBMATH.SRC files into a  single  .ASM 
file  that is compilable under Metalink's ASM51.EXE  8051  Cross-
Assembler (V1.2h).

Unfortunately,  ASM51.EXE  has  a  problem  using  strings   with 
embedded  blanks as macro call parameters, so it is not  possible 
to  construct a macro that would be comparable to the %INS  macro 
that  was in the original Intel-compatible version of Tiny  Basic 
(V2.2).   Therefore,  I've  taken the liberty  of  replacing  the 
original TBACEY.SRC Basic ROM program with a smaller sample Basic 
program  that uses multiple 'DW' and 'DB' statements.  If  anyone 
knows of a version of Metalink's assembler that doesn't have this 
problem, or if someone can convince Metalink to add this  feature 
to their assembler or fix this problem, then the effort that  has 
gone into this conversion would have been worth it!


Archive Contents:

          READ.ME        - This file.
          TB51ML23.ASM   - Metalink-compatible Assembler Source
                           for Tiny Basic (V2.3).
          TB51ML23.HEX   - Assembled Hex file for TB51ML23.ASM.
          TB51ML23.LST   - Listing file for TB51ML23.ASM.


Jim Lum
CompTech Systems, Inc.
481A Carlisle Drive
Herndon, Virginia 22070

(703) 471-8333  

Connect with **9600 baud** and press "**C**" to **START** tiny **BASIC-2.3**  

[Tiny BASIC](https://ftp.funet.fi/pub/microprocs/8051/signetics-bbs/TB51ML23.ZIP)  

The Mandelbrot Set code can be found at [Rosetta Code](https://rosettacode.org/wiki/Mandelbrot_set#Tiny_BASIC)  
