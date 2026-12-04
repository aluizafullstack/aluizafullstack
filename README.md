<div align="center">

# 👩‍💻 Ana Luiza

### Desenvolvedora em Formação | Backend e Segurança da Informação

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/analuizafullstack/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:a.luiza.fullstack@gmail.com)

</div>

---

# 🚀 Sobre Mim

> *"Cada projeto é pensado como produto real, com arquitetura limpa e diferencial técnico"*

Estou em uma jornada estruturada de desenvolvimento **Full Stack**, seguindo o plano **"A Desenvolvedora"**, com foco atual em **backend (Node.js, TypeScript e Java)** e **segurança da informação**.

Meu diferencial: **não apenas codifico: projeto cada linha pensando em impacto real e em como proteger o que construo.**

Meus projetos mostram essa evolução em **arquitetura Java, backend com Node.js e TypeScript, controles de segurança e desenvolvimento web**.

```java
public class MinhaJornada {
    private String fase = "Backend e Segurança da Informação";
    private String foco = "Node.js, TypeScript, Java e Segurança";

    public void evoluir() {
        estudar();
        praticar();
        construir();
        proteger();
    }
}
```

---

# 🧩 Projetos em Destaque

| Projeto | Foco | Stack | O que demonstra |
| --- | --- | --- | --- |
| [🏥 **MedClinic API**](https://github.com/aluizafullstack/medclinic-api) | Backend + Segurança | Node.js, TypeScript, Express, PostgreSQL | API REST de clínica médica com autenticação JWT, controle de acesso por perfil, agendamento de consultas e documentação Swagger |
| [🔐 **Relatório de Segurança da Informação: Cleithulhu Tech**](https://github.com/aluizafullstack/seguranca-informacao-cleithulhu) | Segurança + Backend | Node.js, TypeScript | Análise de riscos, controles técnicos e plano de resposta a incidentes |
| [📚 **bookstore-manager-cli**](https://github.com/aluizafullstack/bookstore-manager-cli) | Backend | Linha de comando | Aplicação de linha de comando para gerenciar uma livraria |
| [💻 **PortfolioTerminal**](https://aluizafullstack.github.io/ana-luiza-portfolio/) | Web | HTML, CSS, JavaScript | Desenvolvimento web e lógica de interface |

---

# 🏥 Destaque: MedClinic API

[**Repositório**](https://github.com/aluizafullstack/medclinic-api) · API REST de backend para gerenciar uma clínica médica, com foco em **autenticação e autorização**.

**Stack:** Node.js · TypeScript · Express · PostgreSQL · TypeORM (migrations) · Swagger · Winston · Jest · Docker Compose

| Área | O que a API faz |
| --- | --- |
| **Funcionalidades** | Cadastro e login com JWT, CRUD de especialidades, médicos e pacientes (com filtros e paginação) e agendamento de consultas |
| **Regras de negócio** | Não permite marcar dois atendimentos no mesmo horário para o mesmo médico e não permite alterar consultas concluídas ou canceladas |
| **Relatórios** | Relatórios gerenciais restritos ao administrador |
| **Documentação** | Swagger em `/api-docs` e health check em `/health-check` |

**Segurança aplicada:**

* Autenticação JWT com expiração do token
* Controle de acesso por perfil (administrador e atendente)
* Senhas com hash bcrypt, nunca retornadas pela API
* Rate limiting, mais rígido no login e no cadastro
* CORS restrito às origens configuradas, sem curinga
* Validação de entrada e erros genéricos que não expõem detalhes internos
* Segredos em variáveis de ambiente, fora do repositório

---

# 🔐 Destaque: Relatório de Segurança da Informação

Relatório técnico em que atuo como consultora de segurança de uma empresa fictícia, a **Cleithulhu Tech** (plataforma de entregas), com foco no **backend em Node.js e TypeScript**.

O cenário tinha três falhas reais: **credenciais mestras compartilhadas, arquivos `.env` versionados no GitHub e acesso remoto sem MFA**.

| Etapa | O que entreguei |
| --- | --- |
| **Ativos e tríade CIA** | 3 ativos críticos (cadastro de clientes, credenciais de infraestrutura e chaves Pix/tokens), com o impacto de cada um em confidencialidade, integridade e disponibilidade |
| **Ameaças e vulnerabilidades** | Vazamento de segredos no GitHub e credential stuffing/phishing sem MFA, com agente, brecha e cenário de risco |
| **Controles (defesa em profundidade)** | Gestão de segredos (`.gitignore`, variáveis de ambiente e hook de pre-commit), MFA com TOTP e menor privilégio no banco |
| **Política do Guardanapo** | 3 regras inegociáveis para o time, cada uma com a forma de auditar |
| **Resposta a incidentes** | Plano em 3 fases (identificação, contenção e recuperação) para vazamento de credenciais |
| **Demonstração prática** | Exemplos em Node.js + TypeScript: bloqueio de commit com segredo e rota administrativa protegida por MFA |

```ts
// Rota sensível só responde com o segundo fator validado no servidor
app.post('/admin/rotacionar-chave-pix', exigirMFA(buscarSegredo), (_req, res) => {
  res.json({ ok: true });
});
```

**Conceitos aplicados:** tríade CIA · defesa em profundidade · MFA (TOTP) · menor privilégio · gestão de segredos · resposta a incidentes · LGPD

---

# 🗺️ Roadmap de Aprendizado

```mermaid
graph TD
A[Base Web<br/>HTML + CSS] --> B[JavaScript<br/>DOM + Lógica]
B --> C[Backend<br/>Node.js + TypeScript]
C --> D[Segurança da Informação<br/>Controles + LGPD]
D --> E[Spring Boot]
E --> F[Full Stack<br/>React + Java]
style C fill:#1f6feb,color:#fff
style D fill:#1f6feb,color:#fff
```

---

# 📚 O Que Estou Estudando Agora

**Cursos atuais**

* Java COMPLETO: POO + Projetos
* JavaScript e TypeScript do básico ao avançado
* Backend com Node.js
* Segurança da Informação

---

# 🛠️ Tecnologias

<div align="center">

### Foco Atual

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### Base Web

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

# ✅ O Que Já Aprendi

```
🖥 Backend
✓ Node.js e NPM
✓ TypeScript aplicado ao backend
✓ Modularização (CommonJS)
✓ Express.js
✓ Arquitetura MVC
✓ CRUD
✓ Autenticação e tratamento de erros
✓ SQL vs NoSQL
✓ PostgreSQL com TypeORM (migrations)
✓ Autenticação JWT e controle de acesso por perfil
✓ Documentação de API com Swagger
✓ Testes com Jest
✓ Docker e Docker Compose

🔐 Segurança da Informação
✓ Tríade CIA (confidencialidade, integridade e disponibilidade)
✓ Mapeamento de ativos críticos
✓ Análise de ameaças e vulnerabilidades
✓ Defesa em profundidade
✓ Gestão de segredos (.gitignore, variáveis de ambiente, hook de pre-commit)
✓ MFA com TOTP
✓ Princípio do menor privilégio
✓ Plano de resposta a incidentes
✓ Noções de LGPD

⚙️ JavaScript
✓ Tipos de dados e escopo
✓ Condicionais (if / else / switch)
✓ Arrays e manipulação de listas
✓ Loops (for / while)
✓ Funções e eventos
✓ Manipulação do DOM
✓ Validação de formulários
✓ Programação Orientada a Objetos
✓ Promises e assincronia
✓ JSON

🌐 HTML
✓ Estrutura de páginas web
✓ Formulários e inputs
✓ Tabelas e organização de dados
✓ Boas práticas, SEO e acessibilidade

🎨 CSS
✓ Seletores CSS
✓ Box Model
✓ CSS Grid e Flexbox
✓ Responsividade
✓ Cores, fontes e backgrounds
```

---

# 📊 Minha Jornada no GitHub

<div align="center">

<img height="180em" src="https://github-readme-stats.vercel.app/api?username=aluizafullstack&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&locale=pt-br&hide_border=true"/>

<img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=aluizafullstack&layout=compact&langs_count=8&theme=tokyonight&locale=pt-br&hide_border=true"/>

</div>

<div align="center">

<img src="https://streak-stats.demolab.com?user=aluizafullstack&theme=tokyonight&locale=pt_BR&hide_border=true"/>

</div>

---

# 🎯 Objetivos

### Concluídos

* [x] Concluir cursos ativos
* [x] Finalizar base de desenvolvimento web
* [x] Documentar projetos com README profissional
* [x] Aprender os fundamentos de backend com Node.js e TypeScript
* [x] Entregar um relatório técnico de Segurança da Informação
* [x] Publicar projetos de backend no GitHub (MedClinic API e bookstore-manager-cli)

### Próximos passos

* [ ] Publicar o relatório de segurança no GitHub, com os exemplos de código
* [ ] Concluir o curso de Java e aplicar em um projeto com Spring Boot
* [ ] Construir uma aplicação Full Stack completa (React + Java)

---

<div align="center">

**Obrigada pela visita! Vamos conversar?** 💬

</div>

<div align="center">

⭐ **Acompanhe minha jornada de evolução como desenvolvedora**

![Visitor Count](https://profile-counter.glitch.me/aluizafullstack/count.svg)

</div>

