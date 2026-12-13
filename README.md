# OEIS A259667. Catalan residues at Mersenne indices

Let $a(n) = C_n \bmod 6$ ([OEIS A259667](https://oeis.org/A259667)). This repository gives the exact ternary characterization of $a(2^k - 1)$ (`mersenne_residue`), proves the joint equivalence of both proposed exception lists with the presence of digit $2$ in the base-$3$ expansion of $2^k - 1$ for $k > 8$ (`conjectures_iff_ternary`, following Jianing Song's OEIS comment), and establishes the uniform upper bound of at most $2^{m+1}$ exceptions in any block of $2 \cdot 3^m$ consecutive exponents (`exceptional_count`). Both full exception-list conjectures remain open.

## Formalized declarations

| Kind | Declaration |
| --- | --- |
| Theorems | `OeisA259667.mersenne_residue`, `OeisA259667.conjectures_iff_ternary`, `OeisA259667.exceptional_count` |
| Definition | `OeisA259667.a` |

## Verification

Run `./verify.sh` at root (`v4.33.1`) or inside `palomar/` (`v4.35.0`) after `lake exe cache get`. Licensed under the Apache License, Version 2.0.
