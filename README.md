
```markdown
# Eliot 1.0 — Sistema de Gestão de Estoque para Dropshipping

**Projeto Interdisciplinar do curso de Desenvolvimento de Software Multiplataforma (DSM) da Fatec Franca.**

O Eliot 1.0 é um ecossistema ERP Multilojas projetado para eliminar os gargalos operacionais entre Fornecedores e Sellers no modelo de dropshipping. O sistema foca na **sincronização de estoque em tempo real**, na gestão de produção e na experiência integrada do usuário.

---

## 🎓 Contexto Acadêmico

Este projeto engloba as disciplinas de:
- **Engenharia de Software I:** Modelagem de requisitos, RUP, regras de negócio e casos de uso.
- **Desenvolvimento Web I:** Implementação do frontend em React/Next.js, arquitetura de pastas e integração de dados.
- **Design Digital:** Criação do Design System (UI/UX), prototipagem no Figma e estruturação visual.

---

## 🚀 Como Rodar a Apresentação (Ambiente de Avaliação)

Para uma experiência completa, o projeto foi dividido em dois repositórios que devem rodar **simultaneamente** em portas diferentes. Recomendamos abrir as abas do navegador lado a lado.

### 1. Landing Page Institucional (Nexos)
Esta é a página de apresentação do projeto e da equipe. É por ela que a jornada de avaliação começa.

- **Repositório:** [PI-Fatec-Franca-Grupo-Nexos-LandingPage](https://github.com/Nelson-Sampaio/PI-Fatec-Franca-Grupo-Nexos-LandingPage)
- **Comando para rodar:**
  ```bash
  npm install
  npm run dev -- --port 3001
  ```
- **Acesso:** [http://localhost:3001](http://localhost:3001)
- **Navegação:** No menu, clique em **"Catálogo"** e selecione o perfil **[ Fornecedor ]** ou **[ Seller ]**. Isso redirecionará para o sistema Eliot 1.0.

### 2. Sistema Eliot 1.0 (ERP)
Este é o sistema funcional que gerencia os pedidos, estoque e produção.

- **Repositório:** [PI-DSM-FatecFranca-Elliot1.0](https://github.com/Nelson-Sampaio/PI-DSM-FatecFranca-Elliot1.0)
- **Comando para rodar:**
  ```bash
  npm install
  npm run dev
  ```
- **Acesso e Credenciais:**

| Perfil | URL de Acesso | E-mail | Senha |
| :--- | :--- | :--- | :--- |
| **Seller** | http://localhost:3000/login/seller | `amanda@loja.com` | `1234` |
| **Fornecedor** | http://localhost:3000/login/supplier | `carlos@fabrica.com` | `1234` |

> **Dica para a Banca:** Para visualizar o fluxo completo (Venda -> Estoque -> Produção), abra o Marketplace Fake (`http://localhost:3000/marketplace-fake`) no Eliot 1.0, realize uma compra e acompanhe a atualização em tempo real no painel do Fornecedor.

---

## 🎨 Design System e Protótipo

O desenvolvimento visual foi guiado por um Design System próprio, com foco em clareza, semântica de cores e redução de carga cognitiva.

- **Protótipo no Figma:** [Acessar o Arquivo no Figma](https://www.figma.com/design/i4gVZIZj9700HmlWMdaknY/Sem-t%C3%ADtulo?node-id=0-1)
- **Principais Decisões de Design:**
  - **Paleta de Cores:** Verde musgo (principal), Vermelho (crítico), Amarelo (alerta), Azul (ações).
  - **Tipografia:** Inter (clean e moderna).
  - **Componentes:** Cards expansíveis, tabelas responsivas e Kanban interativo.

---

## 🛠️ Arquitetura e Tecnologias

O código foi estruturado seguindo princípios de **Clean Code** e **Clean Architecture**, separando responsabilidades para facilitar a manutenção e escalabilidade.

- **Frontend:** Next.js 16 (App Router), React, TypeScript.
- **Estilização:** Tailwind CSS v4 (via CSS `@theme`).
- **Gráficos:** Recharts.
- **Estado Global:** React Context API (Financeiro, Pedidos e Produção).
- **Versionamento:** Git e GitHub (Git Flow simplificado com branches `main` e `feature/`).

### Estrutura de Pastas (Destaques)
```text
├── app/               # Rotas da aplicação (App Router)
├── components/        # Componentes reutilizáveis (ui, shared, layout)
├── lib/               # Contextos globais, serviços e utilitários
├── mocks/             # Dados simulados (JSON) para o protótipo
├── types/             # Contratos de tipos TypeScript
└── public/            # Assets estáticos (imagens, ícones)
```

---

## 👥 Equipe

- Estevão da Costa Santana Júnior
- Guilherme Evangelista Fernandes
- Jessé Donizeti da Silva
- Nelson Marques Sampaio
- Pedro Bassi Huescar

---

**Fatec Franca | 1º Semestre de 2026**
```