# res — developer guide

Status: draft. Generated for org-wide developer automation; review before turning this into a PR.

## Purpose

Lightweight application resource registry (thread-safe); the root `res` package appends entries without dedup; `unique` replaces `TagReplaceable` entries under the one-entry-per-type policy.

## Core types

| Entity | Role |
| --- | --- |
| `res.Registry` | interface: `Add`, `AddWithTags`, `WalkEntries`, `GetByType`, `GetOneByType`, `Transform`, `Remove` |
| `res.Entry` | handle on a stored resource: `Type()`, `Value()`, `Has(Tag)`, `Regular()/Replaceable()/Fixed()` |
| `Tag` | `TagRegular` (default), `TagReplaceable` (can be replaced), `TagFixed` (protected, no replacement) |
| `unique.Registry` | concrete struct wrapping `res.Registry` with one-entry-per-type enforcement |
| `unique.New()` / `unique.Global()` | factory for local or global registry instance |
| `unique.Merge(dst, src)` | merge entries from `src` into `dst` |
| `unique.MustAddFixed` / `MustAddReplaceable` | panics on error; convenience for composition root |
| `res.TransformFunc` | `func(any) any`; applied in sequence via `Transform` |
| `restest` | test helpers: `Registry()`, `With(values...)`, `WithTagged(v, tags...)`, `ResetGlobal()` |

## Usage

Create a local registry:

```go
reg := unique.New()
reg.Add(&App{})
```

Use the global registry:

```go
unique.Global().Add(&Config{})
```

Register with tags:

```go
unique.MustAddFixed(&Runner{})
unique.MustAddReplaceable(&DefaultApp{})
reg.AddWithCustomTag(&Service{}, "ecfg", "timeout")
```

Walk entries (stop iteration by returning `false`):

```go
reg.WalkEntries(func(e res.Entry) bool {
    fmt.Println(e.Type(), e.Value())
    return true
})
```

Get a single resource by type:

```go
val, err := reg.GetOneByType(reflect.TypeOf(&Config{}))
```

Merge registries:

```go
unique.Merge(globalRegistry, localRegistry)
```

Transform all entries:

```go
reg.Transform(func(v any) any {
    // modify resource
    return v
})
```

## Rules

1. The composition root uses `unique.Registry` created via `unique.New()` or `unique.Global()`; `res.Global()`/`res.AddToGlobalWithTags` are legacy APIs kept for compatibility.
2. In `unique.Registry`: `TagFixed` is protected, `TagReplaceable` is replaced on re-add, `TagRegular` permits one entry per type (`ErrRegularExists` on duplicates).
3. Entries are walked in registration order; `WalkEntries` can be interrupted by returning `false`.
4. `AddWithCustomTag` supports non-empty key, non-nil value metadata for `ecfg`-style segments.
5. `AddWithTags` requires at least one tag; calling it with zero tags returns an error.

## Integration

Pipeline position: `fill → ecfg.LoadEnv → materialize → unique.Merge → Transform → sdi.Resolve`.
`sdi` reads resources through `WalkEntries(func(res.Entry) bool)` — a narrow read-only interface.
`use` packages (`app/use`, `runner/use`, `gate`) register defaults at startup via `unique.MustAddFixed` / `unique.MustAddReplaceable`.
The module has zero external dependencies (stdlib only).
