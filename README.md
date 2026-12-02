# ControLoL

Aplicação full-stack e desktop que transforma o smartphone em um **controle remoto em tempo real para o League of Legends** via rede local (Wi-Fi), permitindo aceitar partidas, banir e escolher campeões, configurar runas e feitiços e gerenciar trocas no ARAM sem precisar estar na frente do monitor.

---

## Visão Geral e Demonstração


---

## Principais Funcionalidades

- **Ready Check Remoto:** Notificação e aceitação/recusa de partidas encontradas diretamente pelo navegador do celular com resposta instantânea.
- **Seleção de Campeões em Tempo Real:**
  - Pré-seleção (hover) e confirmação de bans e picks.
  - Sincronização ao vivo dos picks/bans da equipe aliada e adversária, timers de fase e identificação dos aliados.
  - Suporte completo ao modo **ARAM** (banco de campeões, reroll e envio/aceitação de trocas).
- **Gerenciamento de Runas e Feitiços:**
  - Troca rápida da página de runas ativa.
  - Criação e edição de páginas de runas personalizadas diretamente pelo celular.
  - Alteração dos feitiços de invocador (`D` e `F`).
- **Executável Desktop Standalone (Windows):**
  - Empacotado com **Electron**, executando o servidor backend internamente sem exigir Node.js ou dependências instaladas no computador do usuário.
  - Painel desktop compacto com detecção automática de IP local na rede Wi-Fi e monitoramento de status da conexão com o client do LoL.

---

## Arquitetura e Decisões Técnicas

O sistema foi projetado em três camadas desacopladas para garantir baixa latência na rede local e facilidade de distribuição:

1. **Integração com o Client (LCU API):** Comunicação local via HTTP/1 e WebSockets utilizando `league-connect`, com reconexão automática caso o client do jogo seja reiniciado.
2. **Backend & Otimização de Estado (Node.js + Express + Socket.io):**
   - Em vez de repassar o payload bruto e extenso da sessão da LCU para o dispositivo móvel, o servidor filtra, normaliza e reduz o estado em memória antes de emitir eventos via **Socket.io**, minimizando o tráfego na rede e o consumo de bateria no celular.
3. **Frontend Mobile-First (React + Vite):** Interface responsiva otimizada para uso rápido com uma mão durante o cronômetro da seleção de campeões, servida diretamente pelo backend na porta `3001`.
4. **Empacotamento Desktop (Electron + electron-builder):** Processo principal gerencia o ciclo de vida do servidor embarcado e exibe um painel leve de diagnóstico e conexão.

### Stack Tecnológica

- **Frontend:** React, Vite, JavaScript, CSS3, Socket.io Client
- **Backend:** Node.js, Express, Socket.io, LCU API (`league-connect`)
- **Desktop:** Electron, `electron-builder` (NSIS Installer para Windows)

---

## Download e Uso (Windows)

1. Acesse a aba **[Releases](../../releases)** deste repositório e baixe o instalador **`ControLoL Setup 1.0.0.exe`**.
2. Execute o instalador e abra o **ControLoL** no computador.
3. Abra o client do **League of Legends** e conecte o computador e o smartphone na **mesma rede Wi-Fi**.
4. Acesse no navegador do celular o endereço `http://192.168.x.x:3001` exibido na janela do aplicativo.

---

## Aviso Legal

*ControLoL não é endossado pela Riot Games e não reflete as visões ou opiniões da Riot Games ou de qualquer pessoa oficialmente envolvida na produção ou gerenciamento de League of Legends. League of Legends e Riot Games são marcas comerciais ou marcas registradas da Riot Games, Inc.*
