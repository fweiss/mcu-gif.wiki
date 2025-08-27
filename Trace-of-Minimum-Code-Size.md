It is read from the input stream by ``gd_image_block_read`` from the first byte of the image block.
It is read into ``image_block.minumumCodeSize``.
It is also copied into ``image_block.code_bits`` and image_block.code_mask, but note
that ``code_bits = minumumCodeSize + 1``.

It is also called "LZW minimum code size". Basiccally, this is the number of bite needed
to index into the color table. However, since there are two additional codes, CLEAR and END, 
codes will be encode with +1 bits.

To unpack we need to know the current code size, but the code size increases happen when 
an item needs to be added to the code table. The expand algorithm determines that.

- unpack knows the current code size in order to unpack the next code from the byte stream
- the code size is initialized to one more than the the minumum code size
- the code table is intialized to hold entries
- when a new string is added the string table size increases and the code size incereases


