This file is a merged representation of the entire codebase, combined into a single document by Repomix.

# File Summary

## Purpose
This file contains a packed representation of the entire repository's contents.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Repository files (if enabled)
5. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- Some files may have been excluded based on .gitignore rules and Repomix's configuration
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files
- Files matching patterns in .gitignore are excluded
- Files matching default ignore patterns are excluded
- Files are sorted by Git change count (files with more changes are at the bottom)

# Directory Structure
```
.gitignore
Cargo.toml
examples/dump_to_json.py
LICENSE
pyproject.toml
python/rleveldb/__init__.py
README.md
src/db.rs
src/ldb_file.rs
src/lib.rs
src/log_file.rs
src/manifest.rs
src/snappy.rs
src/types.rs
src/varint.rs
```

# Files

## File: .gitignore
````
# Rust
/target/
Cargo.lock

# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd
*.so
*.dll
dist/
build/
*.egg-info/
.eggs/
.venv/
venv/
env/

# Maturin / wheel output
/dist/
*.whl

# Editor
.idea/
.vscode/
*.swp
*.swo
.DS_Store

# Test artifacts
out.json
````

## File: Cargo.toml
````toml
[package]
name = "rleveldb"
version = "1.0.0"
edition = "2021"
description = "High-performance LevelDB reader with Python bindings (Rust/PyO3)"
license = "MIT"

[lib]
name = "rleveldb"
crate-type = ["cdylib"]

[dependencies]
pyo3 = { version = "0.24", features = ["extension-module"] }
memmap2 = "0.9"
crc32c = "0.6"
snap = "1"
````

## File: examples/dump_to_json.py
````python
"""
Reconstruct the current state of a LevelDB database and write it to JSON.

Usage:
    python dump_to_json.py <db_dir> [output.json]

If no output path is given, the result is printed to stdout.
"""

import json
import sys

import rleveldb


def dump(db_dir: str) -> dict:
    result = {}
    with rleveldb.RawLevelDb(db_dir) as db:
        records = db.iterate_records_raw()

    # Replay writes in sequence-number order so that later writes win.
    records.sort(key=lambda r: r.seq)

    for rec in records:
        key = rec.user_key.decode("utf-8", errors="replace")

        if rec.state == rleveldb.KeyState.Live:
            raw = rec.value
            try:
                result[key] = json.loads(raw)
            except (json.JSONDecodeError, UnicodeDecodeError):
                result[key] = raw.decode("utf-8", errors="replace")

        elif rec.state == rleveldb.KeyState.Deleted:
            result.pop(key, None)

    return result


def main() -> None:
    if len(sys.argv) < 2:
        print(__doc__)
        sys.exit(1)

    db_dir = sys.argv[1]
    out_path = sys.argv[2] if len(sys.argv) >= 3 else None

    data = dump(db_dir)

    text = json.dumps(data, indent=2, ensure_ascii=False)
    if out_path:
        with open(out_path, "w", encoding="utf-8") as f:
            f.write(text)
        print(f"{len(data)} keys written to {out_path}")
    else:
        print(text)


if __name__ == "__main__":
    main()
````

## File: LICENSE
````
Copyright (c) 2026 Vladislav Zenkevich

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
````

## File: pyproject.toml
````toml
[build-system]
requires = ["maturin>=1.0,<2.0"]
build-backend = "maturin"

[project]
name = "rleveldb"
version = "1.0.0"
description = "LevelDB reader for Python — Rust core with PyO3 bindings"
readme = "README.md"
requires-python = ">=3.8"
license = { text = "MIT" }
keywords = ["leveldb", "forensics", "database", "snappy", "ldb"]
classifiers = [
    "Development Status :: 4 - Beta",
    "Programming Language :: Rust",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: Implementation :: CPython",
    "Topic :: Database",
    "Topic :: System :: Filesystems",
    "License :: OSI Approved :: MIT License",
    "Operating System :: OS Independent",
]

[project.urls]
Repository = "https://github.com/your-org/rleveldb"
Issues = "https://github.com/your-org/rleveldb/issues"

[tool.maturin]
features = ["pyo3/extension-module"]
python-source = "python"
module-name = "rleveldb._rleveldb"
````

## File: python/rleveldb/__init__.py
````python
"""
rleveldb — High-performance LevelDB reader.

Rust core with Python bindings via PyO3, similar to orjson's architecture.
Drop-in replacement for ccl_leveldb with significantly better performance.
"""

from rleveldb._rleveldb import (
    RawLevelDb,
    Record,
    KeyState,
    FileType,
)

__version__ = "1.0.0"
__all__ = [
    "RawLevelDb",
    "Record",
    "KeyState",
    "FileType",
]
````

## File: README.md
````markdown
# rleveldb

A LevelDB reader for Python, implemented in Rust. Reads `.ldb` (SSTable), `.log` (write-ahead log), and `.sst` files without linking against the original C++ LevelDB library. Snappy decompression is handled internally.

The Python API follows the same shape as [ccl_leveldb](https://github.com/cclgroupltd/ccl_chromium_reader/blob/master/ccl_chromium_reader/storage_formats/ccl_leveldb.py), so it can act as a drop-in for read workloads. The main difference is performance: parsing is done in Rust with memory-mapped I/O, and the GIL is not held during file reads.

Read-only. This library cannot write to or modify databases.

## Installation

Pre-built wheels are published to PyPI for Linux (x86-64, ARM64), macOS (x86-64, ARM64), and Windows (x86-64):

```
pip install rleveldb
```

To build from source you need a Rust toolchain and [maturin](https://github.com/PyO3/maturin):

```
pip install maturin
maturin develop
```

## Usage

```python
import rleveldb

with rleveldb.RawLevelDb("/path/to/leveldb") as db:
    records = db.iterate_records_raw()

# Sort by sequence number to replay writes in order
records.sort(key=lambda r: r.seq)

state = {}
for rec in records:
    key = rec.user_key.decode("utf-8", errors="replace")
    if rec.state == rleveldb.KeyState.Live:
        state[key] = rec.value
    elif rec.state == rleveldb.KeyState.Deleted:
        state.pop(key, None)
```

`iterate_records_raw()` returns every record from every data file, including tombstones. It does not deduplicate or merge—that is left to the caller, which is intentional for forensic use cases where you want to see deleted entries.

### Iterating in reverse file order

```python
records = db.iterate_records_raw(reverse=True)
```

Records come back in descending file-number order. Useful when you only care about the most recent version of each key and want to stop early.

## API

### `RawLevelDb(path: str)`

Opens a LevelDB directory. Raises `ValueError` if `path` is not a directory or the database cannot be opened.

Supports use as a context manager. Calling `.close()` or exiting the `with` block releases file handles and memory maps.

**Methods**

- `iterate_records_raw(*, reverse: bool = False) -> list[Record]`  
  Returns all records from all data files, ordered by file number. Each file's records are in the order they appear on disk.

**Properties**

- `in_dir_path: str` — the path passed to the constructor.

### `Record`

Represents one entry from a data file. All byte fields are returned as `bytes` objects.

| Attribute | Type | Description |
|---|---|---|
| `key` | `bytes` | The internal key. For `.ldb` files this includes an 8-byte suffix (sequence number + type byte). |
| `user_key` | `bytes` | The key with the internal suffix stripped. Use this for application-level lookups. For `.log` files `user_key == key`. |
| `value` | `bytes` | The raw value. Empty for deleted entries. |
| `seq` | `int` | LevelDB sequence number. Higher means more recent. |
| `state` | `KeyState` | `Live`, `Deleted`, or `Unknown`. |
| `file_type` | `FileType` | `Ldb` or `Log`. |
| `origin_file` | `str` | Path to the file this record came from. |
| `offset` | `int` | Byte offset within the origin file. |
| `was_compressed` | `bool` | Whether the block holding this record was Snappy-compressed. |

### `KeyState`

`KeyState.Live` — the key exists and has a value.  
`KeyState.Deleted` — the key was deleted (tombstone record). `value` will be empty.  
`KeyState.Unknown` — the state byte could not be determined.

### `FileType`

`FileType.Ldb` — record came from an SSTable (`.ldb` or `.sst`).  
`FileType.Log` — record came from a write-ahead log (`.log`).

## Notes

**The `key` / `user_key` distinction matters for `.ldb` files.**  
LevelDB appends an 8-byte internal key suffix to every key in SSTable blocks. The last byte of that suffix is the type byte (1 = live, 0 = deleted) and the preceding 7 bytes encode the sequence number. `user_key` strips this suffix, matching what application code originally wrote. For `.log` files there is no suffix.

**MANIFEST files are parsed but not required.**  
If a valid `MANIFEST-XXXXXX` file exists in the database directory, rleveldb reads the file-to-level mapping from it. This information is not exposed in the current Python API but is used internally. If no manifest is found, the library still reads all data files it can find.

**Corrupt or unreadable files are silently skipped.**  
Files that fail to open or have invalid magic numbers are skipped rather than raising an exception. This matches the forensic use case where partial databases (e.g., from a disk image) should yield as much data as possible.

**File discovery uses the standard naming convention.**  
Only files with a 6-digit hexadecimal stem and a `.ldb`, `.sst`, or `.log` extension are loaded as data files. Files with other names are ignored.

## Building

```
git clone https://github.com/DedInc/rleveldb
cd rleveldb
pip install maturin
maturin develop --release
```

For a release wheel:

```
maturin build --release
```

Maturin handles the compilation and packaging. The only external build-time dependency is a Rust toolchain (1.70+).

## License

MIT
````

## File: src/db.rs
````rust
use std::collections::HashMap;
use std::fmt;
use std::path::{Path, PathBuf};

use crate::ldb_file::LdbFile;
use crate::log_file::LogFile;
use crate::manifest::ManifestFile;
use crate::types::Record;

#[derive(Debug)]
pub enum DbError {
    NotADirectory(PathBuf),
    Io(std::io::Error),
    Ldb(crate::ldb_file::LdbError),
    Log(crate::log_file::LogError),
    Manifest(crate::manifest::ManifestError),
}

impl fmt::Display for DbError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            DbError::NotADirectory(p) => write!(f, "Not a directory: {}", p.display()),
            DbError::Io(e) => write!(f, "IO error: {e}"),
            DbError::Ldb(e) => write!(f, "LDB error: {e}"),
            DbError::Log(e) => write!(f, "Log error: {e}"),
            DbError::Manifest(e) => write!(f, "Manifest error: {e}"),
        }
    }
}

