# A0036 – Hyper-V Network Configuration

> **Author:** Rafael Binda  
> **Created:** 2026-11-28  
> **Version:** 1.0

---

## Descrição

Configuração de rede entre o notebook e a VM SRVSQLSERVER para validar a comunicação nos dois sentidos, acessar a VM por RDP e salvar o endereço IPv4 do adaptador virtual.

Este guia complementa [A0001 – Study Environment Setup](A0001-study-environment-setup.md). Os resultados foram observados no laboratório em 28/11/2026.

---

## Ambiente Utilizado

- Notebook Windows com Hyper-V e switch virtual externo
- VM SRVSQLSERVER com Windows Server 2025 Evaluation
- Rede cabeada de laboratório

---

## 1 - Configuração de referência

| Componente | Configuração |
|---|---|
| Host | NOTEBOOK |
| VM | srvsqlserver |
| Switch | cabeada (External, AllowManagementOS = True) |
| Placa física | Realtek PCIe FE Family Controller |
| IP físico do notebook | 192.168.0.110/24 |
| Gateway físico | 192.168.0.1 |
| IP virtual do notebook | 192.168.0.200/24, sem gateway |
| IP da VM | 192.168.0.117/24 |
| VLAN | Untagged |
| Perfil do adaptador virtual | Private |

---

## 2 - Notebook — diagnóstico inicial

Abra o Windows PowerShell **como administrador no notebook físico**, não dentro da VM. Execute um comando por vez.

```powershell
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, LinkSpeed
Get-VMNetworkAdapter -VMName * | Format-Table VMName,SwitchName,Status,MacAddress,IPAddresses -AutoSize
Get-NetIPConfiguration
Get-VMSwitch -Name "cabeada" | Format-List Name,SwitchType,AllowManagementOS,NetAdapterInterfaceDescription
Get-NetAdapter | Format-Table Name,ifIndex,InterfaceDescription,Status
```

No roteiro A0001, o switch é chamado REDEEXTERNA. Neste cenário, o nome é cabeada. Use os valores identificados no seu host.

Confirme que a VM está ligada ao switch externo `cabeada`, que o adaptador virtual está ativo e que o índice da interface virtual é 12. Se o índice mudar, substitua `12` nos comandos seguintes pelo índice correto. Confirme também que o endereço 192.168.0.200 está livre e fora da faixa DHCP ou reservado adequadamente no roteador.

---

## 3 - VM — verificar acesso à rede física

Dentro do Windows Server, no CMD:

```cmd
ping 192.168.0.1
```

Resultado observado: respostas do roteador em aproximadamente 1 ms.

---

## 4 - Notebook — atribuir IP temporário ao adaptador virtual

Execute somente se o IP ainda não estiver configurado. Registre a configuração atual da interface. Se ela estiver usando DHCP, New-NetIPAddress desativa o DHCP ao atribuir o IP manual. Esta foi a sequência que permitiu recuperar a comunicação com a VM.

```powershell
New-NetIPAddress -InterfaceIndex 12 -IPAddress 192.168.0.200 -PrefixLength 24 -PolicyStore ActiveStore
```

Verifique o estado do IP:

```powershell
Get-NetIPAddress -IPAddress 192.168.0.200
```

Aguarde o estado `Preferred` (inicialmente pode aparecer `Tentative`).

Teste a comunicação utilizando explicitamente o IP virtual como origem:

```cmd
ping -S 192.168.0.200 192.168.0.117
```

Resultado observado: respostas da VM com tempo inferior a 1 ms.

Teste o acesso remoto:

```cmd
mstsc /v:192.168.0.117
```

Resultado observado: conexão RDP estabelecida.

---

## 5 - Notebook — tornar o IP permanente

No PowerShell como administrador:

```powershell
netsh interface ipv4 set address name="vEthernet (cabeada)" source=static address=192.168.0.200 mask=255.255.255.0 gateway=none
```

Não configure gateway adicional nesse adaptador. Preserve o gateway da interface física.

Valide a configuração persistente:

```powershell
Get-NetIPAddress -InterfaceAlias "vEthernet (cabeada)" -AddressFamily IPv4 -PolicyStore PersistentStore
```

Resultado observado: IP `192.168.0.200`, prefixo `24`, origem `Manual`, `PolicyStore: PersistentStore`. O campo `AddressState` apareceu como `Invalid` nessa consulta; a validade operacional foi confirmada no ActiveStore:

```powershell
Get-NetIPAddress -IPAddress 192.168.0.200 -PolicyStore ActiveStore
```

Resultado observado: `AddressState: Preferred`.

---

## 6 - Notebook — permitir ping originado da VM

Crie a regra de firewall, se ela ainda não existir:

```powershell
New-NetFirewallRule -DisplayName "Hyper-V - Permitir Ping da VM" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -RemoteAddress 192.168.0.117 -LocalAddress 192.168.0.200 -Action Allow -Profile Any
```

A regra foi criada com sucesso. Ela restringe a permissão aos IPs indicados. A comunicação bidirecional só foi confirmada após a alteração do perfil de rede na etapa seguinte.

Verifique a rota e o perfil do adaptador virtual:

```powershell
Find-NetRoute -RemoteIPAddress 192.168.0.117
Get-NetConnectionProfile -InterfaceIndex 12
```

A rota observada utilizava `vEthernet (cabeada)`, com IP de origem `192.168.0.200`. O perfil inicialmente era `Public`.

Em uma rede doméstica confiável, altere o perfil para privado:

```powershell
Set-NetConnectionProfile -InterfaceIndex 12 -NetworkCategory Private
```

Essa alteração não desativa o firewall, mas pode habilitar outras regras existentes do perfil privado.

---

## 7 - VM — validar comunicação bidirecional

Dentro do Windows Server, no CMD:

```cmd
ping 192.168.0.200
```

Resultado observado: ping respondido após mudar o perfil do adaptador virtual para `Private`.

---

## 8 - Verificação futura

Após reiniciar o notebook, repita as verificações de IP ativo e persistente da seção 5, o ping e o RDP da seção 4 e o ping inverso da seção 7. A validação após reinicialização ainda não foi realizada na sessão original.

---

## Observações importantes

- Este documento registra, em ordem, os comandos relevantes bem-sucedidos e as alterações mantidas. Não inclui tentativas malsucedidas, diagnósticos de hipóteses descartadas ou alterações revertidas.
- A regra de firewall foi mantida, mas não foi isoladamente suficiente para resolver o ping inverso; não foi testado se ela continua necessária após a mudança de perfil.
- Não foi necessário alterar o firewall ou o IP da VM.
- A configuração funcional mantém dois adaptadores do host na mesma sub-rede, o que não é a topologia padrão de um switch externo Hyper-V compartilhado e pode causar ambiguidade de roteamento. Não migre o gateway nem desabilite a interface física sem um plano de recuperação.
- Se os IPs já estiverem configurados, não execute novamente os comandos de criação; valide primeiro a configuração existente.

---

## Conteúdo adicional

- [Criar e configurar um switch virtual no Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-switch-for-hyper-v-virtual-machines)
- [New-NetIPAddress](https://learn.microsoft.com/en-us/powershell/module/nettcpip/new-netipaddress?view=windowsserver2025-ps)
- [Get-NetIPAddress](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipaddress)
