# `zigzag` codec sample data

This directory contains sample Zarr v3 arrays encoded with the `zigzag` codec.

Each array uses `zigzag` with no configuration. The stored chunk holds the encoded unsigned values. Decoding those values with the rules in the codec specification recovers the original signed values.

### `zigzag_int32.zarr`

Data type `int32`, shape `[5]`, little-endian `bytes`. The stored chunk contains `uint32` values.

| Original | Encoded |
|---------:|--------:|
|        0 |       0 |
|       -1 |       1 |
|        1 |       2 |
|       -2 |       3 |
|        2 |       4 |

### `zigzag_int8.zarr`

Data type `int8`, shape `[7]`. The stored chunk contains `uint8` values.

| Original | Encoded |
|---------:|--------:|
|     -128 |     255 |
|       -2 |       3 |
|       -1 |       1 |
|        0 |       0 |
|        1 |       2 |
|        2 |       4 |
|      127 |     254 |

### `zigzag_int16_big.zarr`

Data type `int16`, shape `[5]`, big-endian `bytes`. The stored chunk contains big-endian `uint16` values.

| Original | Encoded |
|---------:|--------:|
|        0 |       0 |
|       -1 |       1 |
|        1 |       2 |
|       -2 |       3 |
|        2 |       4 |

### `zigzag_int8_2d.zarr`

Data type `int8`, shape `[2, 3]`. Elements are stored in C order. The stored chunk contains `uint8` values. The codec does not change the shape.

| Index | Original | Encoded |
|------:|---------:|--------:|
| 0, 0 |        1 |       2 |
| 0, 1 |       -2 |       3 |
| 0, 2 |        3 |       6 |
| 1, 0 |       -4 |       7 |
| 1, 1 |        5 |      10 |
| 1, 2 |       -6 |      11 |
