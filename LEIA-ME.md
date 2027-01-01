# 🆕 Mini SK JS para PC (01/01-A)

> **01/01-A — 🧰 IA completa, sem o guia:** a IA volta a criar, ler pastas, rodar no terminal, pesquisar, mexer no banco e avisar o que fez. O guia dos botões não vai mais (gasta bem menos). A chave 🪶 Econômico só muda quanta coisa vai junto — os poderes são os mesmos.

> **28/12-C — 💬 chat livre que olha o código:** com um projeto aberto, o chat livre vê a lista de arquivos e pede o que precisar (LER:) — para conversar e entender como resolver. Escolha em cima QUALQUER IA para conversar (Gemini, Claude, OpenRouter, Ollama…); o chat livre e o projeto lembram cada um a sua. O liga/desliga agora se chama 🪶 Econômico.

> **28/12-B — 🪶 leve que enxerga e FAZ:** a IA recebe a árvore de arquivos (só os nomes) e uma cola curta do que pode fazer: criar projeto do zero (botão Aplicar), ver arquivo/pasta/projeto (LER: arquivo · LER: pasta/ · LER: TUDO), rodar no terminal (RODAR:) e montar banco de dados. Com o 🤖 Agente ligado, os arquivos que ela pede vão sozinhos. Código sem nome também ganha "Aplicar no arquivo aberto". ~3,4 mil letras por pergunta (antes do leve eram ~71 mil).

> **28/12-A — 🪶 leve de verdade:** cada pergunta com projeto aberto levava ~71 mil letras escondidas. Agora vai só o que você escreve + 2 linhas para o "Aplicar" funcionar. Arquivo aberto, perfil/diário e terminal só se você marcar. O 🧭 guia saiu.
- O Mini SK refeito do jeito do Caça-Bug: **nada em HTML** (ferramentas todas em JS), **sem o 🧭 Guia**, o que as ferramentas geram **vai para o projeto** (não baixa), **💬 Dúvidas** com o Um por Um.
- **O .exe sai sozinho:** mande o pacote para um repositório; o GitHub faz e entrega em **Releases**: `Mini-SK-JS-Instalar.exe` (instala com atalho "Mini SK JS", separado do Mini SK antigo).

# 🆕 Mini SK PC 24/12-G (26/12)
- **📱 Tela** (firme igual ao Caça-Bug / soltar) direto no projeto e **💬 Dúvidas** com o Um por Um numa aba só dele.

## 24/12-F
- **🧩 Modularizar refeito:** no próprio projeto (com 📸 antes), TODAS as páginas vão para dentro do JS e os soltos saem; 🧹 Limpar apaga de verdade (com 📸).

## 24/12-E
- **🧩 Modularizar completo:** 🎯 escolhe o projeto, 🧩 Transformar TUDO (páginas soltas vão para dentro do JS) e 🧹 Limpar a versão modular (só move para _lixo/).

## 24/12-D
- **O .exe agora sai SOZINHO:** mandou o pacote para o repositório, o GitHub já começa a fazer (antes só fazia se você apertasse "Run workflow" em Actions). Baixe em **Releases**: `Mini-SK-Instalar.exe` (instala, com atalho) ou `Mini-SK-sem-instalar.exe`.
- **🪶 IA econômica** (só as últimas 6 mensagens), **🔁 Um por Um 24/12-T** dentro e as ferramentas abrem zip sem internet.
- O que o pacote precisa para virar .exe já está nele: `package.json` (com o electron e o electron-builder), a pasta `electron/` (terminal, ponte, voz) e o `.github/workflows/programa-exe.yml`. Não precisa instalar nada no PC para o GitHub fazer o .exe.

# Mini SK para PC — 10/11-A

O MESMO Mini SK de sempre (mesmo nome, mesmos projetos, projetos na pasta C:\Mini-SK — fora de Documentos, longe do OneDrive), no formato de PC com **Electron**, sem Python:
- `electron/main.cjs` abre a janela; `electron/terminal.cjs` liga o **💻 terminal do computador**; `electron/ponte.cjs` liga a **⇅ ponte / 🔄 pasta viva**; `electron/preload.cjs` avisa o Mini SK que ele está no PC.
- A pasta `app/` é o Mini SK v10/11-A: 🗜 abre .tar/.tar.gz/.tgz/.gz, 🧹 Faxina (lixo, segredos e histórico), 🔬 Caça-Bug, 🧩 Modularizar, 🧭 Mapa de Rotas (plano B).
- Já vem com o conserto da tela preta (sem aceleração de vídeo).

## Como gerar o .exe
1. Mande esta pasta para o repositório do Mini SK PC no GitHub (Mini SK → 🐙 GitHub).
2. GitHub → **Actions** → **Programa .exe para Windows** → **Run workflow**.
3. Verde ✔: **Artifacts** → **Mini-SK-Windows** → **Mini-SK-Instalar.exe** (atualiza o que você já tem).
Se der erro: C:\Mini-SK\registro.txt
