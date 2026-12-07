# Simulação de Ataques de Força Bruta com Kali Linux, Medusa e Metasploitable 2

## 1. Sobre o projeto

Este projeto consiste em uma exploração prática de técnicas de enumeração e auditoria de credenciais utilizando **Kali Linux**, **Medusa** e **Metasploitable 2**.

O objetivo é compreender como funcionam ataques de força bruta (*Brute Force*) e *Password Spraying*, identificar serviços vulneráveis e analisar possíveis medidas de proteção contra esse tipo de ameaça.

Os testes foram realizados em um ambiente de laboratório controlado, utilizando uma máquina virtual Metasploitable 2 como alvo.

## 2. Ferramentas utilizadas

- **Kali Linux:** distribuição Linux voltada para testes de segurança e auditorias.
- **Metasploitable 2:** máquina virtual intencionalmente vulnerável, desenvolvida para fins educacionais.
- **Nmap:** ferramenta de descoberta de hosts, varredura de portas e identificação de serviços.
- **Medusa:** ferramenta utilizada para testar combinações de usuários e senhas em diferentes serviços.
- **Enum4linux:** ferramenta de enumeração de informações de servidores SMB.
- **SMBClient:** cliente utilizado para interagir com compartilhamentos SMB.

## 3. Identificação do alvo e reconhecimento

Antes de iniciar os testes de autenticação, foi necessário verificar a conectividade com a máquina de destino e identificar os serviços disponíveis.

### 3.1 Teste de conectividade

```bash
ping -c 3 xxx.xxx.xx.xxx
```

**Explicação dos parâmetros:**

- `ping`: verifica a conectividade entre duas máquinas por meio de pacotes ICMP.
- `-c 3`: determina que serão enviados três pacotes.
- `xxx.xxx.xx.xxx`: endereço IP da máquina Metasploitable 2.

O objetivo é verificar se o host está acessível na rede.

### 3.2 Identificação de portas e serviços

```bash
nmap -sV -p 21,22,80,445,139 xxx.xxx.xx.xxx
```

**Explicação dos parâmetros:**

- `nmap`: ferramenta de varredura de rede.
- `-sV`: tenta identificar as versões dos serviços em execução.
- `-p`: especifica quais portas serão verificadas.
- `21`: serviço FTP.
- `22`: serviço SSH.
- `80`: serviço HTTP.
- `445`: serviço SMB.
- `139`: serviço NetBIOS/SMB.
- `xxx.xxx.xx.xxx`: endereço IP do alvo.

Essa etapa permite identificar quais serviços estão disponíveis e quais poderão ser utilizados durante os testes.

### 3.3 Teste de acesso FTP

```bash
ftp xxx.xxx.xx.xxx
```

O comando inicia uma tentativa de conexão com o serviço FTP do alvo.

Caso a conexão seja estabelecida, o sistema poderá solicitar usuário e senha.

Para encerrar a sessão:

```bash
quit
```

## 4. Simulação de ataque Brute Force no serviço FTP

O ataque de força bruta consiste em testar diferentes combinações de usuários e senhas até encontrar credenciais válidas.

Para isso, foram criados arquivos contendo possíveis usuários e senhas.

### 4.1 Criação da lista de usuários

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

**Explicação:**

- `echo`: exibe uma sequência de texto.
- `-e`: permite interpretar caracteres especiais, como `\n`.
- `\n`: representa uma quebra de linha.
- `>`: redireciona a saída para um arquivo, criando-o ou sobrescrevendo seu conteúdo.
- `users.txt`: arquivo que armazenará os possíveis nomes de usuários.

### 4.2 Criação da lista de senhas

```bash
echo -e "123456\npassword\nqwertyn\nmsfadmin" > pass.txt
```

O comando segue a mesma lógica anterior, mas cria um arquivo contendo possíveis senhas.

O arquivo `pass.txt` será utilizado como lista de senhas durante os testes.

### 4.3 Execução do Medusa

```bash
medusa -h xxx.xxx.xx.xxx -U users.txt -P pass.txt -M ftp -t 6
```

