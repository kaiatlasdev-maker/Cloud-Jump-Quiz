# Cloud-Jump-Quiz
Skills
# ☁️ Cloud-Jump-Quiz: A Jornada Vertical para o Trabalho Remoto

<p align="center">
  <img src="https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow" alt="Status do Projeto">
  <img src="https://img.shields.io/badge/Tecnologia-React%20%26%20TypeScript-blue" alt="Tecnologia Principal">
  <img src="https://img.shields.io/badge/Codespaces-Pronto%20para%20Codar-green" alt="Pronto para Codespaces">
  <img src="https://img.shields.io/badge/Versão-0.1.0-orange" alt="Versão Atual">
</p>

## 🚀 Sobre o Projeto

O **Cloud-Jump-Quiz** é um jogo web inovador que combina a emoção de um **jogo de plataforma 2D** com o aprendizado interativo de um **Quiz de Cloud Computing**.

O objetivo do jogador é escalar uma escada vertical de plataformas. Para avançar para a próxima plataforma mais alta, ele deve **responder corretamente** a uma pergunta sobre tecnologias de Cloud. Cada acerto significa um salto para mais perto do objetivo final: **conquistar um notebook e o sonhado trabalho remoto!**

> *O design é inspirado em jogos de plataforma modernos, com visual clean, gradientes de céu suaves e uma temática tech acolhedora.*

## ✨ Recursos (Features)

* **Mecânica de Jogo Dupla:** Alterna entre o **Modo Plataforma** (movimento e salto) e o **Modo Quiz** (perguntas de múltipla escolha).
* **Progressão de Skills:** O progresso do jogador reflete visualmente a aquisição de "skills" essenciais para o trabalho remoto e a Cloud.
* **Perguntas de Cloud Computing:** Banco de dados focado em conceitos de Azure, AWS e Google Cloud.
* **Design Responsivo:** Otimizado para jogar tanto no desktop (Codespaces) quanto em dispositivos móveis.
* **Feedback Visual:** Animações suaves de pulo e indicadores claros de acerto/erro.

## 🛠️ Tecnologias Utilizadas

| Categoria | Tecnologia | Justificativa |
| :--- | :--- | :--- |
| **Frontend** | React (com Vite) | Rapidez, componentes reutilizáveis e alto desempenho. |
| **Linguagem** | TypeScript | Garante código mais robusto e menos erros (interfaces para QuizCard e Props). |
| **Estilização** | Tailwind CSS / CSS Modules | Para um visual limpo e desenvolvimento rápido da UI (como visto em `ProgressBar.tsx`). |
| **Motor Gráfico (a definir)** | Konva.js / Kaboom.js (Sugestão) | Bibliotecas simples para gerenciar o estado 2D dentro do React. |

## ⚙️ Como Começar (Desenvolvimento)

Este projeto está totalmente configurado para o **GitHub Codespaces**, permitindo que você comece a codar **em segundos**, sem precisar instalar nada localmente!

### 1. Iniciar o Codespace

1.  Acesse o repositório no GitHub.
2.  Clique no botão **`< > Code`**.
3.  Vá para a aba **`Codespaces`** e clique em **`Create codespace on main`**.
    * *O Codespace irá configurar automaticamente o Node.js, React e as dependências.*

### 2. Rodar a Aplicação

Assim que o Codespace estiver pronto:

1.  Abra o Terminal.
2.  Instale as dependências (se ainda não tiverem sido instaladas pelo `postCreateCommand`):
    ```bash
    npm install
    ```
3.  Inicie o servidor de desenvolvimento:
    ```bash
    npm run dev
    ```
4.  Uma notificação aparecerá no canto inferior para **Abrir no Navegador** (`Open in Browser`). Clique nela para ver o jogo rodando!

## 🤝 Contribuições

Este é um projeto **Open Source**. Toda e qualquer ajuda é bem-vinda, especialmente nas áreas de:

* Criação de mais perguntas de Cloud Computing (via `data/questions.json`).
* Desenvolvimento do Motor de Plataforma 2D.
* Design de Assets (sprites, fundos, etc.).

1.  Faça um **Fork** do projeto.
2.  Crie uma nova Branch (`git checkout -b feature/sua-feature`).
3.  Faça suas alterações e o commit (`git commit -m 'feat: Adiciona nova feature X'`).
4.  Faça o Push para a Branch (`git push origin feature/sua-feature`).
5.  Abra um **Pull Request**.

---

## 🙋 Contato

Desenvolvido por: **[Seu Nome/Nome de Usuário]**

* GitHub: [Link para o seu Perfil GitHub]
* LinkedIn: [Link para o seu LinkedIn]

Agradecimento especial a [Kai Atlas](https://github.com/kaiatlasdev-maker) pela inspiração em perfil impecável!

