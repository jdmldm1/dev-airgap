# Third-Party Notices

Dev-Box's own files (Dockerfile, chart, scripts and configuration) are licensed under the
[MIT License](LICENSE). The container image it builds contains the unmodified third-party software
below, each under its own license. This file does not change the license of Dev-Box's own files;
follow the links for the exact terms.

## In the image

| Component | License | Source |
|---|---|---|
| [Azure Linux 3.0](https://github.com/microsoft/azurelinux) base image and its packages (`git`, `gcc`, `make`, `curl`, `tcpdump`, `openssh-clients`, `vim-minimal`, `sudo` and others) | MIT for Azure Linux; each package under its own license, including GPL and LGPL | <https://github.com/microsoft/azurelinux> |
| [code-server](https://github.com/coder/code-server) | MIT | <https://github.com/coder/code-server/blob/main/LICENSE> |
| [Go](https://go.dev) | BSD-3-Clause | <https://go.dev/LICENSE> |
| [gopls](https://github.com/golang/tools/tree/master/gopls), [goimports](https://pkg.go.dev/golang.org/x/tools/cmd/goimports) | BSD-3-Clause | <https://github.com/golang/tools> |
| [Delve](https://github.com/go-delve/delve) | MIT | <https://github.com/go-delve/delve/blob/master/LICENSE> |
| [Staticcheck](https://github.com/dominikh/go-tools) | MIT | <https://github.com/dominikh/go-tools/blob/master/LICENSE> |
| [gofumpt](https://github.com/mvdan/gofumpt) | BSD-3-Clause | <https://github.com/mvdan/gofumpt/blob/master/LICENSE> |
| [Zarf](https://github.com/zarf-dev/zarf) | Apache-2.0 | <https://github.com/zarf-dev/zarf/blob/main/LICENSE> |
| [Go extension](https://github.com/golang/vscode-go) (`golang.Go`, from Open VSX) | MIT | <https://github.com/golang/vscode-go/blob/master/LICENSE> |
| [.NET SDK](https://github.com/dotnet/sdk) (`full` variant) | MIT | <https://github.com/dotnet/sdk/blob/main/LICENSE.TXT> |
| [csharp-ls](https://github.com/razzmatazz/csharp-language-server) (`full` variant) | MIT | <https://github.com/razzmatazz/csharp-language-server/blob/master/LICENSE> |
| [C# extension](https://github.com/muhammad-sammy/free-vscode-csharp) (`muhammad-sammy.csharp`, from Open VSX; `full` variant) | MIT | <https://github.com/muhammad-sammy/free-vscode-csharp/blob/master/LICENSE.txt> |

The GitHub Copilot components that ship inside code-server are deleted during the build.

## Source for GPL and LGPL packages

The Azure Linux packages are installed unmodified from Microsoft's repositories. Their source is
available from the [Azure Linux](https://github.com/microsoft/azurelinux) project.
