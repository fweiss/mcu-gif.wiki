### ``void gd_read_image_data(gd_main_t *main, gd_index_t *output, size_t capacity)``
This is the API that reads the image data from the stream that was set in main.
- called by the app for the ``GD_BLOCK_IMAGE_DATA`` event
- creates a ``gd_image_block_t image_block`` and sets the output buffer
- calls the internal ``gd_image_block_read(main, &image_block)``
- before return sets the next block type to ``GD_BLOCK_TRAILER``

### ``void gd_image_block_read(gd_main_t *main, gd_image_block_t *image_block)``
This reads the image data block as follows:
- reads the first byte whic is the LZW Minimum Code Size
- initializes ``image_block``
- loops to read each of the subblocks by calling ``gd_image_subblock_unpack``

> The image data block always follows the image descriptor block (and the optional color table block).

The minimum code size is processed as follows:
- sets ``image_block.minumumCodeSize``.
- sets ``image_block.codeBits`` to ``minumumCodeSize + 1``
- sets ``image_block.codeMask``

> This roughly duplicates ``gd_code_size(gd_image_block_t *block, uint8_t codeSize)``
> and should be merged.

> The ``codeBits`` refects the additional code ize needed to include the CEAR and END control codes.

### ``void gd_image_subblock_unpack(gd_image_block_t *block, uint8_t *subblock, uint8_t count)``
This loops over the ``count`` packed bytes in ``subblock`` unpacking to codes.
Each unpacked code is sent to ``gd_image_code_expand``.

At this point, the ``codeBits`` and ``codeMask`` come into play for unpacking the image subblock data.

## ``void gd_image_code_expand(gd_expand_codes_t *expand, uint16_t extract)``
This is the inner loop of the decoder which takes the unpacked codes and expands them to indexes into the color table.

It uses:
- a code table

Each time the index into the code table passes a power of two, the ``codeBits`` for the unpacker needs to be incremented.
This poses a data structure problem:
- the ``codeBits`` are in the ``gd_image_block_t`` structure
- the function that detects the event only has access to the ``gd_expand_codes_t`` structure

> Here's an idea for a simpler pattern: pass an additional parameter, ``uint6_t *newCodeBits`` to ``gd_image_code_expand``.
> It is normally zero. When a detection occurs, set it to the new code bit size.
> In ``gd_image_subblock_unpack``, right after the call to ``gd_image_code_expand``, check if that variable was set
> to non-zero. If so, use its value to update the code bits in ``gd_image_subblock_unpack``, and set it to zero.
> this avoids the janky communication via ``gd_expand_codes_t`` to ``codeSize`` (I think).
 
## old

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

The code size changes when ``gd_string_table_add`` is called and it increases the table size past the next power of two.
Currently this is checked at the end of ``gd_image_code_expand``, and the ``expand->codeSize`` is incremented.

How does this get to ``gd_image_subblock_unpack``?

In there, ``block->codeMask`` and ``block->codeBits`` are used to unpack the code stream.
These are set by ``gd_code_size`` from time to time.
The gate is a comparison of ``block->expand_codes.codeSize``. I think that's how code size updates
are conveyed from the lower layers.

