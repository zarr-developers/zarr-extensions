# `zigzag` Codec Sample Data

This directory contains sample Zarr arrays encoded with the `zigzag` codec on `int32` and `int8` data.

Both arrays use the `zigzag` codec with no configuration.

### `zigzag_int32.zarr`

The array data type is `int32`. The stored chunk contains little-endian `uint32` values.

| Original | Encoded |
|---------:|--------:|
|        0 |       0 |
|       -1 |       1 |
|        1 |       2 |
|       -2 |       3 |
|        2 |       4 |

### `zigzag_int8.zarr`

The array data type is `int8`. The stored chunk contains `uint8` values.

| Original | Encoded |
|---------:|--------:|
|     -128 |     255 |
|       -2 |       3 |
|       -1 |       1 |
|        0 |       0 |
|        1 |       2 |
|        2 |       4 |
|      127 |     254 |
