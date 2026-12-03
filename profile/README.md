# LynxOffice

**An AI-ready office suite for Mac and Windows.** Powered by KDAN.

LynxOffice is a native office suite for creating, opening, editing, and saving Word, Excel, and PowerPoint files in their original formats. You can also work with Markdown and images and view PDFs. On Mac, you can annotate, redact, and sign PDFs.

LynxOffice includes on-device AI tools and never uploads your documents. You can get started without an account and choose where to save your files. Learn more at [lynxoffice.com](https://lynxoffice.com/).

## Connect your own AI assistant and automate document work

| Repository | What it is | Install |
|---|---|---|
| [lynxoffice-mcp-mac](https://github.com/LynxOffice/lynxoffice-mcp-mac) | An MCP server that lets Claude, Codex, or another compatible MCP client work with local documents on your Mac. [Setup guide](https://lynxoffice.com/mcp/#install) | `brew install lynxoffice/tap/lynxoffice-mcp` |
| [lynxoffice-cli-mac](https://github.com/LynxOffice/lynxoffice-cli-mac) | The `lynxoffice` command-line tool automates document tasks from Terminal or scripts on your Mac. [Command reference](https://lynxoffice.com/cli/#commands) | `brew install lynxoffice/tap/lynxoffice` |
| [homebrew-tap](https://github.com/LynxOffice/homebrew-tap) | The Homebrew formulae for both | |

The LynxOffice app supports macOS 13 or later. On Mac, the MCP server and command-line tool require macOS 14 or later on Apple silicon or Intel.

Connecting an AI assistant is optional. If you share document content with a cloud-based assistant through MCP or Hand off, that content is subject to the assistant’s data handling policies. The Mac tools process files locally. The Mac MCP server sends anonymous usage counts by default. These counts exclude file names, paths, and contents and can be [turned off](https://lynxoffice.com/privacy-policy/).

## Links

[Mac App Store](https://apps.apple.com/app/id6816326304?pt=264933&ct=github-org) · [Microsoft Store](https://apps.microsoft.com/detail/9NZZJKZHMR19?cid=github-org) · [Website](https://lynxoffice.com) · [Support](https://lynxoffice.com/support/)

---

© 2009–2026 Kdan Mobile Software Ltd. All Rights Reserved.
