# Nome do Projeto Sistema de Gestão e Controle de Lava Jato

> **Projeto de Conclusão de Curso (TCC)** apresentado ao Curso Técnico em Desenvolvimento de Sistemas como requisito parcial para obtenção do título de Técnico em Desenvolvimento de Sistemas.

## Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Equipe (Autores)](#-equipe-autores)
- [Funcionalidades Principais](#-funcionalidades-principais)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Arquitetura e Modelagem](#-arquitetura-e-modelagem)
- [Como Executar o Projeto](#-como-executar-o-projeto)
- [Documentação do TCC](#-documentação-do-tcc)

---

## Sobre o Projeto

Em muitos lava-jatos de pequeno e médio porte, o controle de ordens de serviço, agendamentos, entre outros  ainda é feito por meio de anotações em papel ou planilhas que não possuem integração entre si . Esse tipo de controle pode gerar  alguns problemas no dia a dia, como atrasos na entrega dos veículos, desorganização da fila de atendimento, erros no cálculo das comissões dos funcionários, falta de controle dos produtos utilizados e diferenças no fechamento do caixa. Diante desse cenário, surge a seguinte questão de pesquisa: Como um sistema de gestão e controle  pode ajudar a automatizar os processos de um lava-jato, melhorar o fluxo de atendimento e facilitar o controle financeiro e de estoque?

A realização deste projeto surgiu da necessidade de melhorar a organização das atividades realizadas em lava-jatos. A ideia é reunir em um único sistema informações que atualmente podem ser controladas de diferentes formas, facilitando o acesso e o acompanhamento desses dados. O sistema também busca tornar algumas tarefas do dia a dia mais simples, como o cadastro de clientes e veículos, o controle dos serviços realizados, o acompanhamento do tempo de execução, o registro dos produtos utilizados e das movimentações financeiras.

---

## Equipe (Autores)

- Kethelin Oliveira - [GitHub]https://github.com/kethelinsa | 
- Kemilly Carolliny - [GitHub](https://github.com/kemillyandrade804-ops| 

**Orientador(a):** Prof. Luiz Augusto Orso

---

## Funcionalidades Principais

Liste as regras de negócio mais importantes implementadas no software:

- [ ] **Autenticação Segura:** Controle de acesso por níveis de usuário (Admin, Funcionário ,Cliente).
- [ ] **Módulo de Relatórios:** Geração de gráficos de desempenho mensais.
- [ ] **Notificações:** Envio automatizado de confirmações por e-mail.

---

## Tecnologias Utilizadas

Divida as tecnologias por camadas para demonstrar a organização técnica do TCC:

- **Front-end:** HTML5, CSS3, JavaScript, React / Vue / Blade.
- **Back-end:** Node.js / PHP / Java / Python (Framework utilizado).
- **Banco de Dados:** MySQL / PostgreSQL / MongoDB.
- **Ferramentas e Design:** Figma (Prototipagem), Git, GitHub.

---

## Arquitetura e Modelagem

_(Opcional, mas altamente recomendado para Bancas Técnicas)_

Insira aqui links ou imagens dos diagramas estruturais do projeto:

- **Modelo Entidade-Relacionamento (MER):** ![Link da imagem do banco](https://placeholder.com)
- **Diagrama de Casos de Uso:** ![Link da imagem do caso de uso](https://placeholder.com)

---

## Como Executar o Projeto

Instruções claras para a banca ou avaliador rodar o projeto localmente.

### Pré-requisitos

Antes de começar, você vai precisar ter instalado em sua máquina as seguintes ferramentas:

- [Git](https://git-scm.com)
- [Node.js](https://nodejs.org) (ou a linguagem utilizada)
- Um SGBD como [MySQL](https://mysql.com)

### Passo a Passo (Exemplo com Node/NPM)

```bash
# 1. Clone este repositório
\$ git clone https://github.com/nome-do-repositorio.git

# 2. Acesse a pasta do projeto no terminal
\$ cd nome-do-repositorio

# 3. Instale as dependências
\$ npm install

# 4. Configure o arquivo de variáveis de ambiente (.env) com as credenciais do banco

# 5. Execute as migrações do banco de dados (se houver)
\$ npm run db:migrate

# 6. Execute a aplicação em modo de desenvolvimento
\$ npm run dev
```

O servidor iniciará na porta `:3000` - acesse <http://localhost:3000>

---

## Documentação do TCC

Se a escola exigir ou se for do interesse da equipe, disponibilize a parte escrita do TCC (monografia ou artigo) em formato PDF:

- [Baixar Monografia Completa (PDF)](./docs/monografia_tcc.pdf)
- [Slides da Apresentação (PDF/PowerPoint)](./docs/slides_apresentacao.pdf)
