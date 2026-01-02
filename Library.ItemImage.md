# Item Images and Atlas

This page documents the item atlas and how UI projects should consume it.

## Atlas location

- The item atlas PNG (`26073.png`) is embedded into the `Library` assembly under `ItemImages/26073.png` and included as an `EmbeddedResource`.

Credits for the atlas:

```
Inventory Items from Resident Evil 3: Nemesis (Playstation)
Ripped by Ultimecia: https : //www.spriters-resource.com/playstation/resi3/asset/26073/
```

## Library API

- `Library.ItemImage.ItemIDToImageIndex(itemID As ItemID) As Integer` — maps an `ItemID` value to an index in the atlas.
- `Library.ItemImage.OpenItemAtlasStream() As IO.Stream` — returns a read-only `Stream` for the embedded PNG, or `Nothing` if not found.

## WPF usage (current UI project)

The WPF UI includes helpers in `Bio3SourcenextSaveEditor/ItemImages/ItemImage.vb` that perform the following:

1. Request the atlas stream via `Library.ItemImage.OpenItemAtlasStream()`.
2. Create a `BitmapImage` from that stream.
3. Crop individual item sprites using `Int32Rect` and `CroppedBitmap`.
4. Create `DrawingVisual` tiles that compose the item image plus ammo overlays.

### Example (WPF):

```vbnet
Dim s = Library.ItemImage.OpenItemAtlasStream()
Dim bmp As New BitmapImage()
bmp.BeginInit()
bmp.StreamSource = s
bmp.CacheOption = BitmapCacheOption.OnLoad
bmp.EndInit()
Dim sprite = New CroppedBitmap(bmp, New Int32Rect(x, y, w, h))
```

## Alternative UI frameworks

- In non-WPF UI frameworks, use the returned `Stream` to produce images appropriate for the platform (e.g., `System.Drawing.Bitmap` on Windows Forms or `SkiaSharp` bitmaps for cross-platform rendering).

## Resource name issues

- If the atlas stream is not found, check the assembly manifest resource names (e.g., via `Assembly.GetManifestResourceNames()`) to confirm the embedded resource name and update the library/project file if necessary.

