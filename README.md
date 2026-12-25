<p align="center"><img src="docs/logo.png" width="96" alt="SelrachAni"></p>

<h1 align="center">SelrachAni</h1>

<p align="center">
Plataforma de streaming multiplataforma de anime, filmes e séries.<br>
Apps para Windows, Android, iPhone e Fire TV, com dois backends serverless e legendas geradas por IA.
</p>

<p align="center"><img src="docs/inicio.jpg" alt="Tela inicial do SelrachAni no PC"></p>

> **Vitrine do projeto.** O SelrachAni é um projeto pessoal, de uso privado por um grupo fechado de usuários (cadastro só por convite), e o código-fonte não é público. Este repositório mostra o que ele faz e como foi construído.

---

## Visão geral

| Cliente | Tecnologia | Versão |
|---|---|---|
| **Windows** | Tauri 2 + React + Rust, player mpv embutido | 6.8 |
| **Android** | Tauri 2 Android + React + Rust + Kotlin nativo | 6.8 |
| **iPhone** | Web app instalável (PWA) | 6.8 |
| **Fire TV** | Tauri 2 (Android TV) + React + Kotlin/Media3 | 1.2 |

Os apps compartilham a mesma base em React/TypeScript. Boa parte dos serviços é idêntica entre PC e Android, e cada plataforma tem suas partes nativas.

## Destaques técnicos

**Player de vídeo próprio**
- **PC:** mpv embutido na janela do app, controlado por IPC, com interface própria em Lua. Um modo experimental compõe a página web por cima do vídeo (WebView2 DirectComposition), com forks modificados do wry e do tao.
- **Android:** Media3/ExoPlayer com fallback para LibVLC em formatos difíceis (HEVC 10-bit, XviD, legendas ASS), PiP e gestos. Se o decodificador do celular falhar, o player troca para o processador e continua do mesmo ponto.
- **[SSR](https://github.com/Selrach45/SSR), upscale próprio e de código aberto, para PC e Android:** redes neurais treinadas do zero em PyTorch e convertidas em shaders.
  - **No PC:** um modo para anime, com níveis Ultra, Médio e Baixo e traço Nítido, e outro para filmes e séries. No teste de fidelidade, supera o Anime4K em baixa resolução e em 1080p.
  - **No Android:** redes menores, em OpenGL ES 3, pensadas para rodar até em aparelho de entrada.
  - **Nos dois:** o player mede a placa de vídeo e baixa o nível sozinho quando ela não dá conta.
- **Áudio espacial:** convolução HRIR para fones nos dois apps. No Android usa FFT particionada em Kotlin, com uma ponte de áudio nativa Rust/JNI para o LibVLC.

**Backend serverless**
- **Catálogo (Cloudflare Workers + KV + Workers AI):** serve ~2.900 episódios armazenados no Google Drive, com identificação automática via AniList/MyAnimeList e reindexação incremental.
- **Criptografia própria:** AES-GCM nos nomes e AES-CTR parcial no conteúdo, desenhada para caber no limite de CPU do plano gratuito.
- **Contas e sincronização (AWS Lambda + API Gateway + DynamoDB, via SAM):** contas com scrypt e cadastro por convite de uso único, permissões por papel, e sincronização de progresso e listas entre aparelhos com merge por chave e proteção contra apagão em massa.

**Automação com IA**
- **Robô agendado:** acompanha o calendário de lançamentos (AniList), atende pedidos dos usuários, valida as faixas com ffprobe e publica no catálogo com barra de progresso nos apps.
- **Legendas em português com IA multimodal:** o Gemini recebe o áudio original, a legenda de referência e o contexto da obra (sinopse, personagens e glossário por título). Se falhar, um LLM no Cloudflare assume como reserva.

**Biblioteca e leitura**
- **Perfil unificado:** junta o que foi assistido em todas as fontes com a lista do AniList, sem repetir obras com nome em japonês e em inglês.
- **Leitor:** mangás e novels, com arquivos próprios em PDF e ZIP.

**Integrações e operação**
- **Integrações:** AniList (OAuth + GraphQL), TMDB, MangaDex e Discord (Rich Presence com OAuth PKCE).
- **Atualização automática:** dentro dos apps, distribuída por S3, com verificação SHA-256.
- **Estabilidade:** proteção contra travamento do WebView e telemetria de erros com remoção de segredos.
- **Segurança local:** o servidor interno do app de PC recusa pedidos vindos de sites de fora.
- **Desempenho:** tarefas longas na inicialização do PC caíram de 1,7 s para 0,2 s. A abertura do Android caiu de 57 s para 4 s.

### SSR em cenas reais

<p align="center"><img src="docs/ssr.jpg" alt="Comparação entre vídeo original, Anime4K e SSR em cenas de animes em 720p"></p>

Os shaders do PC, as redes do Android, as medidas e mais comparações estão no [repositório do SSR](https://github.com/Selrach45/SSR).

## Arquitetura

```mermaid
flowchart LR
    subgraph Clientes
        PC[Windows<br>Tauri + mpv]
        AND[Android<br>Tauri + Kotlin]
        TV[Fire TV<br>Tauri + Media3]
        IOS[iPhone<br>PWA]
    end
    Clientes --> CF[Catálogo e streaming<br>Cloudflare Workers + KV + AI]
    Clientes --> AWS[Contas e sincronização<br>AWS Lambda + DynamoDB]
    CF --> Drive[(Google Drive<br>conteúdo criptografado)]
    CF <--> Meta[AniList · MyAnimeList · TMDB]
    Robo[Robô de catálogo<br>Node.js + Gemini] --> Drive
    Robo --> CF
```

## Números

- **4 clientes:** Windows, Android, iPhone e Fire TV.
- **2 backends em nuvem:** Cloudflare e AWS.
- **~190 títulos e ~2.900 episódios** no catálogo.
- **Dezenas de versões publicadas** entre outubro e dezembro de 2026 (5.1 → 6.8).
- **Custo de infraestrutura:** planos gratuitos (Cloudflare Workers, AWS free tier, Gemini), mais o Google Drive.

## Stack

Rust · TypeScript · React · Vite · Tailwind · Tauri 2 · Kotlin · Media3/ExoPlayer · LibVLC · mpv · Lua · GLSL · PyTorch · OpenGL ES/EGL · Node.js · Cloudflare Workers/KV/Workers AI · AWS Lambda/DynamoDB/API Gateway/S3/SAM · Google Drive API · FFmpeg · Gemini API · AniList GraphQL · TMDB

## Autor

Charles Oliveira: desenvolvedor focado em automação, apps desktop e multiplataforma.
Disponível para projetos freelance.
