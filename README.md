# file-genie

AI-powered CLI tool for intelligent file reorganization

## install

```
cargo install file-genie
```

## usage

```rust
// Organize downloads folder by file type
file-genie organize ~/Downloads

// Use AI to categorize files by content
file-genie organize ~/Documents --ai-categorize

// Preview changes without moving files
file-genie organize ~/Desktop --dry-run

// Custom organization rules
file-genie organize ~/Projects --config ~/.genie.toml
```

## license

MIT
