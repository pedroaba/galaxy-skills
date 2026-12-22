# Releases do Órbita

- A versão está no `Cargo.toml`. Ao alterá-la, mantenha a entrada do `Cargo.lock` correspondente. A tag `vX.Y.Z` deve coincidir com a versão do manifest.
- Escreva mensagens de commit em inglês. Use português brasileiro nas notas de release e atualizações.
- Consulte `AGENT.md`, `.github/workflows/linux.yml`, `scripts/bundle-linux.sh`, `packaging/orbita.desktop` e `docs/linux-port.md`.
- O workflow Linux executa no Ubuntu 24.04, roda `cargo test --locked --bin orbita`, compila com `cargo build --locked --release`, gera o DEB e envia o artefato. Pushes de branch também executam testes de regressão no macOS. Utilize o GitHub Actions para testes Linux.
- O workflow de tags verifica a versão do Cargo, obtém o artefato Linux e cria a release usando a anotação da tag. Acompanhe a execução da tag até a publicação e verifique o arquivo.
- O nome esperado é `orbita_<versão>_amd64.deb`. Confira a arquitetura real. Instalação no Ubuntu: `sudo apt install ./orbita_<versão>_amd64.deb`.
- O client ID público do OneDrive pode ser fornecido por variável do repositório no Actions. Preserve credenciais e tokens. Confira a configuração antes de declarar a integração disponível.
- GNOME e KDE em X11 e Wayland são os ambientes-alvo. Comunique nas notas quais verificações manuais foram realizadas e quais continuam pendentes.
- Durante o porte, descreva as funcionalidades efetivamente disponíveis do DriX, ClipX e Spix e as integrações restantes.
