# JPEG-Style Image Compression from Scratch

A grayscale image codec that follows the baseline JPEG pipeline: 8 x 8 block DCT, quantization, zig-zag scanning, run-length coding and Huffman coding, together with the matching decoder. The DCT comes from SciPy. Every other stage, including the Huffman coder and the compressed file format, is written in Python and NumPy.

Course project, CS 663 (Digital Image Processing), IIT Bombay.

## Pipeline

**Encoder**

1. Load the image in grayscale and pad it so that both dimensions are multiples of 8.
2. Split it into non-overlapping 8 x 8 blocks (6,144 blocks for a 512 x 768 image).
3. Apply an orthonormal 2-D DCT to each block.
4. Quantize the coefficients with a scaled version of the standard JPEG luminance table.
5. Reorder each block in zig-zag order, so that the low-frequency coefficients come first.
6. Run-length encode each block as (number of preceding zeros, value) pairs.
7. Build a Huffman code over the run-length symbols and encode every block.
8. Save the bitstream, the Huffman table, the image shape and the quantization matrix to a single binary file.

**Decoder**

The decoder reads the file and reverses each step: Huffman decoding, run-length decoding, inverse zig-zag, dequantization, inverse DCT and reassembly of the blocks into the image.

## Result on a test image

For a 512 x 768 test image (`Photos/23.png`):

| Metric | Value |
|---|---|
| Original size | 393,216 bytes |
| Compressed size (approximate) | 47,638 bytes |
| Compression ratio | about 8.25 : 1 |
| PSNR of the reconstruction | 40.93 dB |

The notebook also shows the original and reconstructed images side by side.

## Files

| Path | Contents |
|---|---|
| `image_compression.ipynb` | Encoder, decoder and evaluation |
| `Photos/` | 24 grayscale test images |
| `requirements.txt` | Python dependencies |

## Running

```bash
pip install -r requirements.txt
jupyter notebook image_compression.ipynb
```

Change `image_path` in the second cell to compress a different image from `Photos/`.
