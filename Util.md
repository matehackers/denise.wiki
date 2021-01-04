Utilidade pública

---

## Github

Renomeando o branch master para main (depois do primeiro commit)  

```sh
git checkout -b main master     # crie e mude para o branch main
git push -u origin main         # envie o branch main para o repositório remoto
git branch -d master            # delete o repositório local master
```

Vá para a interface web. Configurações do repositório (repository settings), branches. Selecione "main" como o novo branch padrão (default).  

[[img/screenshot.126.jpg]]  

[[img/screenshot.127.jpg]]  

```sh
git push --delete origin master   # delete branch master remoto
git remote prune origin           # delete o rastreamento desse branch
```

---

## Systemd

Colocar os arquivos de serviço em `~/.config/systemd/user/*.service`  

```bash
$ systemctl --user daemon-reload
$ systemctl --user enable ipfs.service
$ systemctl --user start ipfs.service
```

---

## Bash

### Rsync

```bash
$ rsync -avvhSP origem/ destino/
```

### Tar

Extrair aqui e agora:  

```bash
$ tar -xvf arquivo.tar
```

Arquivo novo, compressão máxima com timestamp no nome do arquivo:  

```bash
$ XZ_OPT=-e9 ionice -c 2 -n 7 nice -n 19 tar -casSvpnf -C /destino/ arquivo_$(date +%s).tar.xz diretorio
```

Procurar uma ideia melhor sobre como usar tar:  

```bash
$ man tar
```

## NodeJS

Para instalar NodeJS (e NPM) no Linux Debian-like: https://github.com/nodesource/distributions/blob/master/README.md