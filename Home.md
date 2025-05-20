The API is a sequence of events that occur as the inbput file is decoded.

The core image data events are
- ``GD_BLOCK_IMAGE_DESCRIPTOR``
- ``GD_BLOCK_LOCAL_COLOR_TABLE`` optional
- ``GD_BLOCK_IMAGE_DATA``

The image descriptor provides the height and width of the image data.
Both height and width are given as 16 bits each (uint16_t).
The image data is then given as a two-dimensional array of indexes.
An index applies to the global or local color table and is 8 bits.
The color table is an array of 32 bit RGB colors with maximum size of 256.

``gd_read_image_descriptor`` + ``gd_read_image_data``

providing ``gd_image_descriptor`` and ``gd_index_t[]``

internally a gd_string_t is an array of gd-index_t

## String table for decode
- gd_string_table, it has a table, ``strings`` , pointer to array of gd_index
- it is initialized in ``gd_string_table_init``

## forward
logical screen descriptor.size of global color table, actually 2^(N+!)
image descriptor.size of local color table
image data[0] lzw minimum code size

initialize code table:
- a code for each color in the color table
- 