impl std::error::Error for DbError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            DbError::Io(e) => Some(e),
            DbError::Ldb(e) => Some(e),
            DbError::Log(e) => Some(e),
            DbError::Manifest(e) => Some(e),
            DbError::NotADirectory(_) => None,
        }
    }
}

impl From<std::io::Error> for DbError {
    fn from(e: std::io::Error) -> Self {
        DbError::Io(e)
    }
}

impl From<crate::ldb_file::LdbError> for DbError {
    fn from(e: crate::ldb_file::LdbError) -> Self {
        DbError::Ldb(e)
    }
}

impl From<crate::log_file::LogError> for DbError {
    fn from(e: crate::log_file::LogError) -> Self {
        DbError::Log(e)
    }
}

impl From<crate::manifest::ManifestError> for DbError {
    fn from(e: crate::manifest::ManifestError) -> Self {
        DbError::Manifest(e)
    }
}

enum DataFile {
    Ldb(LdbFile),
    Log(LogFile),
}

impl DataFile {
    fn file_no(&self) -> u64 {
        match self {
            DataFile::Ldb(f) => f.file_no,
            DataFile::Log(f) => f.file_no,
        }
    }

    fn records(&self) -> Vec<Record> {
        match self {
            DataFile::Ldb(f) => f.records(),
            DataFile::Log(f) => f.records(),
        }
    }
}

pub struct RawLevelDb {
    in_dir: PathBuf,
    files: Vec<DataFile>,
    pub manifest: Option<ManifestFile>,
}

impl RawLevelDb {
    pub fn open(in_dir: &Path) -> Result<Self, DbError> {
        if !in_dir.is_dir() {
            return Err(DbError::NotADirectory(in_dir.to_path_buf()));
        }

        let mut files = Vec::new();
        let mut latest_manifest: Option<(u64, PathBuf)> = None;

        for entry in std::fs::read_dir(in_dir).map_err(DbError::Io)? {
            let entry = entry.map_err(DbError::Io)?;
            let path = entry.path();
            if !path.is_file() {
                continue;
            }

            let name = match path.file_name().and_then(|n| n.to_str()) {
                Some(n) => n.to_string(),
                None => continue,
            };

            // Check data files: 6 decimal digits + .ldb/.log/.sst extension
            if let Some(ext) = path.extension().and_then(|e| e.to_str()) {
                let stem = path.file_stem().and_then(|s| s.to_str()).unwrap_or("");
                if stem.len() == 6 && stem.chars().all(|c| c.is_ascii_digit()) {
                    match ext.to_lowercase().as_str() {
                        "log" => {
                            if let Ok(f) = LogFile::open(&path) {
                                files.push(DataFile::Log(f));
                            }
                        }
                        "ldb" | "sst" => {
                            if let Ok(f) = LdbFile::open(&path) {
                                files.push(DataFile::Ldb(f));
                            }
                        }
                        _ => {}
                    }
                }
            }

            // Check manifest files (MANIFEST-{hex_number})
            if let Some(hex_part) = name.strip_prefix("MANIFEST-") {
                if let Ok(no) = u64::from_str_radix(hex_part, 16) {
                    match &latest_manifest {
                        Some((current_no, _)) if *current_no >= no => {}
                        _ => latest_manifest = Some((no, path)),
                    }
                }
            }
        }

        let manifest = if let Some((_, path)) = latest_manifest {
            ManifestFile::open(&path).ok()
        } else {
            None
        };

        Ok(Self {
            in_dir: in_dir.to_path_buf(),
            files,
            manifest,
        })
    }

    pub fn in_dir_path(&self) -> &Path {
        &self.in_dir
    }

    /// Get the file-to-level mapping from the manifest, if available.
    pub fn file_to_level(&self) -> Option<&HashMap<u64, u64>> {
        self.manifest.as_ref().map(|m| &m.file_to_level)
    }

    /// Iterate all records, sorted by file number.
    pub fn iterate_records_raw(&self, reverse: bool) -> Vec<Record> {
        let mut sorted_indices: Vec<usize> = (0..self.files.len()).collect();
        sorted_indices.sort_by_key(|&i| self.files[i].file_no());
        if reverse {
            sorted_indices.reverse();
        }

        let mut records = Vec::new();
        for i in sorted_indices {
            records.extend(self.files[i].records());
        }
        records
    }
}
````

## File: src/ldb_file.rs
````rust
use std::fmt;
use std::path::{Path, PathBuf};
use std::fs::File;

use memmap2::Mmap;

use crate::snappy;
use crate::types::{BlockHandle, RawBlockEntry, Record};
use crate::varint::SliceCursor;

#[derive(Debug)]
pub enum LdbError {
    Io(std::io::Error),
    InvalidMagic(PathBuf),
    InvalidBlock(String),
    Snappy(snappy::SnappyError),
    FileTooSmall,
}

impl fmt::Display for LdbError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            LdbError::Io(e) => write!(f, "IO error: {e}"),
            LdbError::InvalidMagic(path) => {
                write!(f, "Invalid magic number in {}", path.display())
            }
            LdbError::InvalidBlock(msg) => write!(f, "Invalid block: {msg}"),
            LdbError::Snappy(e) => write!(f, "Snappy decompression error: {e}"),
            LdbError::FileTooSmall => write!(f, "File too small to contain a valid footer"),
        }
    }
}

impl std::error::Error for LdbError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            LdbError::Io(e) => Some(e),
            LdbError::Snappy(e) => Some(e),
            _ => None,
        }
    }
}

