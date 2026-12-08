# 🕵️ TryHackMe — MD2PDF (Writeup)

> Sala sobre **SSRF (Server-Side Request Forgery)** em um conversor de Markdown para PDF.

![Plataforma](https://img.shields.io/badge/Plataforma-TryHackMe-212C42?logo=tryhackme)
![Categoria](https://img.shields.io/badge/Categoria-Web-blue)
![Vulnerabilidade](https://img.shields.io/badge/Vuln-SSRF-red)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADda-brightgreen)

---

## 📌 Resumo

A aplicação **MD2PDF** converte texto Markdown em PDF. O problema é que o conversor também **interpreta HTML** e o renderiza no servidor. Isso permite injetar uma tag `<iframe>` apontando para um recurso interno (`localhost:5000/admin`), que só aceita requisições vindas da própria máquina. Como quem faz a requisição é o servidor, o filtro é contornado e o conteúdo protegido aparece dentro do PDF gerado.

| Item | Detalhe |
|---|---|
| Vulnerabilidade | Server-Side Request Forgery (SSRF) |
| Ferramentas | `nmap`, `gobuster`, navegador |
| Ponto de entrada | Campo de texto do conversor MD → PDF |
| Impacto | Acesso a página administrativa restrita ao localhost |

---

## 🧭 Metodologia

1. Reconhecimento (nmap)
2. Enumeração de diretórios (gobuster)
3. Análise do comportamento da aplicação
4. Exploração (SSRF via `<iframe>`)

---

## 1️⃣ Reconhecimento

Comecei com um scan de portas e versões:

```bash
nmap -sV <IP_ALVO>
```

![Resultado do nmap](images/02-nmap.png)

**Portas abertas:**

| Porta | Estado | Observação |
|---|---|---|
| 22/tcp | open | SSH (OpenSSH 8.2p1, Ubuntu) |
| 80/tcp | open | Aplicação web (MD2PDF) |
| 5000/tcp | open | Serviço web interno da aplicação |

> 💡 O nmap classificou as portas 80 e 5000 como `rtsp`/`sip` e pediu o envio de fingerprints. Isso acontece quando ele não reconhece bem o serviço. O conteúdo da resposta (HTML) mostra que se trata de um servidor web comum, então vale sempre confirmar acessando no navegador.

---

## 2️⃣ Enumeração

Ao acessar o IP no navegador, encontrei o conversor de Markdown para PDF:

![Site MD2PDF](images/01-site-md2pdf.png)

Em seguida, rodei o **gobuster** para descobrir diretórios escondidos:

```bash
gobuster dir -u http://<IP_ALVO> -w /usr/share/wordlists/dirb/common.txt
```

> ⚠️ Ajuste o comando e a wordlist para o que você realmente usou.

O gobuster encontrou a rota **`/admin`**. Ao acessá-la diretamente:

![Admin bloqueado](images/03-admin-forbidden.png)

A mensagem diz que a página **só pode ser vista internamente (localhost:5000)**. Ou seja, o servidor checa a origem da requisição e só libera quem vem da própria máquina.

---

## 3️⃣ Identificando a falha

O conversor aceita **propriedades e tags HTML** dentro do Markdown e as processa no servidor durante a geração do PDF.

Isso significa que, se eu conseguir fazer o servidor carregar uma URL, a requisição **parte do próprio servidor (localhost)**, e não da minha máquina. Exatamente o que a página `/admin` exige.

---

## 4️⃣ Exploração

Payload inserido no campo de texto:

```html
<iframe src="http://localhost:5000/admin"></iframe>
```

![Payload no campo de texto](images/04-payload-iframe.png)

**O que acontece:**

1. O servidor recebe o texto e começa a gerar o PDF.
2. Ao processar o `<iframe>`, ele mesmo faz a requisição para `http://localhost:5000/admin`.
3. Como a requisição vem de `localhost`, o acesso é permitido.
4. O conteúdo da página `/admin` é renderizado dentro do PDF, revelando a **flag**.

### 🏁 Resultado

O PDF gerado trouxe o conteúdo da página administrativa com a flag (parcialmente censurada, por respeito às regras da plataforma):

![Flag censurada](images/05-flag-censurada.png)

---

## 🧠 Por que isso funciona (SSRF)

Em um **SSRF**, o atacante faz o **servidor** realizar requisições em seu nome. Como o servidor está dentro da rede e é considerado confiável, ele consegue acessar recursos que o atacante não alcançaria diretamente.

Aqui, a "proteção" da rota `/admin` era apenas verificar se a requisição vinha de `localhost`, o que o SSRF contorna por completo.

---

## 🌐 Outros exemplos de SSRF

O cenário do MD2PDF é só um dos jeitos de provocar um SSRF. Em geral, **qualquer funcionalidade em que o servidor busca uma URL fornecida pelo usuário** é candidata.

### Onde costuma aparecer

| Funcionalidade | Como vira SSRF |
|---|---|
| **Geradores de PDF/imagem** (como o MD2PDF) | O HTML enviado é renderizado no servidor e carrega recursos internos |
| **Importar de uma URL** | Campo "importar imagem/arquivo por link" busca qualquer endereço informado |
| **Upload de avatar por URL** | O servidor baixa a "imagem" de um endereço interno |
| **Webhooks** | O servidor envia requisições para a URL cadastrada pelo usuário |
| **Prévia de links** (estilo cartão de link em chats) | O servidor acessa o link para extrair título e imagem |
| **Proxies e conversores de documentos** | Buscam recursos externos referenciados no arquivo |
| **Parsers XML (XXE)** | Entidades externas podem apontar para URLs internas |

### O que um atacante tenta alcançar

- **Painéis administrativos restritos ao localhost**, como neste laboratório.
- **Metadados de nuvem**: provedores como AWS, Azure e GCP expõem um endereço interno (por exemplo `169.254.169.254`) que pode revelar credenciais temporárias da máquina.
- **Serviços internos sem autenticação**: bancos de dados, caches, painéis de monitoramento e APIs que só existem na rede interna.
- **Arquivos locais**, quando o servidor aceita esquemas como `file://`.
- **Mapeamento da rede interna**: variar IPs e portas e observar as respostas (tempo, erro, tamanho) mostra o que existe lá dentro.

### Tipos de SSRF

- **SSRF básico (com resposta):** o conteúdo da requisição volta para o atacante, como aqui, onde o resultado apareceu no PDF.
- **SSRF cego (blind):** o servidor faz a requisição, mas a resposta não é exibida. A detecção é feita por efeitos colaterais, como um servidor externo recebendo o acesso.

### Caso real

Em 2019, o vazamento de dados da **Capital One** envolveu um SSRF que permitiu acessar o serviço de metadados da AWS e obter credenciais. É um exemplo clássico de como uma falha "pequena" no servidor pode abrir a infraestrutura inteira.

### Filtros comuns e por que falham

Muitas aplicações tentam bloquear `localhost` e `127.0.0.1` com listas negras, mas há várias representações do mesmo endereço (outras notações de IP, DNS apontando para o IP interno, redirecionamentos). Por isso, **lista negra costuma ser insuficiente**: a defesa precisa validar o destino final da requisição.

---

## 🛡️ Como corrigir

- **Sanitizar o HTML** antes de converter, removendo tags como `<iframe>`, `<script>`, `<object>`, `<embed>` e `<link>`.
- **Desativar o acesso a URLs/arquivos** no motor de renderização do PDF, ou isolar o conversor em um ambiente sem acesso à rede interna.
- **Não confiar apenas na origem (`localhost`)** para proteger rotas sensíveis: exigir autenticação real.
- Usar **allowlist** de domínios e esquemas (somente `https`, por exemplo) quando o servidor precisar buscar recursos externos.
- **Validar o IP resolvido** e os redirecionamentos, não apenas o texto da URL.
- Aplicar **segmentação de rede** para que o conversor não alcance serviços internos.
- Em nuvem, usar versões protegidas do serviço de metadados (como o IMDSv2 na AWS).

---

## 📚 O que aprendi

- Reforcei o fluxo básico: **nmap → gobuster → análise da aplicação → exploração**.
- Entendi na prática o que é **SSRF** e por que checar apenas `localhost` não é segurança.
- Aprendi que **funcionalidades "inocentes"**, como converter texto em PDF, podem abrir superfície de ataque quando processam entrada do usuário no servidor.
- Vi que a saída do nmap nem sempre identifica o serviço corretamente.

---

## 🔗 Referências

- [Sala MD2PDF no TryHackMe](https://tryhackme.com/)
- [OWASP — Server-Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)
- [OWASP — SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [PortSwigger — SSRF](https://portswigger.net/web-security/ssrf)

---

⚠️ **Aviso:** este conteúdo é apenas educacional, feito em ambiente autorizado (TryHackMe). Não utilize essas técnicas em sistemas sem permissão.
