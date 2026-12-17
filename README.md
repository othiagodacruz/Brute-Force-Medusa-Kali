Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux
Projeto prático do bootcamp Santander Cibersegurança do Zero à Prática (DIO).
Simulação controlada de força bruta em laboratório isolado, com foco em entender o ataque e como mitigá-lo.
Ambiente de laboratório
VirtualBox com duas máquinas virtuais em rede interna isolada (sem internet e sem acesso à rede doméstica):
Kali Linux — máquina atacante, com a ferramenta Medusa.
Metasploitable 2 — máquina alvo, propositalmente vulnerável, feita para treino.
IP do alvo no laboratório: PREENCHER
Cenários executados
1. Password spraying em SMB
Enumerar usuários e testar senhas comuns contra o serviço SMB do alvo com o Medusa,
validando o acesso obtido com o smbclient.
Wordlists utilizadas: wordlists/usuarios.txt e wordlists/senhas.txt.
Comando executado:
PREENCHER com o comando real utilizado
Resultado: PREENCHER (usuário/senha encontrados e validação do acesso).
!Ataque SMB com Medusa
!Validação com smbclient
2. Força bruta em FTP
PREENCHER se executar: comando, resultado e evidência.
3. Formulário web (DVWA)
PREENCHER se executar: comando, resultado e evidência.
O que aprendi
PREENCHER com as reflexões do estudo: como o brute force funciona, por que senhas fracas e reutilizadas caem rápido e o papel das wordlists.
Mitigação e prevenção
Senhas longas e únicas, com gerenciador de senhas.
Autenticação multifator (MFA) sempre que possível.
Bloqueio/limitação de tentativas e atraso progressivo após falhas.
Desativar serviços desnecessários e manter sistemas atualizados.
Monitorar logs de autenticação e alertar sobre tentativas repetidas.
Nunca expor serviços como SMB e FTP diretamente à internet.
Aviso
Todos os testes foram feitos em ambiente de laboratório isolado, contra uma máquina
propositalmente vulnerável criada para treino. Nenhum sistema real foi alvo.