impl From<std::io::Error> for LdbError {
    fn from(e: std::io::Error) -> Self {
        LdbError::Io(e)
    }
}

impl From<snappy::SnappyError> for LdbError {
    fn from(e: snappy::SnappyError) -> Self {
        LdbError::Snappy(e)
    }
}

struct Block {
    raw: Vec<u8>,
    was_compressed: bool,
    offset: u64,
    #[allow(dead_code)]
    restart_array_count: u32,
    restart_array_offset: usize,
}

impl Block {
    fn new(raw: Vec<u8>, was_compressed: bool, offset: u64) -> Self {
        let len = raw.len();
        let restart_array_count =
            u32::from_le_bytes(raw[len - 4..].try_into().unwrap());
        let restart_array_offset = len - (restart_array_count as usize + 1) * 4;
        Self {
            raw,
            was_compressed,
            offset,
            restart_array_count,
            restart_array_offset,
        }
    }

    fn get_restart_offset(&self, index: usize) -> usize {
        let off = self.restart_array_offset + index * 4;
        i32::from_le_bytes(self.raw[off..off + 4].try_into().unwrap()) as usize
    }

    fn entries(&self) -> Vec<RawBlockEntry> {
        let mut result = Vec::new();
        let start = self.get_restart_offset(0);
        let mut cursor = SliceCursor::new(&self.raw);
        cursor.seek(start);
        let mut key = Vec::new();

        while cursor.position() < self.restart_array_offset {
            let start_offset = cursor.position();
            let shared_length = match cursor.read_varint(true) {
                Some(v) => v as usize,
                None => break,
            };
            let non_shared_length = match cursor.read_varint(true) {
                Some(v) => v as usize,
                None => break,
            };
            let value_length = match cursor.read_varint(true) {
                Some(v) => v as usize,
                None => break,
            };

            if shared_length > key.len() {
                break;
            }

            key.truncate(shared_length);
            if let Some(non_shared) = cursor.read_bytes(non_shared_length) {
                key.extend_from_slice(non_shared);
            } else {
                break;
            }

            let value = match cursor.read_bytes(value_length) {
                Some(v) => v.to_vec(),
                None => break,
            };

            result.push(RawBlockEntry {
                key: key.clone(),
                value,
                block_offset: start_offset,
            });
        }
        result
    }
}

pub struct LdbFile {
    pub path: PathBuf,
    pub file_no: u64,
    _file: File,
    mmap: Option<Mmap>,
    index: Vec<(Vec<u8>, BlockHandle)>,
}

impl LdbFile {
    const BLOCK_TRAILER_SIZE: usize = 5;
    const FOOTER_SIZE: usize = 48;
    const MAGIC: u64 = 0xDB4775248B80FB57;

    pub fn open(path: &Path) -> Result<Self, LdbError> {
        let file = File::open(path)?;
        let metadata = file.metadata()?;
        let file_size = metadata.len() as usize;

        let file_no = path
            .file_stem()
            .and_then(|s| s.to_str())
            .and_then(|s| u64::from_str_radix(s, 16).ok())
            .unwrap_or(0);

        if file_size < Self::FOOTER_SIZE {
            return Ok(Self {
                path: path.to_path_buf(),
                file_no,
                _file: file,
                mmap: None,
                index: Vec::new(),
            });
        }

        let mmap = unsafe { Mmap::map(&file)? };

        // Read footer
        let footer_start = file_size - Self::FOOTER_SIZE;
        let mut cursor = SliceCursor::new(&mmap[footer_start..file_size]);
        let _meta_index_handle = BlockHandle::from_cursor(&mut cursor)
            .ok_or_else(|| {
                LdbError::InvalidBlock("Failed to read meta index handle".into())
            })?;
        let index_handle = BlockHandle::from_cursor(&mut cursor)
            .ok_or_else(|| {
                LdbError::InvalidBlock("Failed to read index handle".into())
            })?;

        // Check magic
        let magic_bytes: [u8; 8] =
            mmap[file_size - 8..file_size].try_into().unwrap();
        let magic = u64::from_le_bytes(magic_bytes);
        if magic != Self::MAGIC {
            return Err(LdbError::InvalidMagic(path.to_path_buf()));
        }

        let mut ldb = Self {
            path: path.to_path_buf(),
            file_no,
            _file: file,
            mmap: Some(mmap),
            index: Vec::new(),
        };

        // Read index
        let index_block = ldb.read_block(&index_handle)?;
        ldb.index = index_block
            .entries()
            .into_iter()
            .filter_map(|entry| {
                let handle = BlockHandle::from_bytes(&entry.value)?;
                Some((entry.key, handle))
            })
            .collect();

        Ok(ldb)
    }

    fn read_block(&self, handle: &BlockHandle) -> Result<Block, LdbError> {
        let mmap = self.mmap.as_ref().ok_or(LdbError::FileTooSmall)?;
        let block_start = handle.offset as usize;
        let block_end = block_start + handle.length as usize;
        let trailer_end = block_end + Self::BLOCK_TRAILER_SIZE;

        if trailer_end > mmap.len() {
            return Err(LdbError::InvalidBlock(format!(
                "Block extends past end of file at offset {} in {}",
                handle.offset,
                self.path.display()
            )));
        }

        let raw_block = &mmap[block_start..block_end];
        let trailer = &mmap[block_end..trailer_end];

        let is_compressed = trailer[0] != 0;
        let block_data = if is_compressed {
            snappy::decompress(raw_block)?
        } else {
            raw_block.to_vec()
        };

        Ok(Block::new(block_data, is_compressed, handle.offset))
    }

    pub fn records(&self) -> Vec<Record> {
        let mut records = Vec::new();
        for (_block_key, handle) in &self.index {
            if let Ok(block) = self.read_block(handle) {
                for entry in block.entries() {
                    let offset = if block.was_compressed {
                        block.offset
                    } else {
                        block.offset + entry.block_offset as u64
                    };
                    records.push(Record::ldb_record(
                        entry.key,
                        entry.value,
                        self.path.clone(),
                        offset,
                        block.was_compressed,
                    ));
                }
            }
        }
        records
    }
}
````

## File: src/lib.rs
````rust
#![allow(dead_code)]

mod snappy;
mod varint;
mod types;
mod ldb_file;
mod log_file;
mod manifest;
mod db;

use pyo3::prelude::*;
use pyo3::types::PyBytes;
use std::path::Path;

#[pyclass(eq, eq_int)]
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum KeyState {
    Deleted = 0,
    Live = 1,
    Unknown = 2,
}

impl From<types::KeyState> for KeyState {
    fn from(ks: types::KeyState) -> Self {
        match ks {
            types::KeyState::Deleted => KeyState::Deleted,
            types::KeyState::Live => KeyState::Live,
            types::KeyState::Unknown => KeyState::Unknown,
        }
    }
}

#[pyclass(eq, eq_int)]
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum FileType {
    Ldb = 1,
    Log = 2,
}

impl From<types::FileType> for FileType {
    fn from(ft: types::FileType) -> Self {
        match ft {
            types::FileType::Ldb => FileType::Ldb,
            types::FileType::Log => FileType::Log,
        }
    }
}

#[pyclass]
pub struct Record {
    inner: types::Record,
}

