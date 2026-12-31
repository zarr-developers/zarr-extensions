# Zigzag codec

Defines an `array -> array` codec that maps each signed integer to an unsigned integer of the same width. The mapping sends `0, -1, 1, -2, 2, ...` to `0, 1, 2, 3, 4, ...`, so a value with a small magnitude stays small whether it is positive or negative.

This codec changes the data type and leaves the shape unchanged:

| Decoded data type | Encoded data type |
| - | - |
| `int8` | `uint8` |
| `int16` | `uint16` |
| `int32` | `uint32` |
| `int64` | `uint64` |

The encoded type is unsigned because the most negative value of an `N`-bit signed integer maps to `2^N - 1`, which does not fit in the signed type.

## Use cases

This codec is useful when signed values are small in magnitude and both positive and negative values are common. In two's complement, a small negative number sets every high bit. After ZigZag coding, the same number becomes a small unsigned value, so those high bits are zero. A later compressor such as `zstd`, `gzip`, or `blosc` can then see repeated high zero bytes.

The usual case is a signed residual: the difference between neighbouring samples, a prediction error, or another transform whose output stays near zero and changes sign. Examples include slowly varying sensor traces, quantised coordinates, and image or audio prediction residuals. This codec does not compute those differences. It only remaps the signed integers it receives.

For example, these `int32` residuals are stored as little-endian bytes:

| Residual | Two's complement bytes | ZigZag value | ZigZag bytes |
| ---: | --- | ---: | --- |
| 0 | `00 00 00 00` | 0 | `00 00 00 00` |
| -1 | `ff ff ff ff` | 1 | `01 00 00 00` |
| 1 | `01 00 00 00` | 2 | `02 00 00 00` |
| -2 | `fe ff ff ff` | 3 | `03 00 00 00` |
| 2 | `02 00 00 00` | 4 | `04 00 00 00` |

The codec is a poor fit when the values are already unsigned, or when they are large and do not cluster near zero. ZigZag coding roughly doubles a positive value, so applying it to large positive integers can make later compression worse. Unsigned residuals should be compressed directly.

## Codec metadata

This codec is declared in metadata as a JSON object, or as the short-hand name `"zigzag"`.

| Field | Type | Required |
| - | - | - |
| [`name`](#name) | string | yes, unless the short-hand name is used |
| [`configuration`](#configuration) | object | no |

The short-hand name is equivalent to `{"name": "zigzag"}`.

### Name

The value of the `name` field MUST be the string `"zigzag"`.

### Configuration

This codec has no configuration parameters.

The `configuration` field MAY be omitted. If it is present, it MUST be an empty object. Additional keys are reserved for future versions of this codec. Metadata with additional keys MUST be treated as invalid by readers.

The decoded data type is the data type of the input array representation. That type comes from the array metadata, or from the preceding codec in the chain. This codec does not take a `dtype` field.

The JSON schema for this codec metadata is [`schema.json`](./schema.json).

## Algorithm

This is an `array -> array` codec.

### Encoded representation

`compute_encoded_representation_type` MUST fail unless the decoded data type is `int8`, `int16`, `int32`, or `int64`.

On success, the encoded representation MUST have:

- the same shape as the decoded representation
- the unsigned integer data type of the same width, as given in the table above

The codec MUST transform each element independently and MUST preserve the index of every element. It MUST NOT change element order.

The number of elements is unchanged. The encoded size in elements is the decoded size, and the encoded data type is the unsigned type of the same width.

### Encoding

Let `N` be the bit width of the decoded data type, and let `x` be one signed integer element.

The encoded element `y` MUST be the unsigned integer

```
if x >= 0:
    y = 2 * x
else:
    y = -2 * x - 1
```

`y` is in the inclusive range `0` to `2^N - 1`.

The same value is obtained from the `N`-bit two's complement bit pattern `u` of `x`, interpreted as an unsigned integer:

```
sign_mask = 0           if the most significant bit of u is 0
sign_mask = 2^N - 1     if the most significant bit of u is 1
y = ((u << 1) mod 2^N) XOR sign_mask
```

### Decoding

Let `y` be one unsigned integer element of the encoded representation.

The decoded element `x` MUST be the signed integer

```
if y is even:
    x = y / 2
else:
    x = -(y + 1) / 2
```

Both divisions are exact integer divisions.

The same value is obtained from the bit operations

```
x = (y >> 1) XOR -(y AND 1)
```

where the result is interpreted as an `N`-bit two's complement integer.

Decoding MUST invert encoding for every value of the decoded data type.

### Fill value

The fill value of the encoded representation MUST be the encoding of the fill value of the decoded representation, using the encoding rule above.

The `fill_value` stored in array metadata remains a value of the array data type. A reader that fills a missing chunk uses that metadata fill value and does not decode it. A writer that stores the fill value in an encoded chunk MUST store the encoded fill value.

## Supported data types

The decoded representation MUST have one of these data types: `int8`, `int16`, `int32`, `int64`.

The encoded representation MUST have the matching data type: `uint8`, `uint16`, `uint32`, `uint64`.

Unsigned integers, floating-point types, and the `int2` and `int4` extension data types are not supported.

Endianness is not part of this codec. The mapping is defined on integer values. When a later [`bytes`](https://zarr-specs.readthedocs.io/en/latest/v3/codecs/bytes/index.html) codec serializes the encoded array, that codec determines the byte order of `int16`, `int32`, `int64`, `uint16`, `uint32`, and `uint64` values.

## Examples

### Int32, little-endian bytes

For example, this metadata ZigZag-encodes an `int32` array and stores the resulting `uint32` values as little-endian bytes:

```json
{
  "data_type": "int32",
  "codecs": [
    "zigzag",
    {
      "name": "bytes",
      "configuration": {
        "endian": "little"
      }
    }
  ]
}
```

The values `0`, `-1`, `1`, `-2`, `2` encode to `0`, `1`, `2`, `3`, `4`.

### Int16, big-endian bytes

The mapping does not depend on byte order. For example, the same values stored as big-endian bytes use:

```json
{
  "data_type": "int16",
  "codecs": [
    {
      "name": "zigzag"
    },
    {
      "name": "bytes",
      "configuration": {
        "endian": "big"
      }
    }
  ]
}
```

Further metadata examples are in the [examples](./examples) directory.

## Compatibility

A reference implementation is the Numcodecs `ZigZag` filter in [zarr-developers/numcodecs#937](https://github.com/zarr-developers/numcodecs/pull/937). That filter uses the identifier `zigzag`. Its configuration includes the signed NumPy dtype, because a Zarr v2 filter is not given the array data type by its position in the codec chain. For `int8`, `int16`, `int32`, and `int64`, the values it produces match this specification.

The Numcodecs filter also accepts big-endian dtypes and returns a flattened buffer. This specification defines the mapping on values and preserves array shape. Byte order of stored values is left to the `bytes` codec.

A Zarr v2 filter configuration such as `{"id": "zigzag", "dtype": "<i4"}` corresponds to array data type `int32`, this codec, and little-endian `bytes`. The configuration `{"id": "zigzag", "dtype": ">i4"}` corresponds to the same codec and big-endian `bytes`.

## Sample data

Sample Zarr arrays encoded with this codec are in the [sample_data](./sample_data) directory.

## References

- [Protocol Buffers encoding, signed integers](https://protobuf.dev/programming-guides/encoding/#signed-ints)
- [Zigzag encoding](https://en.wikipedia.org/wiki/Variable-length_quantity#Zigzag_encoding)

## Change log

No changes yet.

## Current maintainers

* Arnav ([@code-gamerr](https://github.com/code-gamerr))
