# xmip-core-archive-parquet

Parquet archive target: retained items written as Apache Parquet files. A
technology of [xmip-core-archive](https://github.com/xmip-io/xmip-core-archive),
whose README holds the file created whole (`archive::whole`) and the
receipt of every archive on a file system (`archive::directory`).

One archived item is one Parquet file at
`<root>/<data_type>/<identifier>.parquet`, with four columns — `data_type`,
`identifier`, `bytes`, `metadata` — so the file is self-describing and opens in
any Parquet reader. `restore` reads the file back into the original item.

An archived item is never written over (ADR-0040, amendment 2026-11-19).
Where a file is there already, the item it holds decides: the same data
type, identifier and bytes answer the same receipt; the same identifier
with other bytes, or another item whose name becomes the same file name,
is refused in words (`archive::named::Claim`).

The receipt is `file:///<root>/<data_type>/<identifier>.parquet` and the
SHA-256 of the bytes. A restore reads the file the receipt names under the
root, and refuses a receipt from under another root and bytes whose
SHA-256 is not the receipt's (`archive::checksum::verify`).

```rust
use archive::{ArchiveItem, ArchiveStore};
use xmip_core_archive_parquet::ParquetArchive;

let store = ParquetArchive::new("/var/xmip/archive");
let receipt = store.archive(item)?;   // writes a .parquet file
let restored = store.restore(&receipt)?;
```

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