**Explicação dos parâmetros:**

- `medusa`: inicia a ferramenta de testes de autenticação.
- `-h`: informa o endereço IP do host de destino.
- `-U`: indica o arquivo contendo a lista de usuários.
- `-P`: indica o arquivo contendo a lista de senhas.
- `-M ftp`: seleciona o módulo responsável pelos testes no serviço FTP.
- `-t 6`: define seis threads para execução das tentativas.

**Resultado esperado:**

Caso alguma combinação de usuário e senha seja válida, o Medusa poderá apresentar uma mensagem indicando sucesso na autenticação.

A mensagem `SUCCESS` indica que uma combinação de credenciais foi identificada como válida pelo módulo.

## 5. Testes de autenticação em formulários Web

Além dos serviços de rede, também foram realizados testes em um formulário de autenticação Web.

Foi utilizado o DVWA (*Damn Vulnerable Web Application*), uma aplicação intencionalmente vulnerável, desenvolvida para estudos de segurança.

Endereço de acesso:

```text
http://xxx.xxx.xx.xxx/dvwa/login.php
```

### 5.1 Análise do formulário

Por meio das ferramentas de desenvolvedor do navegador, foi possível inspecionar as requisições realizadas durante a tentativa de login.

Na aba **Network**, especialmente na seção de requisições, foram observados os parâmetros enviados pelo formulário e a resposta retornada pela aplicação.

Essa análise permite identificar:

- Nome dos campos de usuário e senha.
- Método de envio das informações.
- Caminho utilizado para autenticação.
- Mensagem retornada em caso de falha.

### 5.2 Execução do Medusa no formulário Web

Para realizar os testes, foram utilizadas listas de usuários e senhas previamente criadas.

```bash
medusa -h xxx.xxx.xx.xxx -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM 'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

**Explicação dos parâmetros:**

- `-h`: endereço IP da aplicação.
- `-U`: arquivo com possíveis usuários.
- `-P`: arquivo com possíveis senhas.
- `-M http`: seleciona o módulo HTTP.
- `-m PAGE`: informa o caminho da página de autenticação.
- `-m FORM`: define os campos e parâmetros enviados no formulário.
- `^USER^`: marcador substituído pelo nome de usuário da lista.
- `^PASS^`: marcador substituído pela senha da lista.
- `-m FAIL`: define uma mensagem utilizada para identificar uma tentativa de autenticação malsucedida.
- `-t 6`: define seis threads para execução.

A mensagem de falha é utilizada como referência para diferenciar respostas negativas de possíveis autenticações bem-sucedidas.

**Observação:** os parâmetros de autenticação precisam corresponder à estrutura real do formulário. Alterações na aplicação, tokens CSRF ou mecanismos adicionais de proteção podem exigir configurações específicas.

## 6. Enumeração SMB e Password Spraying

Nesta etapa, foi realizada a enumeração do serviço SMB para identificar informações disponíveis no compartilhamento de rede.

A enumeração pode revelar informações como usuários, grupos, compartilhamentos e configurações do servidor.

### 6.1 Enumeração com Enum4linux

```bash
enum4linux -a xxx.xxx.xx.xxx | tee enum4_output.txt
```

**Explicação dos parâmetros:**

- `enum4linux`: ferramenta de enumeração de informações SMB.
- `-a`: executa um conjunto amplo de verificações de enumeração.
- `xxx.xxx.xx.xxx`: endereço IP do alvo.
- `|`: operador pipe, que encaminha a saída de um comando para outro.
- `tee`: exibe o resultado no terminal e simultaneamente grava as informações em um arquivo.
- `enum4_output.txt`: arquivo utilizado para armazenar os resultados.

### 6.2 Leitura dos resultados

```bash
less enum4_output.txt
```

O comando `less` permite visualizar o conteúdo do arquivo de maneira paginada, facilitando a análise dos resultados.

Entre as informações que podem ser encontradas estão:

- Nomes de usuários.
- Grupos existentes.
- Compartilhamentos disponíveis.
- Informações sobre o domínio ou grupo de trabalho.

### 6.3 Criação das listas de usuários e senhas

Com base nas informações obtidas durante a enumeração, foram preparadas listas de usuários e senhas para os testes seguintes.

O objetivo do *Password Spraying* é testar uma mesma senha, ou um conjunto reduzido de senhas, contra diferentes contas de usuário.

Diferentemente do Brute Force tradicional, que pode testar muitas senhas para uma única conta, essa técnica distribui as tentativas entre diferentes usuários.

### 6.4 Execução do Medusa no serviço SMB

```bash
medusa -h xxx.xxx.xx.xxx -U smb_users.txt -P senhas_spray.txt -M smbtn -t 2 -T 50
```

**Explicação dos parâmetros:**

- `-h`: endereço IP do host de destino.
- `-U`: arquivo contendo os nomes dos usuários.
- `-P`: arquivo contendo as senhas utilizadas nos testes.
- `-M smbtn`: seleciona o módulo SMB NT.
- `-t 2`: define duas threads por host.
- `-T 50`: define o limite de threads para execução.

**Resultado esperado:**

Quando uma combinação válida é identificada, o Medusa pode apresentar uma indicação de sucesso, como `ACCOUNT FOUND` ou `SUCCESS`, dependendo do módulo e da versão utilizada.

### 6.5 Verificação dos compartilhamentos SMB

Após identificar uma credencial válida, foi utilizado o SMBClient para verificar os compartilhamentos disponíveis.

```bash
smbclient -L //xxx.xxx.xx.xxx -U msfadmin
```

**Explicação dos parâmetros:**

- `smbclient`: ferramenta de linha de comando para acessar serviços SMB.
- `-L`: solicita a listagem dos compartilhamentos disponíveis no servidor.
- `//xxx.xxx.xx.xxx`: endereço do servidor SMB.
- `-U msfadmin`: informa o usuário utilizado na autenticação.

