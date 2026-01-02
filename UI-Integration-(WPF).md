# UI Integration Guide

This page covers how the WPF UI (`Bio3SourcenextSaveEditor`) integrates with the `Library` project, including common patterns and pitfalls.

## Key integration points

- Loading saves: the UI loads a `Library.SaveGame` instance and binds UI controls to its values.
- Inventory / Item edits: UI controls display `Inventory` values but must write changes back to `SaveGame`.
- Item images: UI loads the atlas via `Library.ItemImage.OpenItemAtlasStream()` and draws sprites.

## Examples

- Loading and displaying

```vbnet
saveGame = New Library.SaveGame(path)
SaveDataInfoPanel.SaveData = saveGame  ' DependencyProperty triggers UI init

Dim inv = saveGame.JillsInventory
For Each item In inv.GetItems()
    ' Create ItemInteractable controls that draw the item
Next
```

- Persisting an item change in MainWindow

When an item is modified in the ItemModifyWindow, write the changed `Item` back into the correct `Inventory` and assign it back to `SaveGame`:

```vbnet
Dim inv = saveGame.JillsInventory
inv.SetItem(index, modifiedItem)
saveGame.JillsInventory = inv
```

## Concurrency model

- Long-running work (loading and saving) should be performed on background threads while UI updates are marshalled to the UI thread. The sample WPF app uses `Task.Run` to load/save and `Await` to sequence UI updates.

## Common pitfalls

- Mutating `Item` copy in the UI will not update the `SaveGame` bytes until you persist it explicitly back into the `Inventory` and reassign it to the `SaveGame`.
- The `SaveGame` API expects full `Inventory` bytes when setting back; use the provided `ToBytes()` or `SetItem` helpers rather than trying to modify `SaveGame` internal byte array directly.

