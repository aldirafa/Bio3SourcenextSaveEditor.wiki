# Troubleshooting

Common issues and how to resolve them.

## Images not showing

- Ensure the embedded resource `26073.png` is present in the `Library` assembly. Inspect `Library.vbproj` to confirm `EmbeddedResource` include.
- Verify `Library.ItemImage.OpenItemAtlasStream()` is returning a non-null stream.

## Modifications not saved

- Ensure you assign modified `Inventory` back to the `SaveGame` property after changing items (see `Inventory_Item.md`).
- Confirm `Save()` was called and no exceptions were thrown during write.

## UI freezes during load/save

- The UI in this repo offloads load/save work to background threads with `Task.Run`. Ensure you do not call blocking operations on the UI thread.

## Exceptions on startup

- If WPF types can't be found, ensure the WPF UI project targets a Windows-capable framework and `UseWPF` is set in the project file.

