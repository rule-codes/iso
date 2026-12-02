# iso

Use this package when you write a Swift package for an ISO standard and need the shared `ISO` namespace to put it in. The `ISO` product declares one empty enum, `ISO`, and nothing else. Each standard's package extends it with that standard's number, as iso-8601 and iso-18004 do, so code from different ISO packages meets under one name.

## Laws

- `ISO` is an enum with no cases and no members. It cannot be made into a value; it only names a place for other packages' types.
- The package has no dependencies.
