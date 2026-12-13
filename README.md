# clone-lin-lfj-u128x128

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `Uint128x128Math`
(uint64-scale leftover of `pow` as Q16 binary-exponent raise with `|y|<=8`,
and `log2` as exact-power-of-two binary log).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_u128x128/`, `make lfj-u128x128-proof`).

## What this is

Original LIN (`src/lin_lfj_u128x128.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Q16 bases and signed exponents are function arguments.

## What this is not

- Not mainnet uint256 / uint128 / int256 / unchecked / Yul / Q128.128 / libm `pow` / `log2` / BitMath msb / `LOG_SCALE=2^127` / `type(uint256).max` invert / `absY<0x100000` parity
- Host 128.128 packing, Yul `shr(128, mul)` and binary-log iteration are **not executed**
- PriceHelper leftover, BinHelper leftover, OracleHelper leftover, PairParameterHelper leftover, FeeHelper leftover, TreeMath leftover, Encoded leftover, SampleMath leftover and PackedUint128Math leftover are cloned separately
- `|y|>8`, WAD-scale bases, `x==1` (host `log2(1)=-128` special) and non-powers-of-two fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `raise(2.0, 0) = 1.0`; `raise(2.0, 3) = 8.0`; `raise(2.0, -3) = 0.125`; `raise(2.0, 8) = 256.0`
- `raise(3.0, -1) = 21845` rem `65536` (floor, not invertible)
- `qmul(raise(x,y), raise(x,-y)) = SCALE` on exact powers of two
- `blog(1.0) = 0`; `blog(2.0) = 1.0`; `blog(2^-8) = -8.0`; `blog(3.0)` fail-closes
- reconstruction identity holds on `2^k` for `|k|<=8`
- `|y|>8` / WAD / host `absY=0x100000` / negatives / `x==1` fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/math/Uint128x128Math.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `bca6954178ca75ab3f9d8dae0674bd25d4a707af` SHA-256 `c092f230ef4b13b95ac115701015ecc8eb9be08ab72091eebaedb23768fc2161`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