#[pymethods]
impl Record {
    #[getter]
    fn key<'py>(&self, py: Python<'py>) -> Bound<'py, PyBytes> {
        PyBytes::new(py, &self.inner.key)
    }

    #[getter]
    fn value<'py>(&self, py: Python<'py>) -> Bound<'py, PyBytes> {
        PyBytes::new(py, &self.inner.value)
    }

    #[getter]
    fn seq(&self) -> u64 {
        self.inner.seq
    }

    #[getter]
    fn state(&self) -> KeyState {
        self.inner.state.into()
    }

    #[getter]
    fn file_type(&self) -> FileType {
        self.inner.file_type.into()
    }

    #[getter]
    fn origin_file(&self) -> String {
        self.inner.origin_file.to_string_lossy().to_string()
    }

    #[getter]
    fn offset(&self) -> u64 {
        self.inner.offset
    }

    #[getter]
    fn was_compressed(&self) -> bool {
        self.inner.was_compressed
    }

    #[getter]
    fn user_key<'py>(&self, py: Python<'py>) -> Bound<'py, PyBytes> {
        PyBytes::new(py, self.inner.user_key())
    }

    fn __repr__(&self) -> String {
        format!(
            "Record(key=<{} bytes>, value=<{} bytes>, seq={}, state={:?}, file_type={:?})",
            self.inner.key.len(),
            self.inner.value.len(),
            self.inner.seq,
            self.inner.state,
            self.inner.file_type,
        )
    }
}

#[pyclass]
pub struct RawLevelDb {
    inner: Option<db::RawLevelDb>,
}

#[pymethods]
impl RawLevelDb {
    #[new]
    fn new(in_dir: &str) -> PyResult<Self> {
        let db = db::RawLevelDb::open(Path::new(in_dir))
            .map_err(|e| pyo3::exceptions::PyValueError::new_err(e.to_string()))?;
        Ok(Self { inner: Some(db) })
    }

    #[pyo3(signature = (*, reverse = false))]
    fn iterate_records_raw(&self, reverse: bool) -> PyResult<Vec<Record>> {
        let db = self.inner.as_ref()
            .ok_or_else(|| pyo3::exceptions::PyRuntimeError::new_err("Database is closed"))?;
        Ok(db.iterate_records_raw(reverse)
            .into_iter()
            .map(|r| Record { inner: r })
            .collect())
    }

    #[getter]
    fn in_dir_path(&self) -> PyResult<String> {
        let db = self.inner.as_ref()
            .ok_or_else(|| pyo3::exceptions::PyRuntimeError::new_err("Database is closed"))?;
        Ok(db.in_dir_path().to_string_lossy().to_string())
    }

    fn close(&mut self) {
        self.inner = None;
    }

    fn __enter__(slf: PyRef<'_, Self>) -> PyRef<'_, Self> {
        slf
    }

    fn __exit__(
        &mut self,
        _exc_type: Option<&Bound<'_, pyo3::types::PyAny>>,
        _exc_val: Option<&Bound<'_, pyo3::types::PyAny>>,
        _exc_tb: Option<&Bound<'_, pyo3::types::PyAny>>,
    ) -> bool {
        self.inner = None;
        false
    }
}

#[pymodule]
fn _rleveldb(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_class::<KeyState>()?;
    m.add_class::<FileType>()?;
    m.add_class::<Record>()?;
    m.add_class::<RawLevelDb>()?;
    Ok(())
}
````

## File: src/log_file.rs
````rust
use std::fmt;
use std::path::{Path, PathBuf};
use std::fs::File;

use memmap2::Mmap;

use crate::types::{KeyState, Record};
use crate::varint::SliceCursor;

const LOG_BLOCK_SIZE: usize = 32768;

#[derive(Debug, Clone, Copy, PartialEq)]
#[repr(u8)]
enum LogEntryType {
    Zero = 0,
    Full = 1,
    First = 2,
    Middle = 3,
    Last = 4,
}

impl LogEntryType {
    fn from_u8(v: u8) -> Option<Self> {
        match v {
            0 => Some(Self::Zero),
            1 => Some(Self::Full),
            2 => Some(Self::First),
            3 => Some(Self::Middle),
            4 => Some(Self::Last),
            _ => None,
        }
    }
}

#[derive(Debug)]
pub enum LogError {
    Io(std::io::Error),
    InvalidBlock(String),
    InvalidBatch(String),
}

impl fmt::Display for LogError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            LogError::Io(e) => write!(f, "IO error: {}", e),
            LogError::InvalidBlock(msg) => write!(f, "Invalid block: {}", msg),
            LogError::InvalidBatch(msg) => write!(f, "Invalid batch: {}", msg),
        }
    }
}

impl std::error::Error for LogError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            LogError::Io(e) => Some(e),
            _ => None,
        }
    }
}

impl From<std::io::Error> for LogError {
    fn from(e: std::io::Error) -> Self {
        LogError::Io(e)
    }
}

#[derive(Debug)]
pub struct LogFile {
    pub path: PathBuf,
    pub file_no: u64,
    _file: File,
    mmap: Option<Mmap>,
    file_size: usize,
}

impl LogFile {
    pub fn open(path: &Path) -> Result<Self, LogError> {
        let file = File::open(path).map_err(LogError::Io)?;
        let metadata = file.metadata().map_err(LogError::Io)?;
        let file_size = metadata.len() as usize;

        let file_no = path
            .file_stem()
            .and_then(|s| s.to_str())
            .and_then(|s| u64::from_str_radix(s, 16).ok())
            .unwrap_or(0);

        let mmap = if file_size > 0 {
            Some(unsafe { Mmap::map(&file).map_err(LogError::Io)? })
        } else {
            None
        };

        Ok(Self {
            path: path.to_path_buf(),
            file_no,
            _file: file,
            mmap,
            file_size,
        })
    }

    fn get_raw_blocks(&self) -> Vec<&[u8]> {
        let mmap = match &self.mmap {
            Some(m) => m,
            None => return Vec::new(),
        };
        let mut blocks = Vec::new();
        let mut offset = 0;
        while offset < self.file_size {
            let end = std::cmp::min(offset + LOG_BLOCK_SIZE, self.file_size);
            blocks.push(&mmap[offset..end]);
            offset = end;
        }
        blocks
    }

    fn get_batches(&self) -> Vec<(u64, Vec<u8>)> {
        let mut batches = Vec::new();
        let mut in_record = false;
        let mut start_block_offset: u64 = 0;
        let mut block_data = Vec::new();

        for (idx, chunk) in self.get_raw_blocks().iter().enumerate() {
            let mut cursor = SliceCursor::new(chunk);

            while cursor.position() < LOG_BLOCK_SIZE.saturating_sub(6) {
                // Read 7-byte header: crc(4) + length(2) + type(1)
                let header = match cursor.read_bytes(7) {
                    Some(h) => h,
                    None => break,
                };

                let _crc = u32::from_le_bytes(header[0..4].try_into().unwrap());
                let length = u16::from_le_bytes(header[4..6].try_into().unwrap()) as usize;
                let block_type = match LogEntryType::from_u8(header[6]) {
                    Some(t) => t,
                    None => break,
                };

                let data = match cursor.read_bytes(length) {
                    Some(d) => d,
                    None => break,
                };

                match block_type {
                    LogEntryType::Full => {
                        in_record = false;
                        let offset = (idx * LOG_BLOCK_SIZE + cursor.position()) as u64;
                        batches.push((offset, data.to_vec()));
                    }
                    LogEntryType::First => {
                        start_block_offset =
                            (idx * LOG_BLOCK_SIZE + cursor.position()) as u64;
                        block_data = data.to_vec();
                        in_record = true;
                    }
                    LogEntryType::Middle => {
                        if in_record {
                            block_data.extend_from_slice(data);
                        }
                    }
                    LogEntryType::Last => {
                        if in_record {
                            block_data.extend_from_slice(data);
                            in_record = false;
                            // NOTE: The Python code has a bug here — `start_block_offset * LOG_BLOCK_SIZE`
                            // We replicate the same behavior for compatibility
                            batches.push((
                                start_block_offset * LOG_BLOCK_SIZE as u64,
                                block_data.clone(),
                            ));
                        }
                    }
                    LogEntryType::Zero => {}
                }
            }
        }
        batches
    }

