it starts from the api
```
gd_read_image_data
  gd_image_block_read
    gd_image_subblock_unpack
      gd_image_code_expand
        gd_string-*
```

## ``gd_read_image_data()``
This is called from the app for the event. The app provides the ouput buffer.

## ``gd_image_subblock_unpack()``
This processes each subblock and unpackes the variable bit-length codes.

## ``gd_image_code_expand()``
Each unpacked code is passed to this function. It performs the LZW decompression and outputs
indexes to the output buffer.

## ``gd_string_*`` functions
These functions manage the string table used for decompreessing the image.
- ``gd_string_table_init`` sets up a new staring table
- ``gd_string_table_at`` looks up an existing entry
- ``gd_staring_table_add`` adds a new entry

