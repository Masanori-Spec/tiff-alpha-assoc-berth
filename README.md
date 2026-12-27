# TiffAlphaAssocBerth

[配布ZIPをダウンロード](./TiffAlphaAssocBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Reversible TIFF RGB16 associated-to-unassociated alpha normalization, only where exactly representable.**

TIFF's ExtraSamples=1 means the stored RGB components are associated (premultiplied) with alpha. A straight-alpha processing pathway may want ExtraSamples=2 and the unassociated code values. For each stored channel p, alpha a, and M=65535, the exact straight code is q=p*M/a. Conversion is permitted only when a>0, p≤a, and q is an integer. Then q*a/M=p is the exact inverse. No rounding, guessing, clamping or recovery of unknown hidden colors.

The converter replaces only RGB samples and the two-byte ExtraSamples tag value. Alpha samples, byte order, strips and their physical order, all other tag and field bytes, zero padding, and file size are invariant. A receipt contains original/candidate hashes and per-strip hashes/offsets, not a copy of pixel data.

## Use
Python 3.9+ standard library only. Offline, no input execution.

~~~sh
python3 tiff_alpha_assoc_berth.py audit associated.tif
python3 tiff_alpha_assoc_berth.py normalize associated.tif new-output
python3 tiff_alpha_assoc_berth.py restore new-output/candidate.tif new-output/receipt.json restored.tif
~~~

PASS means strict storage invariants and the complete inverse held. HOLD (exit 2) emits no converted image if eligibility fails. Output directories and restored paths must not exist; originals are never overwritten. Keep the receipt and original. Hash associations are integrity checks, not signatures.

## Scope
- Classic TIFF, II or MM, single IFD / ordinary RGB16 (PhotometricInterpretation=2, SamplesPerPixel=4, BitsPerSample=16 each), one ExtraSamples=1 tag and SampleFormat unsigned integer or default. Chunky PlanarConfiguration=1, Compression=1, tight strips, default/top-left orientation and normal fill order. No TIFF tiles.
- Required geometry/strip tags, optional resolution rational pair and ResolutionUnit together, optional normal orientation/fill order and UINT sample format. Strict sorted unique tags; every tag/strip/IFD extent disjoint, even-aligned where required; unreferenced bytes must be zero. All non-target bytes are preserved.
- Dimensions each ≤16,384; 1,048,576 pixels, ≤16,384 strips, 16 MiB file cap. Strip arrays and exact extents validated.
- Alpha zero, even if stored RGB is zero, is HOLD: the originally intended straight color is not recoverable. Associated channels above alpha (possible in extended luminous interpretations) or channels requiring a rounded division are HOLD. No handling of physical/calibrated values, special/unknown tags, ICC, non-default orientation, color maps, tiled/compressed data, planar-separate, multipage, BigTIFF, unspecified/multiple alpha or overlaps.
- No semantic inference from a tag absence. The tool keeps the given alpha code and changes only its declared storage association in the restricted algebraically exact case. It does not guarantee color-managed display, interpolation, filtering, downstream compositing or material behavior.

## Existing alternatives / difference
ImageMagick already interprets the ordinary associated and straight TIFF preflight correctly; libtiff exposes both raw and high-level associated raster APIs. GDAL's raw band API exposes the actual samples rather than automatically returning straight values. This is an explicit format normalization for users needing the straight representation, not a claim that such raw APIs are wrong. It differs from generic convert/re-save because unchanged field bytes, strips, alpha and zero padding are guaranteed, with byte-perfect inversion and strict HOLD for nonrepresentable values. TiffGraySenseBerth concerns grayscale photometric polarity, TiffPlaneBerth planar arrangement, TiffPalettePrecisionBerth indexed color precision; this concerns associated alpha and exact RGB16 division.

## Verification
- Independent construction-first oracle: 1,226 cases (613 II and 613 MM), 873,235 pixels, 2,935 strips, all 65,535 positive alpha values and all 827,340 representable (alpha, single straight-code) pairs, 2,197,715 changed RGB codes, 7,270,352 original bytes restored exactly. Static file-level HOLD 29 normalize / 20 restore. Independent rational witness also tests 65,519 noninteger cases p=1.
- Ordinary 3×2 preflight: Pillow 13.0.0 decoded exact-associated and straight 8-bit versions the same, but its 16-bit-associated to 8-bit preview differed from the straight 16-bit source preview at low alpha. GDAL 3.10.3 returned the correct respective stored values, not a wrong decode. ImageMagick Q16 returned exact full straight RGBA16 from both 16-bit normal inputs. This is a specific compatibility/workflow observation, not a general TIFF error.
- Formal normal candidate/reference 24 pairs: ImageMagick 7.1.1-43 Q16 and GDAL 3.10.3 each 48 reads, 2,152 pixels, exact full RGBA16 codes. Pillow 13.0.0 additionally 48 reads / 2,152 pixels exact high-byte preview, not 16-bit equivalence. Total native 144 reads / 6,456 pixels, of which 96 reads / 4,304 pixels full 16-bit.
- CLI smoke six calls, exact restore and no overwrite.

Only passive synthetic static image fixtures included. Normal candidate/reference only in the native suite; no HOLD or associated preflight inputs sent to the formal native tools. No audio/assets/external subjects.

Replay with Pillow, ImageMagick Q16, and a Python with installed GDAL bindings (set GDAL_PYTHON if needed):
~~~sh
sh tests/verify_release.sh replay
~~~
Independent Python oracle (standard library):
~~~sh
python3 tests/oracle.py oracle-fresh
~~~
Version strings are included in evidence; a different native environment may alter evidence. See docs/.
MIT License.
