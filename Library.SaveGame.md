# SaveGame Reference

`SaveGame` is the central model type in the `Library` project. This page documents its constructors, properties, and important behaviors.

## Constructors

- `New(file As IO.FileInfo)` — load from a `FileInfo`.
- `New(filePath As String)` — load from a file path.
- `New(data As Byte(), filePath As String)` — construct from a byte array and a path.
- `New(data As Byte(), fileInfo As FileInfo)` — construct from bytes and FileInfo.

## Core methods

- `Save()` — writes the internal bytes back to the file specified by the constructor. This overwrites the original file.

## Key properties

- `File` — `FileInfo` of the source save file.
- `Difficulty` — Boolean flag (easy/hard).
- `XYCoordinates`, `XCoordinate`, `YCoordinate` — player coordinates.
- `EpiloguesUnlocked` — Byte value (0..8 range).
- `NumOfSaves` — Byte value.
- `Area`, `Room`, `Character`, `Outfit` — enums representing location and player choices.
- `JillsInventory`, `JillsItemBox`, `CarlosInventory`, `CarlosItemBox` — `Inventory` properties. IMPORTANT: these properties return new `Inventory` instances constructed from the internal bytes. Write back with `sg.JillsInventory = modifiedInventory`.
- `JillsWeapon`, `CarlosWeapon` — `ItemID` values for equipped weapons.
- `JillSidepackEnabled`, `CarlosSidepack` — booleans.
- `Poisoned` — boolean representing poisoned status.

## Design notes

- `SaveGame` directly manipulates a single internal byte buffer for performance and fidelity with the original save layout.
- Properties map to exact offsets in the buffer; see `SaveGame.vb` source for offset constants.

## Threading

- `SaveGame` is not thread-safe by itself. If your app performs concurrent reads/writes, ensure synchronization around `SaveGame` instance usage.

## Persistence pattern

- Typical pattern is:
  1. Load `SaveGame`.
  2. Read properties or construct `Inventory` objects for display.
  3. Modify values and write them back via property setters or reassign modified `Inventory` instances.
  4. Call `Save()` to persist to disk.

## Examples

See `Library.md` for short examples. For UI integration examples, see `UIIntegration.md`.