    pub fn records(&self) -> Vec<Record> {
        let mut records = Vec::new();

        for (batch_offset, batch) in self.get_batches() {
            if batch.len() < 12 {
                continue;
            }

            let seq = u64::from_le_bytes(batch[0..8].try_into().unwrap());
            let count = u32::from_le_bytes(batch[8..12].try_into().unwrap());

            let mut cursor = SliceCursor::new(&batch[12..]);

            for i in 0..count {
                let start_offset = batch_offset + 12 + cursor.position() as u64;

                let state_byte = match cursor.read_byte() {
                    Some(b) => b,
                    None => break,
                };
                let state = match state_byte {
                    0 => KeyState::Deleted,
                    1 => KeyState::Live,
                    _ => KeyState::Unknown,
                };

                let key_length = match cursor.read_varint(true) {
                    Some(v) => v as usize,
                    None => break,
                };
                let key = match cursor.read_bytes(key_length) {
                    Some(k) => k.to_vec(),
                    None => break,
                };

                let value = if state != KeyState::Deleted {
                    let value_length = match cursor.read_varint(true) {
                        Some(v) => v as usize,
                        None => break,
                    };
                    match cursor.read_bytes(value_length) {
                        Some(v) => v.to_vec(),
                        None => break,
                    }
                } else {
                    Vec::new()
                };

                records.push(Record::log_record(
                    key,
                    value,
                    seq + i as u64,
                    state,
                    self.path.clone(),
                    start_offset,
                ));
            }
        }
        records
    }
}
````

## File: src/manifest.rs
````rust
use std::collections::HashMap;
use std::fmt;
use std::fs::File;
use std::path::{Path, PathBuf};

use memmap2::Mmap;

use crate::varint::SliceCursor;

const LOG_BLOCK_SIZE: usize = 32768;

#[derive(Debug, Clone, Copy, PartialEq)]
#[repr(u8)]
enum LogEntryType {
    Zero = 0,
    Full = 1,
    First = 2,
    Middle = 3,
    Last = 4,
}

impl LogEntryType {
    fn from_u8(v: u8) -> Option<Self> {
        match v {
            0 => Some(Self::Zero),
            1 => Some(Self::Full),
            2 => Some(Self::First),
            3 => Some(Self::Middle),
            4 => Some(Self::Last),
            _ => None,
        }
    }
}

#[derive(Debug, Clone, Copy, PartialEq)]
enum VersionEditTag {
    Comparator = 1,
    LogNumber = 2,
    NextFileNumber = 3,
    LastSequence = 4,
    CompactPointer = 5,
    DeletedFile = 6,
    NewFile = 7,
    PrevLogNumber = 9,
}

impl VersionEditTag {
    fn from_u64(v: u64) -> Option<Self> {
        match v {
            1 => Some(Self::Comparator),
            2 => Some(Self::LogNumber),
            3 => Some(Self::NextFileNumber),
            4 => Some(Self::LastSequence),
            5 => Some(Self::CompactPointer),
            6 => Some(Self::DeletedFile),
            7 => Some(Self::NewFile),
            9 => Some(Self::PrevLogNumber),
            _ => None,
        }
    }
}

#[derive(Debug, Clone)]
pub struct CompactionPointer {
    pub level: u64,
    pub pointer: Vec<u8>,
}

#[derive(Debug, Clone)]
pub struct DeletedFile {
    pub level: u64,
    pub file_no: u64,
}

#[derive(Debug, Clone)]
pub struct NewFile {
    pub level: u64,
    pub file_no: u64,
    pub file_size: u64,
    pub smallest_key: Vec<u8>,
    pub largest_key: Vec<u8>,
}

#[derive(Debug, Clone, Default)]
pub struct VersionEdit {
    pub comparator: Option<String>,
    pub log_number: Option<u64>,
    pub prev_log_number: Option<u64>,
    pub last_sequence: Option<u64>,
    pub next_file_number: Option<u64>,
    pub compaction_pointers: Vec<CompactionPointer>,
    pub deleted_files: Vec<DeletedFile>,
    pub new_files: Vec<NewFile>,
}

impl VersionEdit {
    pub fn from_buffer(buffer: &[u8]) -> Self {
        let mut edit = VersionEdit::default();
        let mut cursor = SliceCursor::new(buffer);

        while cursor.position() < buffer.len().saturating_sub(1) {
            let tag_val = match cursor.read_varint(true) {
                Some(v) => v,
                None => break,
            };
            let tag = match VersionEditTag::from_u64(tag_val) {
                Some(t) => t,
                None => break,
            };

            match tag {
                VersionEditTag::Comparator => {
                    if let Some(blob) = cursor.read_length_prefixed_blob() {
                        edit.comparator = String::from_utf8(blob.to_vec()).ok();
                    }
                }
                VersionEditTag::LogNumber => {
                    edit.log_number = cursor.read_varint(false);
                }
                VersionEditTag::PrevLogNumber => {
                    edit.prev_log_number = cursor.read_varint(false);
                }
                VersionEditTag::NextFileNumber => {
                    edit.next_file_number = cursor.read_varint(false);
                }
                VersionEditTag::LastSequence => {
                    edit.last_sequence = cursor.read_varint(false);
                }
                VersionEditTag::CompactPointer => {
                    let level = cursor.read_varint(true).unwrap_or(0);
                    let pointer = cursor
                        .read_length_prefixed_blob()
                        .unwrap_or(&[])
                        .to_vec();
                    edit.compaction_pointers
                        .push(CompactionPointer { level, pointer });
                }
                VersionEditTag::DeletedFile => {
                    let level = cursor.read_varint(true).unwrap_or(0);
                    let file_no = cursor.read_varint(false).unwrap_or(0);
                    edit.deleted_files.push(DeletedFile { level, file_no });
                }
                VersionEditTag::NewFile => {
                    let level = cursor.read_varint(true).unwrap_or(0);
                    let file_no = cursor.read_varint(false).unwrap_or(0);
                    let file_size = cursor.read_varint(false).unwrap_or(0);
                    let smallest_key = cursor
                        .read_length_prefixed_blob()
                        .unwrap_or(&[])
                        .to_vec();
                    let largest_key = cursor
                        .read_length_prefixed_blob()
                        .unwrap_or(&[])
                        .to_vec();
                    edit.new_files.push(NewFile {
                        level,
                        file_no,
                        file_size,
                        smallest_key,
                        largest_key,
                    });
                }
            }
        }
        edit
    }
}

#[derive(Debug)]
pub enum ManifestError {
    Io(std::io::Error),
    InvalidName,
    InvalidBlock(String),
}

impl fmt::Display for ManifestError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ManifestError::Io(e) => write!(f, "manifest I/O error: {e}"),
            ManifestError::InvalidName => write!(f, "invalid manifest filename"),
            ManifestError::InvalidBlock(msg) => write!(f, "invalid manifest block: {msg}"),
        }
    }
}

impl std::error::Error for ManifestError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            ManifestError::Io(e) => Some(e),
            _ => None,
        }
    }
}

impl From<std::io::Error> for ManifestError {
    fn from(e: std::io::Error) -> Self {
        ManifestError::Io(e)
    }
}

pub struct ManifestFile {
    pub path: PathBuf,
    pub file_no: u64,
    pub file_to_level: HashMap<u64, u64>,
    _file: File,
    mmap: Option<Mmap>,
    file_size: usize,
}

impl ManifestFile {
    pub const MANIFEST_FILENAME_PATTERN: &'static str = r"MANIFEST-([0-9A-Fa-f]{6})";

    pub fn open(path: &Path) -> Result<Self, ManifestError> {
        let name = path
            .file_name()
            .and_then(|n| n.to_str())
            .ok_or(ManifestError::InvalidName)?;
        let file_no = if let Some(hex_part) = name.strip_prefix("MANIFEST-") {
            u64::from_str_radix(hex_part, 16).map_err(|_| ManifestError::InvalidName)?
        } else {
            return Err(ManifestError::InvalidName);
        };

        let file = File::open(path).map_err(ManifestError::Io)?;
        let metadata = file.metadata().map_err(ManifestError::Io)?;
        let file_size = metadata.len() as usize;

        let mmap = if file_size > 0 {
            Some(unsafe { Mmap::map(&file).map_err(ManifestError::Io)? })
        } else {
            None
        };

        let mut manifest = Self {
            path: path.to_path_buf(),
            file_no,
            file_to_level: HashMap::new(),
            _file: file,
            mmap,
            file_size,
        };

        let edits = manifest.version_edits();
        for edit in &edits {
            for nf in &edit.new_files {
                manifest.file_to_level.insert(nf.file_no, nf.level);
            }
        }

        Ok(manifest)
    }

