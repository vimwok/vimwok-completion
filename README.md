# vimwok-completion

Completion for attached language servers, paths and the current buffer.

```lua
require("nvim_completion").setup()
```

Requires vimwok-editor-core, nvim-cmp, cmp-nvim-lsp, cmp-buffer and cmp-path. The provider uses the native snippet engine.

<!-- package-keys -->
## Developer profile shortcuts

`<leader>` is Space.

#### Completion / snippets (Insert / Select)

| Key | Mode | Action |
| --- | --- | --- |
| `<C-Space>` | i | Request completion suggestions |
| `<C-n> / <Down>` | i | Next completion suggestion |
| `<C-p> / <Up>` | i | Previous completion suggestion |
| `<Tab>` | i/s | Accept current / first suggestion, otherwise next snippet placeholder |
| `<S-Tab>` | i/s | Previous snippet placeholder |
| `<CR>` | i/s | Accept an explicitly selected suggestion, otherwise newline |
| `<C-y>` | i | Accept an explicitly selected completion suggestion |
| `<C-e>` | i | Close the completion menu |
| `<C-b> / <C-f>` | i | Scroll completion documentation up / down |
<!-- /package-keys -->
