# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático do bootcamp Santander Cibersegurança do Zero à Prática (DIO).
Simulação controlada de força bruta em laboratório isolado, com foco em entender o ataque e como mitigá-lo.

## Status do projeto

- [x] Repositório criado
- [x] Kali Linux instalado no VirtualBox (imagem pronta oficial)
- [x] Metasploitable 2 configurado no VirtualBox a partir do disco `.vmdk` oficial
- [x] Rede host-only isolada configurada nas duas VMs
- [x] Conectividade validada com `ping` da Kali para o alvo
- [ ] Wordlists criadas na Kali
- [ ] Ataque SMB com Medusa executado
- [ ] Acesso validado com smbclient
- [ ] Evidências (prints) adicionadas em `images/`
- [ ] Entrega do link do repositório na DIO

## Ambiente de laboratório

- VirtualBox com duas máquinas virtuais em rede **host-only** isolada (sem internet e sem acesso à rede doméstica):
  - **Kali Linux** — máquina atacante, com a ferramenta Medusa.
  - **Metasploitable 2** — máquina alvo, propositalmente vulnerável, feita para treino.
- IP do alvo no laboratório: `192.168.56.101`
- Validação de conectividade: `ping 192.168.56.101` a partir da Kali, com respostas abaixo de 1 ms.

## Cenários

### 1. Password spraying em SMB

Enumerar usuários e testar senhas comuns contra o serviço SMB do alvo com o Medusa,
validando o acesso obtido com o smbclient.

Wordlists planejadas: `wordlists/usuarios.txt` e `wordlists/senhas.txt`.

Comando planejado:

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M smbnt
```

Resultado: pendente de execução.

### 2. Força bruta em FTP

Pendente de execução, se o tempo permitir.

### 3. Formulário web (DVWA)

Pendente de execução, se o tempo permitir.

## O que aprendi

Em construção durante a execução do laboratório: como o brute force funciona, por que
senhas fracas e reutilizadas caem rápido e o papel das wordlists.

## Mitigação e prevenção

- Senhas longas e únicas, com gerenciador de senhas.
- Autenticação multifator (MFA) sempre que possível.
- Bloqueio/limitação de tentativas e atraso progressivo após falhas.
- Desativar serviços desnecessários e manter sistemas atualizados.
- Monitorar logs de autenticação e alertar sobre tentativas repetidas.
- Nunca expor serviços como SMB e FTP diretamente à internet.

## Aviso

Todos os testes são feitos em ambiente de laboratório isolado, contra uma máquina
propositalmente vulnerável criada para treino. Nenhum sistema real é alvo.
