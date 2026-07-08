# copilot-ai-commit.nvim

Generate Neogit commit messages with GitHub Copilot.

## Why

I wanted AI-generated commit messages without pulling in a large AI plugin.

VS Code already ships this feature on top of GitHub Copilot: summarize the staged diff and turn it into a commit message. This plugin brings that narrow workflow to Neovim.

`copilot-ai-commit.nvim` keeps that bridge narrow:

- read the staged git diff
- reuse the local Copilot authentication database
- ask Copilot Chat for exactly one commit message
- write the message into Neogit's `COMMIT_EDITMSG` buffer
- expose a normal Lua API for custom mappings

## Requirements

- Neovim 0.10+
- Git
- Node.js with `node:sqlite` support
- [`zbirenbaum/copilot.lua`](https://github.com/zbirenbaum/copilot.lua)
- [`NeogitOrg/neogit`](https://github.com/NeogitOrg/neogit)

## Installation

With `vim.pack`:

```lua
vim.pack.add({
  { src = "https://github.com/so1ve/copilot-ai-commit.nvim" },
})
```

With `lazy.nvim`:

```lua
{
  "so1ve/copilot-ai-commit.nvim",
  dependencies = {
    "zbirenbaum/copilot.lua",
    "NeogitOrg/neogit",
  },
  opts = {},
}
```

For local development:

```lua
{
  dir = "C:/Workspace/copilot-ai-commit.nvim",
  name = "copilot-ai-commit.nvim",
}
```

## Usage

Configure the plugin after Copilot and Neogit are available:

```lua
require("copilot-ai-commit").setup()
```

Generate a message inside a Neogit commit editor:

```lua
vim.keymap.set("n", "<leader>ac", function()
  require("copilot-ai-commit").generate()
end, { desc = "AI commit message" })
```

Open Neogit's commit editor and generate the message as soon as it appears:

```lua
require("neogit").setup({
  mappings = {
    status = {
      ["C"] = function()
        require("copilot-ai-commit").commit_with_generated_message()
      end,
    },
  },
})
```

## Configuration

Default configuration:

```lua
require("copilot-ai-commit").setup({
  keymap = "<leader>ac",
})
```

Set `keymap = false` to skip the buffer-local `gitcommit` mapping and define your own mapping instead.

## API

### `setup(config?)`

Registers the `gitcommit` autocmd and optional buffer-local mapping for Neogit commit editors.

### `generate(bufnr?)`

Generates a commit message for the staged diff and writes it into `bufnr`, or the current buffer when omitted.

### `commit_with_generated_message()`

Opens Neogit's commit editor and generates a message once the `COMMIT_EDITMSG` buffer is ready.

## Notes

The plugin uses Copilot's local auth database and Copilot's bundled `keytar.node` binary. Run `:Copilot auth` first if Copilot is not already authenticated.

Only staged changes are summarized. If there is no staged diff, generation fails with `No staged changes to summarize`.

## 📝 License

[MIT](./LICENSE). Made with ❤️ by [Ray](https://github.com/so1ve)