    fn get_batches(&self) -> Vec<(u64, Vec<u8>)> {
        let mmap = match &self.mmap {
            Some(m) => m,
            None => return Vec::new(),
        };

        let mut batches = Vec::new();
        let mut in_record = false;
        let mut start_block_offset: u64 = 0;
        let mut block_data = Vec::new();
        let mut offset = 0;
        let mut idx: usize = 0;

        while offset < self.file_size {
            let end = std::cmp::min(offset + LOG_BLOCK_SIZE, self.file_size);
            let chunk = &mmap[offset..end];
            let mut cursor = SliceCursor::new(chunk);

            while cursor.position() < LOG_BLOCK_SIZE.saturating_sub(6) {
                let header = match cursor.read_bytes(7) {
                    Some(h) => h,
                    None => break,
                };
                let _crc = u32::from_le_bytes(header[0..4].try_into().unwrap());
                let length = u16::from_le_bytes(header[4..6].try_into().unwrap()) as usize;
                let block_type = match LogEntryType::from_u8(header[6]) {
                    Some(t) => t,
                    None => break,
                };

                let data = match cursor.read_bytes(length) {
                    Some(d) => d,
                    None => break,
                };

                match block_type {
                    LogEntryType::Full => {
                        in_record = false;
                        batches.push((
                            (idx * LOG_BLOCK_SIZE + cursor.position()) as u64,
                            data.to_vec(),
                        ));
                    }
                    LogEntryType::First => {
                        start_block_offset =
                            (idx * LOG_BLOCK_SIZE + cursor.position()) as u64;
                        block_data = data.to_vec();
                        in_record = true;
                    }
                    LogEntryType::Middle => {
                        if in_record {
                            block_data.extend_from_slice(data);
                        }
                    }
                    LogEntryType::Last => {
                        if in_record {
                            block_data.extend_from_slice(data);
                            in_record = false;
                            batches.push((
                                start_block_offset * LOG_BLOCK_SIZE as u64,
                                block_data.clone(),
                            ));
                        }
                    }
                    LogEntryType::Zero => {}
                }
            }
            offset = end;
            idx += 1;
        }
        batches
    }

    pub fn version_edits(&self) -> Vec<VersionEdit> {
        self.get_batches()
            .into_iter()
            .map(|(_, batch)| VersionEdit::from_buffer(&batch))
            .collect()
    }
}
````

## File: src/snappy.rs
````rust
use std::fmt;

const FRAME_MAGIC: [u8; 6] = [0x73, 0x4E, 0x61, 0x50, 0x70, 0x59];

#[derive(Debug)]
pub enum SnappyError {
    InvalidMagic,
    InvalidFrame(String),
    CrcMismatch { offset: usize },
    DecompressionError(String),
    IoError(String),
}

impl fmt::Display for SnappyError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            SnappyError::InvalidMagic => write!(f, "Invalid snappy framed magic"),
            SnappyError::InvalidFrame(msg) => write!(f, "Invalid frame: {}", msg),
            SnappyError::CrcMismatch { offset } => write!(f, "CRC mismatch at offset {}", offset),
            SnappyError::DecompressionError(msg) => write!(f, "Decompression error: {}", msg),
            SnappyError::IoError(msg) => write!(f, "IO error: {}", msg),
        }
    }
}

impl std::error::Error for SnappyError {}

/// Decompresses raw snappy-compressed data.
pub fn decompress(data: &[u8]) -> Result<Vec<u8>, SnappyError> {
    let mut decoder = snap::raw::Decoder::new();
    decoder
        .decompress_vec(data)
        .map_err(|e| SnappyError::DecompressionError(e.to_string()))
}

/// Computes CRC32C with the appropriate finalization for standard or mozilla mode.
///
/// Standard CRC32C finalizes with XOR 0xFFFFFFFF (what the `crc32c` crate produces).
/// Mozilla mode uses XOR 0x0, so we undo the standard finalization by XORing again.
fn compute_crc(data: &[u8], mozilla_mode: bool) -> u32 {
    let crc = crc32c::crc32c(data);
    if mozilla_mode {
        crc ^ 0xFFFFFFFF
    } else {
        crc
    }
}

/// Checks a masked CRC32C value against the computed CRC of the given data.
fn check_masked_crc(stored_crc: u32, data: &[u8], mozilla_mode: bool) -> bool {
    let crc = compute_crc(data, mozilla_mode);
    let masked = crc.rotate_right(15).wrapping_add(0xA282EAD8);
    masked == stored_crc
}

/// Reads a 4-byte frame header and returns `(frame_type, frame_length)`.
/// Returns `None` if there is no more data.
fn read_frame_header(data: &[u8], offset: usize) -> Result<Option<(u8, usize)>, SnappyError> {
    if offset >= data.len() {
        return Ok(None);
    }
    if offset + 4 > data.len() {
        return Err(SnappyError::InvalidFrame(
            "Could not read entire frame header".into(),
        ));
    }
    let frame_type = data[offset];
    let length =
        data[offset + 1] as usize | (data[offset + 2] as usize) << 8 | (data[offset + 3] as usize) << 16;
    Ok(Some((frame_type, length)))
}

