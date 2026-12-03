
<div align="center">

# 🩸 HEMUNI

### Conectando pessoas, instituições e informação para transformar a doação de sangue.

<br>

[![Sprint](https://img.shields.io/badge/SPRINT-01%20%7C%2002%20%7C%2003-970000?style=for-the-badge)](.)
[![Status](https://img.shields.io/badge/STATUS-Em%20validação-AE0202?style=for-the-badge)](.)
[![TCC](https://img.shields.io/badge/PROJETO-TCC%20SENAI-2E2E2E?style=for-the-badge)](.)
[![UX/UI](https://img.shields.io/badge/UX%2FUI-Figma-970000?style=for-the-badge&logo=figma&logoColor=white)](.)

</div>

---

## 🩸 Sobre o HEMUNI

O **HEMUNI** é uma solução digital desenvolvida como projeto de **Trabalho de Conclusão de Curso (TCC)**, com o objetivo de centralizar informações e funcionalidades relacionadas à **doação de sangue**.

A proposta busca aproximar diferentes participantes desse processo:

🩸 **Doadores** • 👤 **Não doadores** • 🏥 **Hospitais** • 🧑‍⚕️ **Pacientes** • 🏢 **Hemocentros** • ⚙️ **Administradores**

O sistema está sendo planejado para possuir uma versão **Web**, reunindo funcionalidades como informações sobre doação, hemocentros, agendamentos, histórico, solicitações de sangue, campanhas e controle de estoque.

---

<div align="center">

### 🔴 Conectando para transformar.

</div>

---

# 🚀 Sprint 01 — Planejamento e Prototipação

A **Sprint 01** representa a etapa inicial de planejamento e estruturação do HEMUNI.

O foco desta etapa está na definição da **identidade do projeto**, levantamento dos **requisitos**, construção da **modelagem inicial do banco de dados** e criação dos primeiros **wireframes da interface**.

### 🎯 Objetivo

> Transformar a ideia inicial do HEMUNI em uma estrutura organizada, definindo sua identidade, funcionalidades, dados e experiência inicial do usuário.

---

# 📌 Entregáveis da Sprint 01

| 🧩 Etapa | 📄 Entregável | Status |
|:---:|:---|:---:|
| 🎨 | Identidade da Marca e Branding | ✅ Concluído |
| 📋 | Documento de Requisitos | ✅ Concluído |
| 🗄️ | MER — Modelo Entidade-Relacionamento | ✅ Concluído |
| 🗃️ | DER — Diagrama Entidade-Relacionamento | ✅ Concluído |
| 🖥️ | Wireframes / Mockups | 🚧 Em desenvolvimento |

---

# 🎨 01. Identidade da Marca

O nome **HEMUNI** foi criado a partir da combinação de:

> **HEM** → Hemocentro  
> **UNI** → União

A ideia representa a proposta central do projeto: **unir pessoas e instituições por meio da tecnologia para facilitar o processo relacionado à doação de sangue.**

## ❤️ Identidade Visual

A identidade visual do HEMUNI utiliza principalmente tons de vermelho, acompanhados por cores neutras e auxiliares.

### 🎨 Cores Primárias

| Nome | Hexadecimal |
|:---:|:---:|
| 🔴 Primário -1 | `#970000` |
| 🔴 Primário | `#AE0202` |
| 🔴 Primário +1 | `#D50000` |

### 🎨 Cores Secundárias

| Nome | Hexadecimal |
|:---:|:---:|
| 🔴 Secundária -1 | `#B7251A` |
| 🔴 Secundária | `#8C1A11` |
| 🔴 Secundária +1 | `#731A13` |

### ⚫ Dark

| Nome | Hexadecimal |
|:---:|:---:|
| Dark -1 | `#2E2E2E` |
| Dark | `#141414` |
| Dark +1 | `#000000` |

### ⚪ Light

| Nome | Hexadecimal |
|:---:|:---:|
| Light -1 | `#819EB1` |
| Light | `#FFFFFF` |
| Light +1 | `#849AA8` |

### 🟢 Success

| Nome | Hexadecimal |
|:---:|:---:|
| Success -1 | `#5AD866` |
| Success | `#52D65F` |
| Success +1 | `#27A533` |

### 🔴 Danger

| Nome | Hexadecimal |
|:---:|:---:|
| Danger -1 | `#FF4E33` |
| Danger | `#CC1B00` |

## 🔤 Tipografia

A identidade visual utiliza duas famílias tipográficas principais:

### **Inter**
Utilizada em títulos, cabeçalhos e elementos de destaque.

### **Poppins**
Utilizada em textos, parágrafos, botões e demais elementos da interface.

### 📐 Escala Tipográfica

| Elemento | Tamanho |
|:---:|:---:|
| Small | 14px |
| Parágrafo | 16px |
| H5 | 18px |
| H4 | 24px |
| H3 | 28px |
| H2 | 34px |
| H1 | 40px |

---

# 📋 02. Documento de Requisitos

Os requisitos do HEMUNI foram organizados em três categorias principais.

## ⚙️ Requisitos Funcionais

Definem **o que o sistema deverá fazer**.

- Cadastro de usuários;
- Login;
- Gerenciamento de dados;
- Diferentes perfis de acesso;
- Informações sobre doação de sangue;
- Consulta de hemocentros;
- Agendamento;
- Histórico;
- Solicitações de sangue;
- Controle de estoque;
- Gerenciamento de campanhas;
- Consulta de campanhas;
- Gerenciamento de informações institucionais.

## 🛡️ Requisitos Não Funcionais

Definem características de qualidade do sistema:

- Responsividade;
- Facilidade de navegação;
- Segurança;
- Controle de acesso;
- Proteção de dados;
- Organização do banco de dados;
- Mensagens de validação;
- Padronização visual;
- Privacidade.

## 📌 Regras de Negócio

Definem condições específicas do funcionamento do HEMUNI:

- Cada usuário possui um perfil de acesso;
- As funcionalidades disponíveis dependem das permissões do perfil;
- Agendamentos devem estar vinculados a um usuário e a um hemocentro;
- O estoque deve ser gerenciado por usuários autorizados;
- Solicitações de sangue devem conter informações sobre o tipo sanguíneo e a necessidade;
- Campanhas devem possuir informações como nome, descrição, período e local.

---

# 🗄️ 03. Modelagem do Sistema

A modelagem inicial foi desenvolvida para representar como as principais informações do HEMUNI serão organizadas.

## 🔷 MER — Modelo Entidade-Relacionamento

O MER representa a estrutura conceitual inicial do sistema.

### Entidades

🩸 **Tipo Sanguíneo**  
👤 **Doador**  
💉 **Doação**  
🏥 **Hemocentro**  
📢 **Campanha**

### Relacionamentos

```text
    TIPO_SANGUÍNEO
           │
           │ possui
           ▼
        DOADOR
           │
           │ realiza
           ▼
         DOAÇÃO
           │
           │ acontece em
           ▼
      HEMOCENTRO
           │
           │ promove
           ▼
       CAMPANHA
```

---

## 🗃️ DER — Diagrama Entidade-Relacionamento

O DER detalha a estrutura das entidades, apresentando:

- 🔑 Chaves Primárias (PK);
- 🔗 Chaves Estrangeiras (FK);
- 📝 Atributos;
- 💾 Tipos de dados;
- 🔄 Relacionamentos.

---

# 🖥️ 04. Wireframes & Mockups

Os wireframes representam a primeira estrutura visual das interfaces do HEMUNI.

O objetivo desta etapa é definir:

> **Como o usuário irá visualizar, entender e navegar pelo sistema?**

Os primeiros protótipos foram desenvolvidos no **Figma**, considerando a experiência da versão Web.

## 🔐 Tela de Login

A tela de Login foi planejada para permitir o acesso dos usuários cadastrados.

**Elementos principais:**

- Logo HEMUNI;
- Campo de e-mail;
- Campo de senha;
- Botão de entrada;
- Acesso ao cadastro;
- Recuperação de senha.

## 📝 Tela de Cadastro

A tela de Cadastro permite que um novo usuário crie sua conta na plataforma.

**Elementos principais:**

- Nome;
- E-mail;
- CPF;
- Data de nascimento;
- Senha;
- Tipo sanguíneo;
- Botão de cadastro.

## 🏠 Dashboard

O Dashboard será o principal ponto de navegação após o Login.

Dependendo do perfil do usuário, diferentes funcionalidades poderão ser apresentadas.

**Funcionalidades:**

🩸 Doação  
🏥 Hemocentros  
📅 Agendamentos  
📋 Histórico  
📢 Campanhas  
👤 Perfil  
🩸 Solicitações  
📦 Estoque

---

# 🚀 Sprint 02 — Desenvolvimento do Sistema

A **Sprint 02** dá continuidade ao planejamento e à prototipação realizados na primeira etapa. Seu foco é iniciar a implementação do HEMUNI, transformando os requisitos e as interfaces planejadas em funcionalidades para a versão Web.

Nesta etapa, a equipe trabalha na estruturação do Front-End, no desenvolvimento do Back-End e na implementação do banco de dados, buscando integrar as partes necessárias para o funcionamento do sistema.

### 🎯 Objetivo

> Iniciar o desenvolvimento do HEMUNI Web, utilizando os requisitos, a modelagem e os protótipos definidos na Sprint 01 como referência para a implementação das funcionalidades.

---

# 📌 Entregáveis da Sprint 02

| 🧩 Etapa | 📄 Entregável | Status |
|:---:|:---|:---:|
| 🖥️ | Estrutura inicial do Front-End | 🚧 Em desenvolvimento |
| ⚙️ | Estrutura inicial do Back-End | 🚧 Em desenvolvimento |
| 🗄️ | Implementação do banco de dados | 🚧 Em desenvolvimento |
| 🔗 | Integração entre as partes do sistema | 📌 Planejado |
| 🔐 | Implementação dos mecanismos de segurança | 📌 Planejado |
| 🧪 | Testes das funcionalidades | 📌 Planejado |
| 📝 | Atualização da documentação técnica | 🚧 Em desenvolvimento |

---

# ⚙️ Atividades da Sprint 02

## 🖥️ Desenvolvimento do Front-End

Implementação das interfaces da versão Web com base nos wireframes e mockups desenvolvidos na Sprint 01, mantendo a identidade visual e buscando oferecer uma navegação clara e intuitiva.

## ⚙️ Desenvolvimento do Back-End

Estruturação da lógica do sistema e implementação dos recursos necessários para processar informações, gerenciar usuários e atender às funcionalidades definidas nos requisitos.

## 🗄️ Implementação do Banco de Dados

Organização das tabelas, atributos, chaves e relacionamentos com base na modelagem elaborada na Sprint 01, preparando a estrutura para armazenar e consultar as informações do sistema.

## 🔗 Integração do Sistema

Integração entre as interfaces, a lógica do sistema e o banco de dados, permitindo a comunicação entre as partes conforme as funcionalidades forem implementadas.

## 🔐 Segurança e Privacidade

Consideração de mecanismos de proteção de dados, controle de acesso e permissões de usuários, levando em conta a importância da privacidade das informações tratadas pelo sistema.

## 🧪 Testes e Correções

Realização de testes das funcionalidades implementadas, identificação de problemas e correção de erros durante o desenvolvimento.

---

# 🏁 Sprint 03 — Testes, Validação e Finalização

A **Sprint 03** corresponde à etapa de validação e finalização do HEMUNI. Após as atividades de planejamento, prototipação e desenvolvimento, esta fase concentra-se na verificação das funcionalidades implementadas e na avaliação do comportamento do sistema.

O objetivo é identificar possíveis falhas, verificar a navegação, analisar a validação dos dados e revisar aspectos relacionados à segurança e à usabilidade da plataforma.

### 🎯 Objetivo

> Verificar o funcionamento do HEMUNI, validar as funcionalidades desenvolvidas, identificar inconsistências e consolidar os resultados obtidos durante o projeto.

---

# 📌 Entregáveis da Sprint 03

| 🧩 Etapa | 📄 Entregável | Status |
|:---:|:---|:---:|
| 🖥️ | Revisão das interfaces Web | 🚧 Em validação |
| 🔐 | Testes de cadastro de usuários | ✅ Documentado |
| 🔑 | Testes de autenticação | ✅ Documentado |
| 📋 | Validação de campos obrigatórios | ✅ Documentado |
| 🔄 | Verificação da navegação | 🚧 Em validação |
| 👥 | Avaliação dos perfis de acesso | 🚧 Em validação |
| 📱 | Avaliação da responsividade | 🚧 Em validação |
| 🛡️ | Revisão de segurança e privacidade | 🚧 Em validação |
| 📝 | Finalização da documentação técnica | 🚧 Em desenvolvimento |

---

# 🧪 Atividades da Sprint 03

## 🔐 Testes de Cadastro de Usuários

Verificação do processo de cadastro de novos usuários, considerando o preenchimento dos campos obrigatórios e a consistência das informações inseridas na plataforma.

## 🔑 Testes de Autenticação

Avaliação do mecanismo de login, verificando o comportamento do sistema durante o acesso com credenciais válidas e o tratamento de informações incorretas.

## 📋 Validação de Campos Obrigatórios

Verificação dos formulários para identificar campos não preenchidos e avaliar se o sistema apresenta os comportamentos esperados durante o envio das informações.

## 🔄 Testes de Navegação

Verificação do acesso às páginas e funcionalidades do website, considerando a organização dos elementos e a facilidade de utilização da plataforma.

## 👥 Verificação dos Perfis de Acesso

Avaliação das permissões correspondentes aos diferentes perfis de usuários, considerando as funcionalidades destinadas a doadores, pacientes, hospitais e administradores.

## 📱 Responsividade

Avaliação da adaptação das interfaces a diferentes tamanhos de tela, considerando a organização dos elementos e a experiência de utilização.

## 🛡️ Segurança da Informação e LGPD

Revisão dos aspectos relacionados à proteção dos dados pessoais e sensíveis, considerando informações de saúde, controle de acesso e os princípios estabelecidos pela Lei Geral de Proteção de Dados (Lei nº 13.709/2018).

## 📝 Documentação Técnica

Organização e revisão dos registros do projeto, incluindo as etapas de desenvolvimento, modelagem, funcionalidades, testes realizados e resultados obtidos.

---

# 📊 Resultados dos Testes

Os testes documentados no TCC contemplam três verificações principais:

| Teste | Finalidade |
|:---|:---|
| Cadastro de usuários | Verificar o preenchimento e a validação das informações |
| Autenticação de usuários | Avaliar o mecanismo de acesso ao sistema |
| Campos obrigatórios | Verificar o tratamento de informações não preenchidas |

Os resultados permitem analisar o comportamento das funcionalidades, identificar possíveis inconsistências e orientar melhorias na aplicação.

---

# 🛠️ Ferramentas

| Ferramenta | Utilização |
|:---:|:---|
| 🎨 **Figma** | Prototipação e interfaces |
| 🧠 **Miro** | Organização de ideias e planejamento |
| 🎨 **Canva** | Materiais visuais e apresentações |
| 📝 **Microsoft Word** | Documentação |
| 🗄️ **Draw.io / ferramenta de modelagem** | Modelagem inicial |
| 💻 **GitHub** | Versionamento e documentação |

---

# 📈 Evolução do Projeto

O HEMUNI foi organizado em **3 Sprints**, acompanhando sua evolução desde o planejamento até o desenvolvimento e a validação da solução.

```text
                            🩸 HEMUNI
                               │
                 ┌─────────────┼─────────────┐
                 ▼             ▼             ▼
            🔴 SPRINT 01   🟠 SPRINT 02   🔴 SPRINT 03
              PLANEJAR      DESENVOLVER     VALIDAR
                 │             │             │
                 ▼             ▼             ▼
            Identidade     Front-End       Testes
            Requisitos     Back-End        Correções
            MER / DER      Banco           Segurança
            Wireframes     Integração      Resultados
```

---

# 🎯 Considerações Finais

O desenvolvimento do HEMUNI permitiu integrar conhecimentos de planejamento de projetos, levantamento de requisitos, prototipação, desenvolvimento Web, modelagem de banco de dados, UX/UI Design e segurança da informação.

A realização das três Sprints contribuiu para organizar o processo de desenvolvimento, desde a definição da proposta inicial até a implementação e a verificação das funcionalidades.

O projeto representa a aplicação prática dos conhecimentos adquiridos durante o curso Técnico em Desenvolvimento de Sistemas, utilizando a tecnologia como ferramenta de apoio à organização e à divulgação de informações relacionadas à doação de sangue.

---

# 👥 Equipe

<div align="center">

## 🩸 HEMUNI — TCC

**Técnico em Desenvolvimento de Sistemas — SENAI**

<br>

| Integrante | Função |
|:---:|:---:|
| Ana | Scrum Master |
| Gabrielly | P.O |
| Giovanna | Desenvolvedora |
| João Pedro | Desenvolvedor |
| Júlia | Desenvolvedora |

</div>

---

# ❤️ Por que HEMUNI?

A tecnologia pode facilitar o acesso à informação e aproximar pessoas e instituições.

O HEMUNI nasce com a proposta de utilizar a tecnologia como uma ferramenta de conexão dentro do processo de doação de sangue.

<div align="center">

## 🩸 Informação conecta.
## 🤝 Pessoas colaboram.
## ❤️ Doações ajudam a salvar vidas.

<br>

# HEMUNI

### Conectando para transformar.

<br>

[![GitHub](https://img.shields.io/badge/GitHub-HEMUNI-141414?style=for-the-badge&logo=github)](.)
[![Sprint 01](https://img.shields.io/badge/Sprint%2001-970000?style=for-the-badge)](.)
[![Sprint 02](https://img.shields.io/badge/Sprint%2002-AE0202?style=for-the-badge)](.)
[![Sprint 03](https://img.shields.io/badge/Sprint%2003-970000?style=for-the-badge)](.)
[![TCC SENAI](https://img.shields.io/badge/TCC-SENAI-AE0202?style=for-the-badge)](.)

<br>

<sub>Projeto acadêmico desenvolvido como Trabalho de Conclusão de Curso • 2026</sub>

<br>

**Protótipo no Figma/Código/Drive:** [Acessar protótipo](https://drive.google.com/file/d/10H4seZaWsp8mk5QeaPwFCCczM-OAYFzU/view?usp=drive_link)

**Link do código:** https://drive.google.com/drive/folders/10ibxqNGyjTxRIUY8xRtQfMZvUipDoE2d

</div>
