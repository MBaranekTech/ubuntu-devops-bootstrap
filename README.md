# ubuntu-devops-bootstrap

One ZSH script to set up a full DevOps workstation on a fresh Ubuntu machine. Configures paths and completions for `~/.zshrc`.

## What Gets Installed

| Category | Tools |
|----------|-------|
| **Containers** | Docker, lazydocker |
| **Orchestration** | kubectl, Helm, k9s, Lens |
| **IaC** | Terraform, Terragrunt, Packer, Vault |
| **Cloud CLIs** | AWS CLI, gcloud, Azure CLI |
| **Config Management** | Ansible |
| **Security** | Trivy (vulnerability scanner), Hadolint (Dockerfile linter) |
| **Languages & Runtimes** | Node.js (via nvm), Python3 + pip, Go |
| **Data & Parsing** | jq, yq |
| **Virtualization** | QEMU |
| **System Utilities** | git, curl, wget, htop, tmux, vim, tree, net-tools, dnsutils |
| **Browsers** | Brave, Google Chrome |

## Usage

```zsh
git clone https://github.com/<your-username>/ubuntu-devops-bootstrap.git
cd ubuntu-devops-bootstrap
chmod +x install-dev-tools.zsh
./install-dev-tools.zsh
```

Log out and back in after install, then `source ~/.zshrc`.

## What It Does

1. Adds official APT repositories for each tool (signed with GPG keys)
2. Installs latest stable versions
3. Downloads binaries from GitHub releases where no APT repo exists (terragrunt, k9s, yq, hadolint, lazydocker)
4. Installs Node.js via nvm — configured to load from `~/.zshrc`
5. Adds Go path export to `~/.zshrc`
6. Prints all installed versions at the end for verification

## Requirements

- Ubuntu 22.04+ (amd64)
- ZSH installed (`sudo apt install zsh`)
- sudo access
- Internet connection

## Customization

Comment out any section you don't need — each tool block is independent and clearly labeled:

```zsh
# --- ansible ---
# echo ">>> Installing ansible"
# sudo apt-get install -y ansible
```

## License

MIT
