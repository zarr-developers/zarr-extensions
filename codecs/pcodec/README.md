# PCodec codec

Defines an `array -> bytes` codec that losslessly compresses numerical chunks using the [pcodec](https://github.com/pcodec/pcodec) (pco) algorithm.

Supported data types: `uint8`, `uint16`, `uint32`, `uint64`, `int8` `int16`, `int32`, `int64`, `float16`, `float32`, `float64`.

## Codec name

The value of the `name` member in the codec object MUST be `pcodec` or a recognised alias.

### Aliases
#### `numcodecs.pcodec` (Deprecated)

Implementations may accept `numcodecs.pcodec` as an alias for this codec.
However, it is considered deprecated and `numcodecs.pcodec` SHOULD NOT be used to store new data.

## Configuration parameters

All parameters are optional.

- `level`: integer compression level from 0 to 12 (default `8`). Higher levels compress more but more slowly. Has no impact on decoding.
- `mode_spec`: `"auto"` (default) or `"classic"`. Whether to infer a better mode for the data (e.g. approximate multiples of 0.1) or use the numbers as-is.
- `delta_spec`: `"auto"` (default), `"no_op"`, `"try_consecutive"` or `"try_lookback"`. `"none"` is a bcakwards compatible alias for `"no_op"`.
- `paging_spec`: `"equal_pages_up_to"` (default, the only supported value).
- `delta_encoding_order`: integer from 0 to 7, or `null` (default). Explicit delta encoding order; only valid when `delta_spec` is `"try_consecutive"` or `"auto"`.
- `equal_pages_up_to`: integer (default `262144`). Divide the chunk into equal pages of up to this many numbers.

## Example

For example, the array metadata below specifies that the array contains pcodec compressed chunks:

```json
{
    "codecs": [{
        "name": "pcodec",
        "configuration": {
            "level": 5,
            "mode_spec": "auto",
            "delta_spec": "auto",
            "paging_spec": "equal_pages_up_to",
            "delta_encoding_order": null,
            "equal_pages_up_to": 262144
        }
    }],
}
```

## Format and algorithm

This is an `array -> bytes` codec.

The chunk is flattened in C order and encoded with the pco standalone format, as produced by `pcodec.standalone.simple_compress`.
See https://github.com/pcodec/pcodec/blob/main/docs/format.md for the format specification.

## Change log

No changes yet.

## Current maintainers

* [zarr-python core development team](https://github.com/orgs/zarr-developers/teams/python-core-devs)
