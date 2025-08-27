It is read from the input stream by ``gd_image_block_read`` from the first byte of the image block.
It is read into ``image_block.minumumCodeSize``.
It is also copied into ``image_block.code_bits`` and image_block.code_mask, but note
that ``code_bits = minumumCodeSize + 1``.

It is also called "LZW minimum code size".

