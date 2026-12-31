# zigzag codec

Defines an `array -> array` codec that maps signed integers to unsigned integers of the same width. Values with a small magnitude stay small regardless of sign, which can improve compression after a preceding transform that produces both positive and negative values.

This codec is defined for these signed integer data types:

| Decoded data type | Encoded data type |
| - | - |
| `int8` | `uint8` |
| `int16` | `uint16` |
| `int32` | `uint32` |
| `int64` | `uint64` |

The encoded data type has the same width as the decoded data type. The shape of the array is unchanged.

## Codec name

The value of the `name` member in the codec object MUST be `zigzag`.

The short-hand name `"zigzag"` MAY be used. It is equivalent to `{"name": "zigzag"}`.

## Configuration parameters

None.

If the `configuration` member is present, it MUST be an empty object. Additional keys MUST be treated as invalid by readers.

The decoded data type is the data type of the array representation produced by the preceding codec, or the array data type if `zigzag` is the first codec. A `dtype` field is not part of this codec.

## Example

For example, the array metadata below stores an `int32` array whose chunks are ZigZag encoded and then serialized as little-endian bytes:

```json
{
  "data_type": "int32",
  "codecs": [
    {
      "name": "zigzag"
    },
    {
      "name": "bytes",
      "configuration": {
        "endian": "little"
      }
    }
  ]
}
```

## Format and algorithm

This is an `array -> array` codec.

`compute_encoded_representation_type` MUST fail unless the decoded data type is one of `int8`, `int16`, `int32`, or `int64`. On success, the encoded representation has the same shape as the decoded representation, and the encoded data type is the unsigned integer type of the same width.

Each element is transformed independently. The codec MUST preserve the shape and the index of every element.

### Encoding

Let `N` be the bit width of the decoded data type, and let `x` be a signed integer element.

The encoded value `y` MUST be the unsigned integer:

```
if x >= 0:
    y = 2 * x
else:
    y = -2 * x - 1
```

`y` is in the range `0` through `2^N - 1`.

This mapping is equivalent to the following bit operations on the `N`-bit two's complement representation of `x`, where the right shift is an arithmetic shift and the result is interpreted as an unsigned `N`-bit integer:

```
y = (x << 1) XOR (x >> (N - 1))
```

For example, for `int8`, the values `-128`, `-2`, `-1`, `0`, `1`, `2`, and `127` encode to `255`, `3`, `1`, `0`, `2`, `4`, and `254`.

### Decoding

Let `y` be an unsigned integer element of the encoded representation.

The decoded value `x` MUST be the signed integer:

```
if y is even:
    x = y / 2
else:
    x = -(y + 1) / 2
```

This mapping is equivalent to the following bit operations, where the result is interpreted as a signed two's complement integer of width `N`:

```
x = (y >> 1) XOR -(y AND 1)
```

Decoding MUST invert encoding for every value of the decoded data type.

### Fill value

The `fill_value` in array metadata is a value of the array data type. If an implementation materializes the fill value before encoding, or needs the fill value in the encoded representation, it MUST apply the encoding transformation above to that fill value. Decoding that encoded fill value MUST recover the original fill value.

For example, an `int8` fill value of `-1` encodes to `1`.

## Supported data types

The decoded representation MUST have data type `int8`, `int16`, `int32`, or `int64`.

The encoded representation MUST have data type `uint8`, `uint16`, `uint32`, or `uint64`, matching the width in the table above.

Other data types, including unsigned integers, floating-point numbers, and the `int2` and `int4` extension data types, are not supported by this codec.

Endianness is not a parameter of this codec. The mapping is defined on integer values. When the encoded array is serialized by the [`bytes`](https://zarr-specs.readthedocs.io/en/latest/v3/codecs/bytes/index.html) codec, that codec determines the byte order of multi-byte values.

## Compatibility

A reference implementation is the Numcodecs `ZigZag` filter in [zarr-developers/numcodecs#937](https://github.com/zarr-developers/numcodecs/pull/937). That filter uses the codec identifier `zigzag` and records the signed NumPy dtype in its configuration, because a Zarr v2 filter is not given the array data type by its position in a codec chain. The encoded values produced by that filter match this specification for `int8`, `int16`, `int32`, and `int64`.

The Numcodecs filter also accepts big-endian dtypes and returns a flattened buffer. This specification defines the mapping on values and preserves array shape. Byte order of stored multi-byte values is determined by the `bytes` codec.

## Sample Data

Sample Zarr arrays encoded with the `zigzag` codec can be found in the [sample_data](./sample_data) directory.

## Change log

No changes yet.

## Current maintainers

* Arnav ([@code-gamerr](https://github.com/code-gamerr))
