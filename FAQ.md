# FAQ

## Why is `Item` a `Structure` and not a class?
`Item` is explicitly a 4-byte value type to match the save file layout exactly. Using a struct minimizes allocations and simplifies conversion to/from bytes.

## Why do `Inventory` properties return new instances?
A: This keeps the `SaveGame` implementation simple and prevents exposing the internal byte buffer directly. Consumers must explicitly set modified `Inventory` instances back to persist changes.

## Can I use the library from a Console app or Linux?
A: Yes — the `Library` targets `netstandard2.0` and is UI-free. Image rendering is performed by the consuming UI.

## Where is the atlas image stored?
A: `Library/ItemImages/26073.png` is embedded in the `Library` assembly as an `EmbeddedResource`.
