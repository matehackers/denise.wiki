## Porque "Denise"?

Denise Ramires Machado foi bibliotecária. Frequentou o Matehackers algumas vezes e faleceu dia 09 de janeiro de 2020.

É um hábito na cena hacker underground brasileira homenagear pessoas que foram a óbito nomeando um servidor novo, muito embora isto nunca tinha acontecido no Matehackers.

Em algum momento de 2020 o [@iuriguilherme](https://github.com/iuriguilherme) botou no ar uma VPS da Vultr com a finalidade de hospedar alguns projetos durante a pandemia da COVID-19. O servidor foi batizado de "denise".

Alguns links sobre a Denise:

* [Lembrança no super grupo de telegram do matehackers](https://t.me/matehackerspoa/33142)  
* [Nota de pesar da ASSUFRGS](http://www.assufrgs.org.br/2020/01/09/nota-de-pesar-denise-ramires-machado/)  
* [Google Scholar](https://scholar.google.com/citations?user=z3StbEUAAAAJ&hl=pt_br)  
* [Escavador](https://www.escavador.com/sobre/4663252/denise-ramires-machado)  

---

## Informações

O servidor é uma VPS da [Vultr](https://vultr.com) localizado em um datacenter em Tóquio.  

### Endereços públicos

IPv4: **104.238.151.247**

IPv6: **2001:19f0:7002:ca2:5400:02ff:fecd:3273**

DNS reverso: **denise.matehackers.org**

### SSH Fingerprint

Quem quiser shell no servidor fala com o [@iuriguilherme](https://github.com/iuriguilherme) ([@desobedientecivil](https://t.me/desobedientecivil) no [grupo de telegram do matehackers](https://t.me/matehackerspoa)).

``` bash
iuri@denise:~$ for KEY in /etc/ssh/*.pub; do ssh-keygen -lf $KEY; ssh-keygen -lE md5 -f $KEY; done
256 SHA256:xK/39Ec52RZxf/dCKUQ6MOTsmtG0RhgAO8cfTvzpo4Q root@guest (ECDSA)
256 MD5:64:c0:50:84:6e:52:2b:40:7b:6f:b4:86:e9:83:25:d8 root@guest (ECDSA)
256 SHA256:Rtm3P5jSWglJL0ulgpvg8eTejYT4Fj4dithhv+UMrhE root@guest (ED25519)
256 MD5:d1:59:da:b7:63:81:3c:6d:ed:a5:ce:8d:37:b6:d3:ff root@guest (ED25519)
2048 SHA256:M/IbV78C7poyCfU80j0JWvFh5nbc1TBjcMVb5HHK0jE root@guest (RSA)
2048 MD5:f2:9d:a5:c4:8d:87:b5:60:e6:69:3a:7c:af:73:60:9f root@guest (RSA)
```

---

## Serviços

### Site

* Clearnet: <https://denise.matehackers.org/>
* Tor: <http://gytdkc5fei2ow5s7hdrppbin4rlogqzqhbabvvra2qb3flccuxsnrdqd.onion>
* IPFS: [/ipns/denise.matehackers.org](https://ipfs.io/ipns/QmWAPf1TQAQRwaGo3xqnRkRjGAqJi8oRBoGMHJP6FRumq7)

## Software

O sistema operacional é Debian 10 (buster).

`sudo apt install`

Em ordem alfabética:

* byobu
* certbot
* ffmpeg
* git
* ipfs
* nginx
* pipenv
* python2.7
* python3.7
* python3-pip
* rsync

---

## Configuração

``` bash
iuri@denise:~$ cat /etc/hosts
```

``` hosts
127.0.0.1    localhost
127.0.1.1    denise.matehackers.org denise

# The following lines are desirable for IPv6 capable hosts
::1          localhost ip6-localhost ip6-loopback
ff02::1      ip6-allnodes
ff02::2      ip6-allrouters

104.238.151.247 denise.matehackers.org  denise
2001:19f0:7002:ca2:5400:02ff:fecd:3273  denise.matehackers.org  denise
```

``` bash
iuri@denise:~$ cat .config/systemd/user/matebot-mate_obot.service
```
``` systemd
[Unit]
Description=MateBot daemon
After=network.target nss-lookup.target

[Service]
Type=simple
Environment="LC_ALL=C.UTF-8"
Environment="LANG=C.UTF-8"
ExecStart=/home/iuri/.local/bin/pipenv run python start.py telepot mate_obot
WorkingDirectory=/home/iuri/git/matehackers/tg-matebot/
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

---

### IPFS

Gateway IPFS disponível em <https://denise.matehackers.org/ipfs/>

IPNS para denise.matehackers.org é [/ipns/denise.matehackers.org](https://ipfs.io/ipns/denise.matehackers.org)

Atualmente no CIDv1 **bafybeiduhsvjotywptuavwbbzwu27zhhc73girdmj5onwtlftvubh72ewy** ou CIDv0 **QmWAPf1TQAQRwaGo3xqnRkRjGAqJi8oRBoGMHJP6FRumq7**  

#### Systemd

``` bash
iuri@denise:~$ cat .config/systemd/user/ipfs.service
```
``` systemd
[Unit]
Description=IPFS daemon
After=network.target

[Service]
ExecStart=/home/iuri/bin/ipfs daemon --migrate
Restart=on-failure

[Install]
WantedBy=default.target
```

#### IPNS

``` bash
iuri@denise:~$ cat ~/bin/ipfs-denise.bash
#!/bin/bash
## Atualiza /ipns/denise.matehackers.org

ipfs name publish /ipfs/$(ipfs add --recursive --dereference-args --quieter --pin --fscache --cid-version 1 /var/www/denise)
```

---

### Aufem

Clone do site [Autonomia Feminista Tecnologica](https://github.com/aufem)  

Disponível em <https://denise.matehackers.org/aufem>.  

---

### MatePad

[Etherpad Lite](https://etherpad.org)  

Disponível em <https://pad.matehackers.org/>  

Se algum plugin estiver desatualizado ou com falha de segurança, avise a gente que o problema será consertado mais rápido do que hackeando o nosso pad e me fazendo perder tempo consertando ;)  

#### Installed plugins

Name | Description | Version
--- | --- | ---
activepads | Gives the ability to list pads people are working on. | 0.0.1
adminpads3 | Etherpad plugin to list and delete pads in /admin. | 1.1.3
copy_paste_images | Copy and Paste images from clipboard to a pad | 0.0.21
hash_auth | Allow the use of hashed passwords in etherpad-lite. | 3.0.2
headings2 | Adds heading support to Etherpad Lite. Includes improved suppot for export, i18n etc. | 0.1.4
hide_referrer | Don't pass the referring URL to third parties. This handles the security/privacy issue where you don't want the third party service to know your pad URL. Improves Privacy. | 0.0.15
what_have_i_missed | What have I missed when I have been away from a pad? Diff view in a modal then additional functionality for reviewing changes | 0.0.8

---

Quem usar algum dos serviços e quiser contribuir financeiramente, acesse <https://matehackers.org/renda>  
