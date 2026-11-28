# Third-party notices

This file lists the third-party material that this repository credits, so that a source or binary release can ship it unchanged. It states what was taken, where it sits, under which licence, and what is still to be confirmed. It is a record kept by the maintainers of this fork; it is not legal advice, and the wording is reviewed by the maintainers before anything is distributed.

The original `LICENSE` file is unchanged. Nothing here replaces it.

## 1. This repository

This repository is a fork of the native recompiler that its README calls ps2-native-recomp: MIT licence, Copyright (c) 2026 Samir Nuri and exoteric33 (see `LICENSE`), which is itself built on [ps2-web-recomp](https://github.com/snuri00/ps2-web-recomp) by Samir Nuri (MIT). The original notices are kept. Changes made in this fork are under the same MIT licence. Full text: section 5.1.

## 2. Material carried in the source tree

| Component | Licence | Holder | What was taken | Where |
| --- | --- | --- | --- | --- |
| Play! | BSD 2-clause (section 5.2) | Jean-Philip Desjardins, 2006-2026 | The MPEG-2 variable-length code, DCT coefficient and scan tables, adapted. Conservatively also the memory-swizzle block tables, whose 32-bit and depth block tables are value-identical to Play!'s | `runtime/src/ipu/tables.hpp` (whole file), `runtime/src/ipu/ipu.cpp` (users of the tables), `runtime/src/gs/gs.cpp` lines 139 to 147 (`kBlock32`, `kBlockZ32`, `kColumn32`, `kBlock16`, `kBlock16S`, `kBlockZ16`, `kBlockZ16S`, `kColumn16`, `kColumnWord`); the notice text is repeated in `runtime/src/ipu/NOTICE` |
| `puff.c` (zlib contrib) | zlib-style (section 5.4) | Mark Adler, 2002-2013 | The canonical Huffman table construction and the RFC 1951 block decoding, rewritten in C++ (an altered version, marked as such) | `runtime/src/gs/gpu/gpu.cpp`: the notice at lines 1431 to 1453 and the decoder that follows it; the RFC 1951 length and distance tables are repeated at lines 1494 to 1498 and 1761 to 1764 |
| ps2sdk | Academic Free License 2.0 (section 5.5) | The ps2sdk authors | Behaviour of IOP modules, export numbers and structure layouts reimplemented from the public source, not copied code | `runtime/src/iop/` (`cdvd.cpp`, `cdvdfsv.cpp`, `io.cpp`, `libs.cpp`, `romdir.cpp`, `sif.cpp`, `hw.cpp`), `runtime/src/disc.cpp`, `runtime/src/gs/gs.cpp`, `runtime/src/gs/gif.cpp`, `runtime/src/kernel.cpp` |
| mymc (Ross Ridge) | Public domain according to the file that cites it; the licence of the repository could not be confirmed. Licence to be confirmed | Ross Ridge | The memory-card error-check bytes (ECC) algorithm and the card layout | `runtime/src/iop/sio2.cpp` lines 252 to 285, `scripts/mcformat.py` |
| MAME and libchdr | BSD 3-clause (section 5.3) | Aaron Giles, MAMEdev and contributors | The CHD v5 file layout and the LZMA dictionary alignment (a carried notice, not code read only) | `tools/ps2_disc_toolkit/containers.py`, whose header carries the notice |
| maxcso and CISO header | ISC licence (maxcso, Unknown Brackets); Booster 2006 header layout | Unknown Brackets; Booster | Format provenance of the CSO container driver: the public CISO v1/v2 header and block-index specification. No code is known to be taken; licence to be confirmed if any is | `tools/ps2_disc_toolkit/containers.py` |

The on-screen font of `host/quickmenu.cpp` was written for this project (the file says so); it has no licence to carry, and this line exists so that a later reader does not search for one.

### 2.1 Specifications used without copying code

ISO/IEC 13818-2 (MPEG-2 video), RFC 1951 (deflate), RFC 8878 (Zstandard), RFC 9639 (FLAC), the LZMA specification, ECMA-119 (ISO 9660), ECMA-130 (CD-ROM), and public PlayStation hardware documentation.

## 3. Material downloaded at build time and not distributed

This repository distributes none of the following. Each one is downloaded by the user's own machine from its publisher's release page, under the publisher's terms. The licence column is the maintainers' reading and is to be confirmed in the redistribution review.

| Component | Licence note |
| --- | --- |
| llvm-mingw | LLVM licence with exceptions and the licences of its bundled components; some components are LGPL or GPL |
| CMake | BSD 3-clause |
| Ninja | Apache 2.0 |
| Python (embeddable package) | Python Software Foundation licence |
| MinGit (Git for Windows) | GPL 2.0 (Git) and the licences of the bundled tools |
| BusyBox for Windows | GPL 2.0 |
| wgpu-native | MIT or Apache 2.0 |
| SDL2 | zlib licence |
| DirectX Shader Compiler | Microsoft's own terms and the LLVM licence |

If a later release distributes MinGit, BusyBox or any LGPL or GPL piece of llvm-mingw, the corresponding source (or a written offer valid for three years that names the exact source archive and its hash) and the full GPL 2.0 text become a condition of that release. Until then no source offer is owed and none is made.

## 4. GPL check of this tree

The result of `git grep -il "GNU General Public" reforge/base` at the time of writing is empty: no file of this tree carries a GPL licence text. The word `GPL` appears once, in `scripts/mcformat.py` line 13, which says that no GPL code was read or used for that file. The GPL components of section 3 are downloaded tools, not part of this tree.

## 5. Licence texts

One section per licence text, so that a release can ship this file unchanged.

### 5.1 MIT licence (this repository)

```text
MIT License

Copyright (c) 2026 Samir Nuri
Copyright (c) 2026 exoteric33

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### 5.2 BSD 2-clause licence (Play!)

```text
Copyright (c) 2006-2026, Jean-Philip Desjardins
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

 * Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.
 * Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in the
   documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE AUTHOR AND CONTRIBUTORS ``AS IS'' AND ANY
EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE AUTHOR OR CONTRIBUTORS BE LIABLE FOR ANY
DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY
OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH
DAMAGE.
```

### 5.3 BSD 3-clause licence (MAME and libchdr)

```text

Copyright (c) Aaron Giles, MAMEdev, and contributors. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notices,
  this list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright
  notices, this list of conditions and the following disclaimer in the
  documentation and/or other materials provided with the distribution.

* Neither the name of the copyright holder nor the names of any
  contributors may be used to endorse or promote products derived from this
  software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

### 5.4 zlib-style licence (`puff.c`)

```text

Copyright (C) 2002-2013 Mark Adler, all rights reserved
version 2.3, 21 Jan 2013

This software is provided 'as-is', without any express or implied
warranty.  In no event will the author be held liable for any damages
arising from the use of this software.

Permission is granted to anyone to use this software for any purpose,
including commercial applications, and to alter it and redistribute it
freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not
   claim that you wrote the original software. If you use this software
   in a product, an acknowledgment in the product documentation would be
   appreciated but is not required.
2. Altered source versions must be plainly marked as such, and must not be
   misrepresented as being the original software.
3. This notice may not be removed or altered from any source distribution.
```

### 5.5 Academic Free License 2.0 (ps2sdk)

The text below is the licence text of the Academic Free License, version 2.0, as listed by the SPDX licence list.

```text
The Academic Free License
v. 2.0

This Academic Free License (the "License") applies to any original work of authorship (the "Original Work") whose owner (the "Licensor") has placed the following notice immediately following the copyright notice for the Original Work:

     Licensed under the Academic Free License version 2.0

1) Grant of Copyright License. Licensor hereby grants You a world-wide, royalty-free, non-exclusive, perpetual, sublicenseable license to do the following:

     a) to reproduce the Original Work in copies;
     b) to prepare derivative works ("Derivative Works") based upon the Original Work;
     c) to distribute copies of the Original Work and Derivative Works to the public;
     d) to perform the Original Work publicly; and
     e) to display the Original Work publicly.

2) Grant of Patent License. Licensor hereby grants You a world-wide, royalty-free, non-exclusive, perpetual, sublicenseable license, under patent claims owned or controlled by the Licensor that are embodied in the Original Work as furnished by the Licensor, to make, use, sell and offer for sale the Original Work and Derivative Works.

3) Grant of Source Code License. The term "Source Code" means the preferred form of the Original Work for making modifications to it and all available documentation describing how to modify the Original Work.  Licensor hereby agrees to provide a machine-readable copy of the Source Code of the Original Work along with each copy of the Original Work that Licensor distributes.  Licensor reserves the right to satisfy this obligation by placing a machine-readable copy of the Source Code in an information repository reasonably calculated to permit inexpensive and convenient access by You for as long as Licensor continues to distribute the Original Work, and by publishing the address of that information repository in a notice immediately following the copyright notice that applies to the Original Work.

4) Exclusions From License Grant. Neither the names of Licensor, nor the names of any contributors to the Original Work, nor any of their trademarks or service marks, may be used to endorse or promote products derived from this Original Work without express prior written permission of the Licensor.  Nothing in this License shall be deemed to grant any rights to trademarks, copyrights, patents, trade secrets or any other intellectual property of Licensor except as expressly stated herein.  No patent license is granted to make, use, sell or offer to sell embodiments of any patent claims other than the licensed claims defined in Section 2.  No right is granted to the trademarks of Licensor even if such marks are included in the Original Work.  Nothing in this License shall be interpreted to prohibit Licensor from licensing under different terms from this License any Original Work that Licensor otherwise would have a right to license.

5) This section intentionally omitted.

6) Attribution Rights. You must retain, in the Source Code of any Derivative Works that You create, all copyright, patent or trademark notices from the Source Code of the Original Work, as well as any notices of licensing and any descriptive text identified therein as an "Attribution Notice."  You must cause the Source Code for any Derivative Works that You create to carry a prominent Attribution Notice reasonably calculated to inform recipients that You have modified the Original Work.

7) Warranty of Provenance and Disclaimer of Warranty. Licensor warrants that the copyright in and to the Original Work and the patent rights granted herein by Licensor are owned by the Licensor or are sublicensed to You under the terms of this License with the permission of the contributor(s) of those copyrights and patent rights.  Except as expressly stated in the immediately proceeding sentence, the Original Work is provided under this License on an "AS IS" BASIS and WITHOUT WARRANTY, either express or implied, including, without limitation, the warranties of NON-INFRINGEMENT, MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  THE ENTIRE RISK AS TO THE QUALITY OF THE ORIGINAL WORK IS WITH YOU.  This DISCLAIMER OF WARRANTY constitutes an essential part of this License.  No license to Original Work is granted hereunder except under this disclaimer.

8) Limitation of Liability. Under no circumstances and under no legal theory, whether in tort (including negligence), contract, or otherwise, shall the Licensor be liable to any person for any direct, indirect, special, incidental, or consequential damages of any character arising as a result of this License or the use of the Original Work including, without limitation, damages for loss of goodwill, work stoppage, computer failure or malfunction, or any and all other commercial damages or losses.  This limitation of liability shall not apply to liability for death or personal injury resulting from Licensor's negligence to the extent applicable law prohibits such limitation.  Some jurisdictions do not allow the exclusion or limitation of incidental or consequential damages, so this exclusion and limitation may not apply to You.

9) Acceptance and Termination. If You distribute  copies of the Original Work or a Derivative Work, You must make a reasonable effort under the circumstances to obtain the express assent of recipients to the terms of this License.  Nothing else but this License (or another written agreement between Licensor and You) grants You permission to create Derivative Works based upon the Original Work or to exercise any of the rights granted in Section 1 herein, and any attempt to do so except under the terms of this License (or another written agreement between Licensor and You) is expressly prohibited by U.S. copyright law, the equivalent laws of other countries, and by international treaty.  Therefore, by exercising any of the rights granted to You in Section 1 herein, You indicate Your acceptance of this License and all of its terms and conditions.

10) Termination for Patent Action. This License shall terminate automatically and You may no longer exercise any of the rights granted to You by this License as of the date You commence an action, including a cross-claim or counterclaim, for patent infringement (i) against Licensor with respect to a patent applicable to software or (ii) against any entity with respect to a patent applicable to the Original Work (but excluding combinations of the Original Work with other software or hardware).

11) Jurisdiction, Venue and Governing Law. Any action or suit relating to this License may be brought only in the courts of a jurisdiction wherein the Licensor resides or in which Licensor conducts its primary business, and under the laws of that jurisdiction excluding its conflict-of-law provisions.  The application of the United Nations Convention on Contracts for the International Sale of Goods is expressly excluded.  Any use of the Original Work outside the scope of this License or after its termination shall be subject to the requirements and penalties of the U.S. Copyright Act, 17 U.S.C. ¤ 101 et seq., the equivalent laws of other countries, and international treaty.  This section shall survive the termination of this License.

12) Attorneys Fees. In any action to enforce the terms of this License or seeking damages relating thereto, the prevailing party shall be entitled to recover its costs and expenses, including, without limitation, reasonable attorneys' fees and costs incurred in connection with such action, including any appeal of such action.  This section shall survive the termination of this License.

13) Miscellaneous. This License represents the complete agreement concerning the subject matter hereof.  If any provision of this License is held to be unenforceable, such provision shall be reformed only to the extent necessary to make it enforceable.

14) Definition of "You" in This License. "You" throughout this License, whether in upper or lower case, means an individual or a legal entity exercising rights under, and complying with all of the terms of, this License.  For legal entities, "You" includes any entity that controls, is controlled by, or is under common control with you.  For purposes of this definition, "control" means (i) the power, direct or indirect, to cause the direction or management of such entity, whether by contract or otherwise, or (ii) ownership of fifty percent (50%) or more of the outstanding shares, or (iii) beneficial ownership of such entity.

15) Right to Use. You may use the Original Work in all ways not otherwise restricted or conditioned by this License or by law, and Licensor promises not to interfere with or be responsible for such uses by You.

This license is Copyright (C) 2003 Lawrence E. Rosen.  All rights reserved.
Permission is hereby granted to copy and distribute this license without modification.  This license may not be modified without the express written permission of its copyright owner.
```
