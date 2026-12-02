# CLAUDE.md

## Commands

- Format Lua: `stylua .` (check only: `stylua --check .`). stylua is not currently on PATH (Mason lists it but hasn't installed it), so follow the style by hand or install it first. Style from `.stylua.toml`: 2-space indent, 160 columns, single quotes, no call parentheses (`require 'foo'`).
- Smoke-test the config loads without errors: `nvim --headless +qa` (startup errors are printed).
- Sync plugins headlessly: `nvim --headless '+Lazy! sync' +qa`. `lazy-lock.json` is tracked and pins plugin versions; it changes whenever plugins are updated.
- Health: `:checkhealth`, `:checkhealth vim.lsp`, `:Lazy`, `:Mason`.

There are no tests. The `.github/` workflow only runs on the upstream kickstart repo.

## Architecture

- `init.lua` sets leader (space) and `have_nerd_font`, then requires `options`, `autocommands`, `keymaps`, `plugin-manager` (bootstraps lazy.nvim), and calls `require('lazy').setup{...}` with a list of plugin specs.
- `lua/plugin-configs.lua` is a module `M` where each plugin's lazy.nvim spec is returned by a function `M.<name>_config()`. To add or remove a plugin, add a function there **and** add/comment out the call in the `lazy.setup` list in `init.lua`. Disabled alternatives (e.g. other colorschemes, `ufo_config`) are kept as commented-out calls.
- `lua/kickstart/` and `lua/custom/plugins/` are leftovers from kickstart and are **not loaded** by `init.lua`.
- LSP (`M.nvim_lsp_config`): uses native `vim.lsp.config` / `vim.lsp.enable`, not mason-lspconfig handlers. A single `servers` list drives both Mason installation (`ensure_installed`) and `vim.lsp.enable`. Shared capabilities (cmp-augmented) go through `vim.lsp.config('*', ...)`; per-server overrides are `vim.lsp.config('<name>', {...})` blocks. Buffer-local LSP keymaps are set in an `LspAttach` autocmd and mostly use Telescope pickers on the 0.12 default `gr*` keys.
- Treesitter uses the nvim-treesitter **`main` branch** API: no `nvim-treesitter.configs`; parsers are installed via `require('nvim-treesitter').install(filetypes)` and highlighting is started by a `FileType` autocmd calling `vim.treesitter.start`. Add a language by adding it to the `filetypes` list.
- Folding is built-in treesitter folding configured in `lua/options.lua` (nvim-ufo was removed). `options.lua` also registers a custom `make-range!` directive because nvim-treesitter's version is incompatible with 0.12; the `after/queries/<lang>/folds.scm` files (`; extends`) rely on it to fold comment blocks.
- Formatting is conform.nvim (`formatters_by_ft`), linting is nvim-lint, completion is nvim-cmp + LuaSnip.

`docs/upgrade-based-on-0.12.md` is a review of Neovim 0.12 features against this config with planned/possible migrations; check it before modernizing something.
