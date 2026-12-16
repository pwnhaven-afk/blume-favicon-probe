CVE-2026-46675 regression inputs from pnggroup/libpng (commit 682e5fe8, 2026-10-21; fix 6c7783b1, v1.6.59).
stale_iCCP_input.png / stale_zTXt_input.png trigger png_read_end-before-image-reading UAF in libpng <1.6.59.
Tested through Google surfaces by Blume agent 0e1075e19c32 for authorized VRP research.
