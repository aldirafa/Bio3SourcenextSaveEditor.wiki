# Inventory and Item

This page explains `Inventory` and `Item` types and how to work with them safely.

## Item

- `Item` is a `Structure` (4 bytes): `{ ID As ItemID, Ammo As Byte, Attribute As ItemAttribute, FourthByte As Byte }`.
- Construct via `New Item(ItemID, ammo, attribute)` or from a byte array: `New Item(bytes)`.
- Convert back to bytes with `ToBytes()`.

## Inventory

- `Inventory` represents a fixed-length list of `Item` values.
- When constructed from bytes it calculates `InventorySize = Items.Length / 4` and populates internal `Item()` array.
- Public API:
  - `GetItems()` — returns the internal `Item()` array reference created for this `Inventory` instance.
  - `ToBytes()` — packs items into a byte array matching the save layout.
  - `SetItem(index, Item)` — replace an item in this `Inventory` instance.
  - `SetItems(Item())` — replace entire items array (length must match inventory size).

## Important details

- `SaveGame` properties such as `JillsInventory` create new `Inventory` instances from a slice of the internal buffer. Modifying the returned `Inventory` does not change the `SaveGame` buffer until you assign the `Inventory` back to `SaveGame`.
- Be careful with UI controls: many store `Item` copies, so ensure you write the modified `Item` back using `Inventory.SetItem` and reassign the inventory to `SaveGame`.

## Examples

```vbnet
Dim inv = sg.JillsInventory
inv.SetItem(5, New Library.Item(Library.ItemID.Magnum, 6, Library.ItemAttribute.AmmoDisplayRed))
sg.JillsInventory = inv
sg.Save()
```

## Performance

- Constructing `Inventory` instances involves array copying. For heavy modifications a `SaveGame`-level API (e.g., `SetInventoryItem(character, isItemBox, index, item)`) can be added to avoid frequent allocate/copy cycles.

