# <div align="center">Melissa</div>

> _<div align="center">compact, zero-copy, lightning-fast</div>_

Melissa is a compact serialization format designed for high-performance data exchange. Unlike traditional formats that require linear parsing (reading a message from start to finish), Melissa utilizes a jump-table architecture. This allows consumers to _teleport_ directly to a specific value using coordinates, without decoding sibling values or allocating memory for parent objects.

## Core Specification

Every Melissa-encoded message is divided into two parts: a **Header** and a **Body**.

```
Message: [header][body]
```

- **Header**: A location map that stores the offsets of items within the body.
- **Body**: A contiguous sequence of items without delimiters.

### Header

The header functions as a location map consisting of boundary indices. This turns data retrieval into a direct memory offset calculation, allowing the decoder to _teleport_ directly to the required data point in $O(\text{depth})$ time. The structure is as follows:

```
Header: [byte-scheme][offset-0][offset-1]..repeat..[offset-last]
```

So to access a particular item, instead of parsing the entire message, the decoder just needs to look at the header to determine the item's exact location and size. And if your data-structure is flat, having only 1 level, decoding any fields is $O(1)$ because $\text{depth} = 1$.

To maintain extreme compactness, Melissa employs **adaptive offset byte sizes**. The _byte-scheme_ defines how many bytes are used for each offset. This ensures that small objects aren't bloated by oversized headers, while massive objects can still be addressed.

### Body

Data is stored as a contiguous sequence. Accessing items in the message body is zero-copy, meaning no separate byte-buffer allocation is required to decode values. During the decoding phase, the decoder returns a view (slice) of the original buffer rather than allocating a new byte-buffer for every decoded value.

> [!NOTE]
> Zero-copy applies to the decoding phase (locating the bytes), type-conversion may involve allocations depending on the language implementation.

## Variants

Sample data:

```json
{ "name": "Melissa", "timestamp": 12345678, "admin": true }
```

| Variant                                                  | Encoded size | O(depth) decoding | Zero-copy | Datatype-aware | Canonical |  Language  |
| -------------------------------------------------------- | -----------: | :---------------: | :-------: | :------------: | :-------: | :--------: |
| [`odette-ts`](https://github.com/melissa-s11n/odette-ts) |  16 bytes[1] |        Yes        |    Yes    |       No       |    No     | TypeScript |
| [`odette-rs`](https://github.com/melissa-s11n/odette-rs) |  17 bytes[2] |        Yes        |    Yes    |       No       |    No     |    Rust    |
| [`diana-ts`](https://github.com/melissa-s11n/diana-ts)   |              |        Yes        |  Partial  |      Yes       |    Yes    | TypeScript |
| [`diana-rs`](https://github.com/melissa-s11n/diana-rs)   |              |        Yes        |  Partial  |      Yes       |    Yes    |    Rust    |

As you can see from the table, different variants of Melissa prioritize different goals.

### Which variant should I use?

- **Choose Odette** if you need the absolute smallest footprint and maximum speed, and your producer/consumer already agree on the order of the fields.
- **Choose Diana** if you require data validation, canonical hashing (for blockchain/cryptography), or if you cannot guarantee a strict agreement on types between services.

## Technical Comparison

The power of the Melissa specification is best seen when compared to other formats using the same sample data:

```json
{ "name": "CKB", "symbol": "CKB", "decimals": 8, "totalSupply": 33600000000 }
```

| Format                                                   |      Size | Canonical | Zero-copy | Schema    |
| :------------------------------------------------------- | --------: | :-------: | :-------: | :-------- |
| JSON (pretty-print)                                      | ~80 bytes |    No     |    No     | Implicit  |
| JSON (trimmed)                                           |  68 bytes |    No     |    No     | Implicit  |
| Protobuf                                                 | ~35 bytes |    No     |  Partial  | .proto    |
| Molecule (struct)                                        |  81 bytes |    Yes    |    Yes    | .mol      |
| [`odette-ts`](https://github.com/melissa-s11n/odette-ts) |  18 bytes |    No     |    Yes    | Agreement |

(Molecule vs JSON vs Protobuf comparison source: [here](https://website-sooty-chi-72.vercel.app/lessons/11-molecule-serialization))

## Implementation Details

[1]:#Variants ([`odette-ts`](https://github.com/melissa-s11n/odette-ts)) Uint8Array(16): `[1, 5, 12, 15, 16, 77, 101, 108, 105, 115, 115, 97, 78, 97, 188, 1]`

[2]:#Variants ([`odette-rs`](https://github.com/melissa-s11n/odette-rs)) Uint8Array(17): `[1, 5, 12, 16, 17, 77, 101, 108, 105, 115, 115, 97, 78, 97, 188, 0, 1]` - The size difference compared to the TypeScript encoder is because there's no `u24` in Rust natively, so `u32` was used to encode `12345678`