O sistema solicita a senha correspondente ao usuário informado.

Caso a autenticação seja aceita, serão apresentados os compartilhamentos disponibilizados pelo servidor para aquela conta.

## 7. Medidas de prevenção e proteção

Os testes demonstram a importância de implementar mecanismos de segurança para reduzir os riscos de ataques de força bruta e Password Spraying.

Entre as principais medidas de proteção estão:

**1. Autenticação multifator (MFA)**

Adicionar uma segunda etapa de autenticação, além da senha, dificulta o acesso indevido mesmo quando uma credencial é descoberta.

**2. Políticas de senhas fortes**

Utilizar senhas longas, únicas e difíceis de adivinhar, evitando combinações comuns e informações pessoais.

**3. Limitação de tentativas de autenticação**

Implementar mecanismos de bloqueio temporário, atrasos progressivos ou limitação de tentativas para reduzir a possibilidade de ataques automatizados.

**4. Monitoramento de logs**

Monitorar tentativas de autenticação malsucedidas, acessos suspeitos e padrões anormais de comportamento.

**5. Segmentação de rede**

Restringir a comunicação entre diferentes segmentos da rede, limitando o acesso aos serviços apenas aos dispositivos e usuários autorizados.

**6. Auditorias periódicas**

Realizar avaliações regulares de segurança para identificar vulnerabilidades, serviços expostos e configurações inadequadas.

**7. Desativação de serviços desnecessários**

Manter ativos somente os serviços realmente necessários, reduzindo a superfície de ataque.

## 8. Conclusão

A atividade permitiu explorar diferentes etapas de uma avaliação de segurança, desde o reconhecimento de serviços e enumeração de informações até a análise de mecanismos de autenticação.

A utilização do Kali Linux, Nmap, Medusa, Enum4linux e SMBClient proporcionou uma experiência prática sobre o funcionamento de técnicas de força bruta, Password Spraying e exploração de serviços de rede.

Além da execução dos testes, o laboratório reforçou a importância de políticas adequadas de autenticação, monitoramento contínuo e configuração segura dos serviços.

**Este projeto foi desenvolvido exclusivamente para fins educacionais, em ambiente virtual controlado, utilizando máquinas intencionalmente vulneráveis.**