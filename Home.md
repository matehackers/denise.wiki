## Porque "Denise"?

Denise Ramires Machado foi bibliotecária. Frequentou o Matehackers algumas vezes e faleceu dia 09 de janeiro de 2020.

É um hábito na cena hacker underground brasileira homenagear pessoas que foram a óbito nomeando um servidor novo, muito embora isto nunca tinha acontecido no Matehackers.

Em algum momento de 2020 o [@iuriguilherme](https://github.com/iuriguilherme) botou no ar uma VPS da Vultr com a finalidade de hospedar alguns projetos durante a pandemia da COVID-19. O servidor foi batizado de "denise".

Alguns links sobre a Denise:

* [Lembrança no super grupo de telegram do matehackers](https://t.me/matehackerspoa/33142)  
* [Nota de pesar da ASSUFRGS](http://www.assufrgs.org.br/2020/01/09/nota-de-pesar-denise-ramires-machado/)  
* [Google Scholar](https://scholar.google.com/citations?user=z3StbEUAAAAJ&hl=pt_br)  
* [Escavador](https://www.escavador.com/sobre/4663252/denise-ramires-machado)  

## SSH Fingerprint

Quem quiser shell no servidor fala com o [@iuriguilherme](https://github.com/iuriguilherme) ([@desobedientecivil](https://t.me/desobedientecivil) no [grupo de telegram do matehackers](https://t.me/matehackerspoa)).

```bash
iuri@denise:~$ for KEY in /etc/ssh/*.pub; do ssh-keygen -lf $KEY; ssh-keygen -lE md5 -f $KEY; done
256 SHA256:xK/39Ec52RZxf/dCKUQ6MOTsmtG0RhgAO8cfTvzpo4Q root@guest (ECDSA)
256 MD5:64:c0:50:84:6e:52:2b:40:7b:6f:b4:86:e9:83:25:d8 root@guest (ECDSA)
256 SHA256:Rtm3P5jSWglJL0ulgpvg8eTejYT4Fj4dithhv+UMrhE root@guest (ED25519)
256 MD5:d1:59:da:b7:63:81:3c:6d:ed:a5:ce:8d:37:b6:d3:ff root@guest (ED25519)
2048 SHA256:M/IbV78C7poyCfU80j0JWvFh5nbc1TBjcMVb5HHK0jE root@guest (RSA)
2048 MD5:f2:9d:a5:c4:8d:87:b5:60:e6:69:3a:7c:af:73:60:9f root@guest (RSA)
```
