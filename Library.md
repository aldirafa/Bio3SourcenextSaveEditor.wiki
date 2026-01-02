# Library — Deep Dive

This page documents the `Library` project, which provides the core model for reading and modifying Resident Evil 3 `.bio3` save files.

## Contents
- Overview
- Project layout
- SaveGame internals
- Inventory and Item semantics
- ItemImage mapping and embedded asset access
- API usage examples
- Best practices and pitfalls

Credits for the Library:
```
Resident Evil 3: Nemesis – Save Game Hacking Guide
by Shockproof_Jamo, Version 1.1, Updated 8 October 2009: https : //gamefaqs.gamespot.com/pc/431704-resident-evil-3-nemesis/faqs/36465
```

## Overview

`Library` is intentionally UI-agnostic and targets `netstandard2.0` so it can be referenced by different front-ends (WPF, WinUI, console tools, unit tests, etc.). Its responsibilities are:

- Read raw save bytes from a provided file path or stream.
- Provide convenient properties that map into the save layout (difficulty, coordinates, inventories, weapons, etc.).
- Allow modifications to the in-memory save bytes and write them back to disk via `Save()`.

## Project layout

- `SaveGame.vb` — the main entry point for loading, reading, and saving save files.
- `DataTypes/` — domain types such as `Item.vb`, `Inventory.vb`, `ItemID.vb`, `ItemAttribute.vb`, `PlayArea.vb`, `PlayerCharacter.vb`, and `JillOutfit.vb`.
- `ItemImages/ItemImage.vb` — UI-agnostic mapping from `ItemID` to atlas index and `OpenItemAtlasStream()` to access the embedded PNG.
- `Utils.vb` — helper functions for enum descriptions and lookups.

## SaveGame internals

- `SaveGame` stores the save data as a single internal byte array (loaded from file).
- Properties read and write to this byte buffer using offsets matching the game's save format.
- `Save()` writes the modified internal buffer back to the original file path.

## Inventory and Item semantics

- `Item` is a `Structure` (value type) of exactly 4 bytes. This matches how items are packed in the save file.
- `Inventory` objects are constructed from a slice of the `SaveGame` byte buffer and expose `GetItems()`, `ToBytes()`, and `SetItem()` helpers.
- Important: many `SaveGame` properties return *copies* (new `Inventory` instances) so modifications to returned `Inventory` objects do not automatically write back into the `SaveGame` buffer. To persist changes, assign the modified `Inventory` back to the `SaveGame` property.

## ItemImage mapping and embedded asset access

- The library contains a `26073.png` atlas embedded as a resource.
- `ItemImage.ItemIDToImageIndex` provides mapping from `ItemID` to atlas index.
- `ItemImage.OpenItemAtlasStream()` returns a `Stream` to the embedded PNG so UI projects can load the image without the library depending on UI frameworks.

## API usage examples

- Loading and saving

```vbnet
Dim sg = New Library.SaveGame("C:\path\to\file.bio3")
' modify
sg.Difficulty = True
sg.Save()
```

- Modifying inventory

```vbnet
Dim inv = sg.JillsInventory
inv.SetItem(0, New Library.Item(Library.ItemID.Handgun, 15, Library.ItemAttribute.AmmoDisplayBlue))
sg.JillsInventory = inv
sg.Save()
```

## Best practices & pitfalls

- Remember to set the modified `Inventory` back on the `SaveGame` object to persist changes.
- `Item` being a structure means UI controls often hold copies; be careful to propagate updates into `SaveGame`.
- For large-scale or frequent updates, consider adding `SetInventoryItem` helper methods on `SaveGame` to avoid constructing `Inventory` copies frequently.

See `SaveGame.md` and `Inventory_Item.md` for more specific API documentation.