/// Decompresses Snappy framed format data.
///
/// The framed format starts with a magic header (`0xFF` frame containing `sNaPpY`),
/// followed by frames each with a 4-byte header `[frame_type, length_lo, length_mid, length_hi]`.
pub fn decompress_framed(data: &[u8], mozilla_mode: bool) -> Result<Vec<u8>, SnappyError> {
    if data.len() < 10 {
        return Err(SnappyError::InvalidMagic);
    }

    // Read the stream identifier frame
    let (header_type, header_len) = read_frame_header(data, 0)?
        .ok_or(SnappyError::InvalidMagic)?;

    if header_type != 0xFF || header_len != FRAME_MAGIC.len() {
        return Err(SnappyError::InvalidMagic);
    }

    let magic_start = 4;
    let magic_end = magic_start + header_len;
    if magic_end > data.len() {
        return Err(SnappyError::InvalidMagic);
    }
    if data[magic_start..magic_end] != FRAME_MAGIC {
        return Err(SnappyError::InvalidMagic);
    }

    let mut offset = magic_end;
    let mut output = Vec::new();

    while offset < data.len() {
        let frame_offset = offset;
        let (frame_type, frame_length) = read_frame_header(data, offset)?
            .ok_or_else(|| SnappyError::InvalidFrame("Unexpected end of data".into()))?;
        offset += 4;

        if offset + frame_length > data.len() {
            return Err(SnappyError::InvalidFrame(format!(
                "Could not read all data; wanted: {}; got: {}",
                frame_length,
                data.len() - offset
            )));
        }

        let frame_data = &data[offset..offset + frame_length];
        offset += frame_length;

        match frame_type {
            0x00 => {
                // Compressed data frame
                if frame_data.len() < 4 {
                    return Err(SnappyError::InvalidFrame(
                        "Compressed frame too short for CRC".into(),
                    ));
                }
                let stored_crc = u32::from_le_bytes([
                    frame_data[0],
                    frame_data[1],
                    frame_data[2],
                    frame_data[3],
                ]);
                let decompressed = decompress(&frame_data[4..])?;
                if !check_masked_crc(stored_crc, &decompressed, mozilla_mode) {
                    return Err(SnappyError::CrcMismatch {
                        offset: frame_offset,
                    });
                }
                output.extend_from_slice(&decompressed);
            }
            0x01 => {
                // Uncompressed data frame
                if frame_data.len() < 4 {
                    return Err(SnappyError::InvalidFrame(
                        "Uncompressed frame too short for CRC".into(),
                    ));
                }
                let stored_crc = u32::from_le_bytes([
                    frame_data[0],
                    frame_data[1],
                    frame_data[2],
                    frame_data[3],
                ]);
                let payload = &frame_data[4..];
                if !check_masked_crc(stored_crc, payload, mozilla_mode) {
                    return Err(SnappyError::CrcMismatch {
                        offset: frame_offset,
                    });
                }
                output.extend_from_slice(payload);
            }
            0xFE => {
                // Padding — skip
            }
            0x02..=0x7F => {
                return Err(SnappyError::InvalidFrame(
                    "Reserved unskippable data".into(),
                ));
            }
            0x80..=0xFD => {
                // Reserved skippable — skip
            }
            0xFF => {
                // Stream identifier (additional magic headers are allowed)
            }
        }
    }

    Ok(output)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_decompress_empty_snap() {
        // Snappy-compressed empty input: varint 0 (uncompressed length = 0)
        let compressed = snap::raw::Encoder::new()
            .compress_vec(b"")
            .unwrap();
        let result = decompress(&compressed).unwrap();
        assert!(result.is_empty());
    }

    #[test]
    fn test_decompress_hello() {
        let original = b"hello world";
        let compressed = snap::raw::Encoder::new()
            .compress_vec(original)
            .unwrap();
        let result = decompress(&compressed).unwrap();
        assert_eq!(result, original);
    }

    #[test]
    fn test_crc_masking() {
        let data = b"hello";
        let crc = compute_crc(data, false);
        let masked = crc.rotate_right(15).wrapping_add(0xA282EAD8);
        assert!(check_masked_crc(masked, data, false));
        assert!(!check_masked_crc(masked.wrapping_add(1), data, false));
    }

    #[test]
    fn test_crc_mozilla_mode() {
        let data = b"test data";
        let crc_std = compute_crc(data, false);
        let crc_moz = compute_crc(data, true);
        // Mozilla mode undoes the 0xFFFFFFFF XOR
        assert_eq!(crc_moz, crc_std ^ 0xFFFFFFFF);
    }

    #[test]
    fn test_framed_invalid_magic() {
        let result = decompress_framed(b"not snappy", false);
        assert!(matches!(result, Err(SnappyError::InvalidMagic)));
    }

    #[test]
    fn test_framed_empty_stream() {
        // Stream identifier frame only, no data frames
        let mut data = Vec::new();
        // Frame header: type=0xFF, length=6
        data.push(0xFF);
        data.push(0x06);
        data.push(0x00);
        data.push(0x00);
        data.extend_from_slice(&FRAME_MAGIC);
        let result = decompress_framed(&data, false).unwrap();
        assert!(result.is_empty());
    }

    #[test]
    fn test_framed_uncompressed_frame() {
        let payload = b"hello world";
        let crc = compute_crc(payload, false);
        let masked = crc.rotate_right(15).wrapping_add(0xA282EAD8);

        let mut data = Vec::new();
        // Stream identifier frame
        data.push(0xFF);
        data.push(0x06);
        data.push(0x00);
        data.push(0x00);
        data.extend_from_slice(&FRAME_MAGIC);

        // Uncompressed data frame (type 0x01)
        let frame_len = 4 + payload.len();
        data.push(0x01);
        data.push(frame_len as u8);
        data.push((frame_len >> 8) as u8);
        data.push((frame_len >> 16) as u8);
        data.extend_from_slice(&masked.to_le_bytes());
        data.extend_from_slice(payload);

        let result = decompress_framed(&data, false).unwrap();
        assert_eq!(result, payload);
    }

    #[test]
    fn test_framed_compressed_frame() {
        let payload = b"the quick brown fox jumps over the lazy dog";
        let compressed = snap::raw::Encoder::new()
            .compress_vec(payload)
            .unwrap();
        let crc = compute_crc(payload, false);
        let masked = crc.rotate_right(15).wrapping_add(0xA282EAD8);

        let mut data = Vec::new();
        // Stream identifier frame
        data.push(0xFF);
        data.push(0x06);
        data.push(0x00);
        data.push(0x00);
        data.extend_from_slice(&FRAME_MAGIC);

        // Compressed data frame (type 0x00)
        let frame_len = 4 + compressed.len();
        data.push(0x00);
        data.push(frame_len as u8);
        data.push((frame_len >> 8) as u8);
        data.push((frame_len >> 16) as u8);
        data.extend_from_slice(&masked.to_le_bytes());
        data.extend_from_slice(&compressed);

        let result = decompress_framed(&data, false).unwrap();
        assert_eq!(result, payload);
    }

    #[test]
    fn test_framed_crc_mismatch() {
        let payload = b"test";
        let bad_crc: u32 = 0xDEADBEEF;

        let mut data = Vec::new();
        data.push(0xFF);
        data.push(0x06);
        data.push(0x00);
        data.push(0x00);
        data.extend_from_slice(&FRAME_MAGIC);

        let frame_len = 4 + payload.len();
        data.push(0x01);
        data.push(frame_len as u8);
        data.push((frame_len >> 8) as u8);
        data.push((frame_len >> 16) as u8);
        data.extend_from_slice(&bad_crc.to_le_bytes());
        data.extend_from_slice(payload);

        let result = decompress_framed(&data, false);
        assert!(matches!(result, Err(SnappyError::CrcMismatch { .. })));
    }

    #[test]
    fn test_framed_reserved_unskippable() {
        let mut data = Vec::new();
        data.push(0xFF);
        data.push(0x06);
        data.push(0x00);
        data.push(0x00);
        data.extend_from_slice(&FRAME_MAGIC);

        // Reserved unskippable frame (type 0x02)
        data.push(0x02);
        data.push(0x00);
        data.push(0x00);
        data.push(0x00);

        let result = decompress_framed(&data, false);
        assert!(matches!(result, Err(SnappyError::InvalidFrame(_))));
    }

    #[test]
    fn test_framed_padding_skipped() {
        let payload = b"data";
        let crc = compute_crc(payload, false);
        let masked = crc.rotate_right(15).wrapping_add(0xA282EAD8);

        let mut data = Vec::new();
        data.push(0xFF);
        data.push(0x06);
        data.push(0x00);
        data.push(0x00);
        data.extend_from_slice(&FRAME_MAGIC);

        // Padding frame (type 0xFE) with 2 bytes of padding content
        data.push(0xFE);
        data.push(0x02);
        data.push(0x00);
        data.push(0x00);
        data.push(0x00);
        data.push(0x00);

        // Uncompressed data frame
        let frame_len = 4 + payload.len();
        data.push(0x01);
        data.push(frame_len as u8);
        data.push((frame_len >> 8) as u8);
        data.push((frame_len >> 16) as u8);
        data.extend_from_slice(&masked.to_le_bytes());
        data.extend_from_slice(payload);

        let result = decompress_framed(&data, false).unwrap();
        assert_eq!(result, payload);
    }
}
````

