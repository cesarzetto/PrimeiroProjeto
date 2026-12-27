# MyTask (To-Do List / Lista de Tarefas)

[Português (PT-BR)](#português-pt-br) · [English (EN)](#english-en)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-1.3.1-22c55e.svg)
![Capacitor](https://img.shields.io/badge/Capacitor-v6-119EFF.svg)

---

## Português (PT-BR)

Aplicativo web e Android (**APK**) responsivo de lista de tarefas desenvolvido com HTML5, CSS3, JavaScript e **Capacitor**.

### Funcionalidades
- **Adicionar tarefas com Prioridade (`!!!`, `!!`, `!`)**: ao clicar em `+` (Adicionar), abre um pop-up para classificar em **Alta (`!!!`)**, **Média (`!!`)** ou **Baixa (`!`)**.
- **Edição rápida em pop-up**: toque em qualquer tarefa pendente para editar o texto e/ou alterar sua prioridade.
- **Concluir tarefas**: marque/desmarque e filtre entre *Todas*, *Pendentes* e *Concluídas*, exibindo data/hora de criação e conclusão. Tarefas concluídas são preservadas no histórico e não podem ser excluídas.
- **Lixeira inteligente**: envie tarefas pendentes para a lixeira, restaure como ativas ou exclua definitivamente.
- **Backup simples (`.json`)**: exporte/compartilhe ou importe/mescle tarefas a partir de um arquivo `.json`.
- **Modo Escuro Inteligente**: 3 modos (**Automático**, **Escuro** e **Claro**).
- **Design responsivo e APK Android**: compilação automatizada de APK via GitHub Actions.

### Scripts (`package.json`)
```bash
npm install
npm run build:www
npm run cap:sync
```

---

## English (EN)

Responsive web and Android (**APK**) to-do list application built with HTML5, CSS3, JavaScript, and **Capacitor**.

### Features
- **Tasks with Priority (`!!!`, `!!`, `!`)**: tapping `+` opens a modal to classify tasks as **High (`!!!`)**, **Medium (`!!`)**, or **Low (`!`)**.
- **Quick Edit Modal**: tap any pending task to edit its text and/or priority.
- **Complete & Filter Tasks**: toggle completion and filter by *All*, *Pending*, or *Completed*, showing creation and completion timestamps. Completed tasks are protected from deletion to preserve history.
- **Smart Trash Bin**: move pending tasks to trash, restore them as active, or delete them permanently.
- **Simple `.json` Backup**: export/share or import/merge tasks from a lightweight `.json` file.
- **Smart Dark Mode**: 3 modes (**Auto** following OS preference, **Dark**, and **Light**).
- **Responsive Design & Android APK**: automated APK builds via GitHub Actions.

### Scripts (`package.json`)
```bash
npm install
npm run build:www
npm run cap:sync
```

---

## License / Licença
Distributed under the **MIT** License. See [LICENSE](LICENSE) for details.
