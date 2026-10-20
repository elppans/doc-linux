# TailScale e acesso SSH

- Fonte: https://tailscale.com/download
___

A forma mais fácil de instalar e ativar é com estes 3 comandos:
```
curl -fsSL https://tailscale.com/install.sh | sh
```
```
sudo tailscale up
```
```
sudo tailscale set --ssh
```
Ao instalar e ativar, vai aparecer um link para "convite". Basta ir em um navegador e logar com este link.

---

## TailScale. Dar acesso SSH a outra conta

1. Mover o PDV para a outra conta (logout e novo login)

```
tailscale logout
tailscale up --ssh
```

O tailscale up mostra um link de autenticação. Abra o link num navegador, entre com a outra conta e aprove.
___

2. Ter as duas contas na máquina e alternar

O Tailscale suporta vários perfis no mesmo dispositivo:

```
tailscale login          # adiciona a segunda conta sem remover a primeira
tailscale switch --list  # lista os perfis
tailscale switch <conta> # troca entre eles
```

Só um perfil fica ativo por vez. O PDV só é alcançável pela tailnet do perfil ativo.
___
3. Manter a conta atual e só dar acesso à outra

Se a ideia é que outra pessoa ou conta acesse o PDV, nem precisa trocar:
Compartilhar a máquina: no painel (Machines > ... > Share), gere um convite para o outro e-mail. Ele acessa só essa máquina, de dentro da tailnet dele.
Convidar o usuário para a tailnet: em Users > Invite users. Depois ajuste a ACL se quiser limitar o que ele enxerga.
Esta opção costuma ser a mais segura, porque você não mexe na configuração do PDV e não corre o risco de perder o acesso remoto.
___

4. Gerar um link de convite de login via Terminal

Pelo terminal, o equivalente a gerar link de login via Web é rodar o comando de login na própria máquina. Ele imprime uma URL que você abre em qualquer navegador (até no celular) para autenticar com a outra conta.
E com este esquema você pode , adicionar outra conta sem tirar a atual, se já estiver com alguma conta logada.

```
tailscale login --ssh
```

Aparece algo como:

```
To authenticate, visit: 
https://login.tailscale.com/a/xxxxxxxx. 
```

Abra o link, entre com a conta nova e aprove. Em seguida faça:

```
tailscale switch --list      # mostra os perfis (contas) salvos
tailscale switch <conta>     # alterna entre eles
tailscale status             # confirma o IP e a conta ativa
```

Se quiser trocar de vez para a outra conta, faça:

```
tailscale logout
tailscale up --ssh
```

---

## Mais alguns comandos para anotar

- Conecta ao Tailscale e aceita o DNS da tailnet (MagicDNS). 

```
sudo tailscale up --accept-dns=true
```

- Igual ao anterior, mas também liga o Tailscale SSH (`--ssh`). Deixa a máquina aceitar `tailscale ssh`. 

```
sudo tailscale up --accept-dns --ssh
```

- Permite que seu usuário comum rode os comandos `tailscale` sem `sudo`. Útil em máquinas onde você não entra como root.

```
sudo tailscale set --operator=$USER
```

- Mostra só o IPv4 da máquina na tailnet (100.x.x.x). 

```
tailscale ip -4
```

- Lista as máquinas da tailnet, quais estão online e a conta ativa.

```
tailscale status
```

>**Cuidado com o `tailscale up`:** se a máquina já tem flags configuradas, rodar `up` com só algumas delas pode dar erro pedindo para repetir todas as flags. Para mudar uma única opção sem mexer nas outras, prefira o `tailscale set`, por exemplo `tailscale set --ssh` ou `tailscale set --accept-dns=false`.