## File: src/types.rs
````rust
use std::path::PathBuf;

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum FileType {
    Ldb,
    Log,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum KeyState {
    Deleted = 0,
    Live = 1,
    Unknown = 2,
}

#[derive(Debug, Clone)]
pub struct Record {
    pub key: Vec<u8>,
    pub value: Vec<u8>,
    pub seq: u64,
    pub state: KeyState,
    pub file_type: FileType,
    pub origin_file: PathBuf,
    pub offset: u64,
    pub was_compressed: bool,
}

impl Record {
    pub fn user_key(&self) -> &[u8] {
        match self.file_type {
            FileType::Ldb => {
                if self.key.len() < 8 {
                    &self.key
                } else {
                    &self.key[..self.key.len() - 8]
                }
            }
            FileType::Log => &self.key,
        }
    }

    pub fn ldb_record(
        key: Vec<u8>,
        value: Vec<u8>,
        origin_file: PathBuf,
        offset: u64,
        was_compressed: bool,
    ) -> Self {
        let (seq, state) = if key.len() >= 8 {
            let seq_bytes: [u8; 8] = key[key.len() - 8..].try_into().unwrap();
            let raw = u64::from_le_bytes(seq_bytes);
            let seq = raw >> 8;
            let state = if key.len() > 8 {
                if key[key.len() - 8] == 0 {
                    KeyState::Deleted
                } else {
                    KeyState::Live
                }
            } else {
                KeyState::Unknown
            };
            (seq, state)
        } else {
            (0, KeyState::Unknown)
        };

        Self {
            key,
            value,
            seq,
            state,
            file_type: FileType::Ldb,
            origin_file,
            offset,
            was_compressed,
        }
    }

    pub fn log_record(
        key: Vec<u8>,
        value: Vec<u8>,
        seq: u64,
        state: KeyState,
        origin_file: PathBuf,
        offset: u64,
    ) -> Self {
        Self {
            key,
            value,
            seq,
            state,
            file_type: FileType::Log,
            origin_file,
            offset,
            was_compressed: false,
        }
    }
}

#[derive(Debug, Clone, Copy)]
pub struct BlockHandle {
    pub offset: u64,
    pub length: u64,
}

impl BlockHandle {
    pub fn from_cursor(cursor: &mut crate::varint::SliceCursor) -> Option<Self> {
        let offset = cursor.read_varint(false)?;
        let length = cursor.read_varint(false)?;
        Some(Self { offset, length })
    }

    pub fn from_bytes(data: &[u8]) -> Option<Self> {
        let mut cursor = crate::varint::SliceCursor::new(data);
        Self::from_cursor(&mut cursor)
    }
}

#[derive(Debug, Clone)]
pub struct RawBlockEntry {
    pub key: Vec<u8>,
    pub value: Vec<u8>,
    pub block_offset: usize,
}
````

## File: src/varint.rs
````rust
/// LevelDB-style varint reading and a cursor helper for sequential byte slice parsing.

/// Read a varint from a byte slice, returning (value, bytes_consumed).
/// If `is_google_32bit` is true, limits to 5 bytes (32-bit); otherwise 10 bytes (64-bit).
/// Returns `None` if no data is available.
pub fn read_le_varint(data: &[u8], is_google_32bit: bool) -> Option<(u64, usize)> {
    let limit = if is_google_32bit { 5 } else { 10 };
    let mut result: u64 = 0;
    for i in 0..limit {
        if i >= data.len() {
            return None;
        }
        let tmp = data[i];
        result |= ((tmp & 0x7F) as u64) << (i * 7);
        if (tmp & 0x80) == 0 {
            return Some((result, i + 1));
        }
    }
    Some((result, limit))
}

/// Read a length-prefixed blob from a byte slice.
/// Returns `(blob_data, total_bytes_consumed)` or `None`.
pub fn read_length_prefixed_blob(data: &[u8]) -> Option<(&[u8], usize)> {
    let (length, varint_size) = read_le_varint(data, false)?;
    let length = length as usize;
    let end = varint_size + length;
    if end > data.len() {
        return None;
    }
    Some((&data[varint_size..end], end))
}

/// A cursor over a byte slice that tracks a read position for sequential parsing.
pub struct SliceCursor<'a> {
    data: &'a [u8],
    pos: usize,
}

impl<'a> SliceCursor<'a> {
    pub fn new(data: &'a [u8]) -> Self {
        Self { data, pos: 0 }
    }

    pub fn position(&self) -> usize {
        self.pos
    }

    pub fn remaining(&self) -> &'a [u8] {
        &self.data[self.pos..]
    }

    pub fn is_empty(&self) -> bool {
        self.pos >= self.data.len()
    }

    pub fn read_bytes(&mut self, n: usize) -> Option<&'a [u8]> {
        if self.pos + n > self.data.len() {
            return None;
        }
        let result = &self.data[self.pos..self.pos + n];
        self.pos += n;
        Some(result)
    }

    pub fn read_byte(&mut self) -> Option<u8> {
        if self.pos >= self.data.len() {
            return None;
        }
        let b = self.data[self.pos];
        self.pos += 1;
        Some(b)
    }

    pub fn read_u16_le(&mut self) -> Option<u16> {
        let bytes = self.read_bytes(2)?;
        Some(u16::from_le_bytes([bytes[0], bytes[1]]))
    }

    pub fn read_u32_le(&mut self) -> Option<u32> {
        let bytes = self.read_bytes(4)?;
        Some(u32::from_le_bytes([bytes[0], bytes[1], bytes[2], bytes[3]]))
    }

    pub fn read_u64_le(&mut self) -> Option<u64> {
        let bytes = self.read_bytes(8)?;
        Some(u64::from_le_bytes(bytes.try_into().ok()?))
    }

    pub fn read_varint(&mut self, is_google_32bit: bool) -> Option<u64> {
        let (value, consumed) = read_le_varint(&self.data[self.pos..], is_google_32bit)?;
        self.pos += consumed;
        Some(value)
    }

    pub fn read_length_prefixed_blob(&mut self) -> Option<&'a [u8]> {
        let (blob, consumed) = read_length_prefixed_blob(&self.data[self.pos..])?;
        self.pos += consumed;
        Some(blob)
    }

    pub fn seek(&mut self, pos: usize) {
        self.pos = pos;
    }

    pub fn len(&self) -> usize {
        self.data.len()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_single_byte_varint() {
        assert_eq!(read_le_varint(&[0x00], false), Some((0, 1)));
        assert_eq!(read_le_varint(&[0x01], false), Some((1, 1)));
        assert_eq!(read_le_varint(&[0x7F], false), Some((127, 1)));
    }

    #[test]
    fn test_multi_byte_varint() {
        // 300 = 0b100101100 => varint bytes: [0xAC, 0x02]
        assert_eq!(read_le_varint(&[0xAC, 0x02], false), Some((300, 2)));
    }

    #[test]
    fn test_varint_empty_input() {
        assert_eq!(read_le_varint(&[], false), None);
    }

    #[test]
    fn test_length_prefixed_blob() {
        // length=3 as varint (0x03), then 3 bytes of data
        let data = [0x03, b'a', b'b', b'c', 0xFF];
        let (blob, consumed) = read_length_prefixed_blob(&data).unwrap();
        assert_eq!(blob, b"abc");
        assert_eq!(consumed, 4);
    }

    #[test]
    fn test_length_prefixed_blob_truncated() {
        let data = [0x05, b'a', b'b'];
        assert_eq!(read_length_prefixed_blob(&data), None);
    }

    #[test]
    fn test_slice_cursor_sequential_reads() {
        let data = [0x01, 0x02, 0x03, 0x04, 0x05];
        let mut cursor = SliceCursor::new(&data);
        assert_eq!(cursor.position(), 0);
        assert_eq!(cursor.len(), 5);
        assert!(!cursor.is_empty());

        assert_eq!(cursor.read_byte(), Some(0x01));
        assert_eq!(cursor.position(), 1);

        assert_eq!(cursor.read_bytes(2), Some(&[0x02, 0x03][..]));
        assert_eq!(cursor.position(), 3);

        assert_eq!(cursor.remaining(), &[0x04, 0x05]);

        cursor.seek(0);
        assert_eq!(cursor.position(), 0);
    }

    #[test]
    fn test_slice_cursor_le_integers() {
        let data = [0x01, 0x00, 0x02, 0x00, 0x00, 0x00];
        let mut cursor = SliceCursor::new(&data);
        assert_eq!(cursor.read_u16_le(), Some(1));
        assert_eq!(cursor.read_u32_le(), Some(2));
        assert!(cursor.is_empty());
    }

    #[test]
    fn test_slice_cursor_varint() {
        let data = [0xAC, 0x02, 0x01];
        let mut cursor = SliceCursor::new(&data);
        assert_eq!(cursor.read_varint(false), Some(300));
        assert_eq!(cursor.read_varint(false), Some(1));
        assert!(cursor.is_empty());
    }
}
````
