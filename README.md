# GuardAI — Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Projeto desenvolvido como parte do **Bootcamp Santander Cibersegurança do Zero à Prática (DIO)**.

O **GuardAI** é um agente inteligente construído para apoiar times de segurança na **análise de vulnerabilidades**, recebendo CVEs e relatórios de segurança e devolvendo uma leitura clara: do que se trata, qual o risco, o que priorizar e como mitigar.

---

## Objetivo

Transformar informação técnica de vulnerabilidades (muitas vezes extensa e cheia de jargão) em algo **rápido de entender e de agir**. Em vez de ler um boletim inteiro de CVE para saber se aquilo é urgente, o GuardAI resume o essencial e indica o próximo passo.

---

## O que o GuardAI faz

- Recebe uma **CVE** (ex.: `CVE-AAAA-NNNNN`) ou um **relatório de vulnerabilidade** em texto.
- Explica a falha em linguagem acessível (o que é, onde está, como é explorada).
- Classifica a **severidade** e ajuda na **priorização** (o que corrigir primeiro).
- Sugere **medidas de mitigação** e boas práticas de proteção.
- Aponta o impacto potencial caso a falha não seja tratada.

---

## Como foi construído

> Preencha esta seção com o que **você** usou no seu GuardAI.

- **Stack / ferramenta:** `[ex.: Python + API de IA / ChatGPT com prompt / n8n / outro]`
- **Como funciona na prática:** `[descreva em 2-3 linhas o fluxo do seu agente]`
- **Entrada:** `[o que você fornece ao agente — a CVE, o relatório, etc.]`
- **Saída:** `[o que o agente devolve — resumo, severidade, mitigação]`

---

## Exemplo de uso

**Entrada (exemplo):**

```
[cole aqui a CVE ou o trecho de relatório que você usou no teste]
```

**Saída do GuardAI (exemplo):**

```
[cole aqui a resposta que o seu agente gerou]
```

> Dica: coloque um print da execução na pasta do repositório e referencie aqui, por exemplo:
> `![Execução do GuardAI](docs/execucao.png)`

---

## Aprendizados

- Como estruturar um agente de IA voltado para um problema real de segurança.
- A importância de **priorizar** vulnerabilidades em vez de só listá-las.
- Como a IA pode acelerar a triagem de CVEs sem substituir o julgamento do analista.
- `[adicione algo específico que VOCÊ aprendeu fazendo o projeto]`

---

## Como se proteger (boas práticas)

- Manter sistemas e dependências **sempre atualizados** (patches corrigem a maioria das CVEs conhecidas).
- Acompanhar fontes oficiais de vulnerabilidades (NVD, boletins dos fornecedores).
- Aplicar o princípio do **menor privilégio** e segmentação de rede.
- Validar a saída da IA: o agente **apoia** a decisão, não decide sozinho.

---

## Tecnologias e referências

- Bootcamp Santander Cibersegurança do Zero à Prática — [DIO](https://web.dio.me)
- Base de vulnerabilidades: [NVD / NIST](https://nvd.nist.gov)

---

*Autor: Emerson Chagas — [github.com/emerson-chagas](https://github.com/emerson-chagas)*
