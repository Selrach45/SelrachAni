<p align="center"><img src="docs/logo.png" width="96" alt="SelrachAni"></p>

<h1 align="center">SelrachAni</h1>

<p align="center">
Central de mídia pessoal para animes e filmes: biblioteca, player, servidor de streaming e nuvem própria.<br>
App desktop em Tauri v2 + React + Rust, com acesso pelo iPhone e legendas geradas por IA.
</p>

<p align="center"><img src="docs/inicio.jpg" alt="Tela inicial do SelrachAni"></p>

> **Vitrine do projeto.** O SelrachAni é um projeto pessoal e o código-fonte não é público. Este repositório mostra o que ele faz e como foi construído.

---

## O que ele faz

- **Biblioteca unificada:** organiza pastas locais e fontes na nuvem em coleções, temporadas e filmes, com capas, sinopses e metadados do AniList.
- **Player próprio:** player interno com legendas, faixas de áudio, "continuar assistindo" sincronizado entre dispositivos e controles de avanço precisos.
- **Servidor de mídia:** transcodificação com FFmpeg acelerada por GPU NVIDIA (NVENC), streaming adaptativo, remux sem perda e legendas convertidas para cada dispositivo.
- **Acesso remoto:** servidor de streaming com proxy remoto, para assistir fora de casa e no iPhone como app web instalável (PWA).
- **Legendas com IA:** pipeline que traduz legendas para português com a API do Gemini, usando o áudio e o contexto da obra (sinopse, personagens e um glossário salvo por título), mantendo tempos e posições originais. Se a IA falhar, um tradutor de reserva assume sem deixar episódio sem legenda.
- **Nuvem própria:** catálogo e sincronização em Cloudflare Workers + KV, com migração de dados resiliente, e integração com Google Drive e AWS.
- **Contas e comunidade:** perfis, conta AniList vinculada, calendário de lançamentos, episódios da semana e painel de comunidade por episódio.
- **Atualizações:** atualizador interno do app e scripts de publicação para PC e iPhone.

## Números

- ~**49.000 linhas** de código (TypeScript, Rust e JavaScript) nas partes principais.
- **15 telas** e **32 componentes** de interface.
- **70+ scripts de teste** automatizados: streaming, legendas, performance, NVENC, nuvem e regressões do PC.
- Versão atual **5.1.x**, com desenvolvimento contínuo.

## Arquitetura

```mermaid
flowchart LR
    subgraph Desktop["App desktop (Tauri v2)"]
        UI[React 19 + TypeScript<br>Tailwind] --> Core[Núcleo Rust<br>janelas · arquivos · processos]
    end
    Core --> MS[Servidor de mídia<br>Node.js + FFmpeg NVENC]
    MS --> SS[Servidor de streaming<br>+ proxy remoto]
    SS --> Phone[iPhone<br>PWA]
    MS --> Subs[Pipeline de legendas<br>Gemini + reserva]
    UI <--> Cloud[(Nuvem<br>Cloudflare Workers + KV)]
    Cloud <--> AL[AniList API]
    MS <--> Drive[Google Drive / AWS]
```

| Camada | Tecnologia |
|---|---|
| Interface | React 19, TypeScript, Tailwind CSS, Vite, listas virtualizadas para catálogos grandes |
| Desktop | Tauri v2 com núcleo em Rust (APIs do Windows, controle de processos, protocolo de assets) |
| Mídia | Node.js + FFmpeg: transcodificação NVENC, streaming adaptativo, remux e conversão de legendas |
| Remoto | Servidor de streaming com proxy e acesso externo; PWA para iPhone |
| Nuvem | Cloudflare Workers + KV (Wrangler), Google Apps Script, AWS |
| IA | API do Gemini para tradução de legendas com contexto e glossário |
| Testes | Scripts Node para streaming, legendas e performance; testes nativos em Rust (cargo test) |

## Stack

TypeScript · React 19 · Tailwind · Vite · Rust · Tauri v2 · Node.js · FFmpeg · Cloudflare Workers · AniList GraphQL · Gemini API

## Autor

Charles Oliveira: desenvolvedor focado em automação, apps desktop e multiplataforma.
Disponível para projetos freelance.
