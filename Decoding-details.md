At the API level, there is a nextBlockType value which indicates the next processing step to decode the input stream.
This fits well with the block structure of a GIF98 file.
There is a corresponding API function for each of the block types.
The bulk of the decoding is processed by the ``gd_read_image_data`` function in response to the block type ``GD_BLOCK_IMAGE_DATA``.

# Image Data Block
The Image Data Block has the structure ``MS*T`` where
- ``M`` is the LZW Minimum Code Size
- ``S`` is a data subblock
- ``*`` indicates there are zero or more data subblocks
- ``T`` indicates the end of the data subblocks

The ``gd_read_image_data`` function reads and processed the Image Data Block, outputting to an index stream.

The data subblock is made of two layered structures:
- packed codes which reduce the number of bits per code
- compressed index values which optimize size for repeated index sequences

Important to note that
- "index" is an fixed-length index into the color table, the result of which is an RGB pixel
- "code" is variable-length index into the "code table", the result of which is a sequence of one or more indexes

## Unpacking a "code"
An Image Subbock is unpacked into codes with a software shift register.
- a **code** is 16 bits long
- on one end, data from the **subblock** can be shifted in 8 bits at a time
- on the other end, a variable number of bits of **code** can be shifted out
- a counter **ondeck** indicates the number of bits currently held
- another counter indicate the number of bits to be shifted out, which can change

### Endianess
The stream is little-endian, as illustrated as follows:

(not read) n-1, ..., 0 (beginning)

### Number of bit shifted out
The number of bits in a **code** can change during the course of upacking.
- initally based on the minimum code bites in the **Image Data Block**.
- increased by one every time the code table changes

> explain what happens when the input stream ends

## Decompressing codes to indexes
A stream of "codes" are transformed into a stream of "indexes".
As would be expected, one "code" can be transformed into one or more "indexes".
- a "code table" maps a code to a sequence of indexes




