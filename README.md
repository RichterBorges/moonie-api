<div align="center">

# 🌙 Moonie API — Mods Fabric em Lua

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-22+-green?style=for-the-badge&logo=node.js" alt="Node.js">
  <img src="https://img.shields.io/badge/Lua-5.1+-blue?style=for-the-badge&logo=lua" alt="Lua">
  <img src="https://img.shields.io/badge/Fabric-Minecraft-orange?style=for-the-badge&logo=minecraft" alt="Fabric">
  <img src="https://img.shields.io/badge/Gradle-9.1+-brightgreen?style=for-the-badge&logo=gradle" alt="Gradle">
  <img src="https://img.shields.io/badge/Windows-11+-0078d6?style=for-the-badge&logo=windows" alt="Windows 11">
  <img src="https://img.shields.io/badge/License-ISC-blue?style=for-the-badge" alt="License">
</p>

<h3>🌙 API RESTful experimental para executar scripts Lua e gerar projetos Fabric</h3>

<p><em>Inspirado no LOVE2D/Moonie • Execução experimental de testes Lua • Geração experimental de projetos Fabric</em></p>

</div>

---

## 🎯 O que é a Moonie API?

A **Moonie API** é uma API RESTful experimental. Ela executa scripts Lua de teste num Worker do Node.js com limites de tempo e do heap do V8, mas o Worker não isola o processo nem é uma fronteira de segurança. Também pode gerar a estrutura inicial de um projeto Fabric com uma bridge Java/Lua.

### Por que Lua?
- **Simplicidade**: Sintaxe limpa, curva de aprendizado suave
- **Produtividade**: Menos boilerplate, hot-reload em desenvolvimento
- **Acessibilidade**: Reduz a barreira de entrada para modding
- **Execução de testes**: Scripts de teste rodam em Worker Thread com timeout e limites parciais de recursos. A validação de funções é heurística, não constitui isolamento seguro e não protege a bridge gerada dentro do Minecraft.

### O que a Moonie API faz
1. **Executa scripts Lua de teste** em Worker com timeout e limite do heap V8; isso não deve ser usado como sandbox para código não confiável
2. **Simula bindings** de jogador, mundo e itens nos endpoints de teste; eles não controlam uma instância Minecraft ativa
3. **Gera e compila projetos Fabric** para as versões suportadas, produzindo `.jar` que podem ser baixados pela API
4. **Suporta Minecraft 1.20.4 (Java 17) e 1.21.1 (Java 21)**, validados em servidores dedicados Fabric limpos

Nos mods gerados, a bridge já oferece um subconjunto de interações de jogador, mundo e itens, eventos de gameplay, timers, armazenamento persistente por mundo/mod (`moonie.storage`) e recursos básicos de cliente. Isso ainda não cobre a maior parte do Fabric API.

## Progresso da alternativa ao Fabric API

Progresso funcional estimado:

<p align="center"><img src="https://img.shields.io/badge/Progresso-6%25%20%5B%E2%96%88%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%5D-30363D?style=for-the-badge&labelColor=8957E5" alt="Progresso estimado: 6%"></p>

A barra representa uma estimativa de escopo, não uma medida de cobertura de testes ou de esforço. O Fabric API reúne muitos módulos; a Moonie hoje oferece apenas bindings iniciais para alguns deles.

### Já existe

- Bridge que carrega scripts Lua como recursos de um mod Fabric gerado.
- Bindings básicos de jogador, mundo, itens, comandos, timers e eventos de gameplay, incluindo leitura e alteração de propriedades de estados de bloco; também permite consultar e remover entidades por dimensão carregada, consultar blocos e criar entidades em dimensões selecionadas.
- `moonie.storage` com persistência NBT isolada por mod e mundo.
- API básica de teclado e HUD no cliente.
- Compilação e smoke tests em servidores dedicados Minecraft 1.20.4 e 1.21.1.

### A fazer

- **Registro de conteúdo:** criar blocos, itens, entidades, block entities, efeitos e outros conteúdos registráveis diretamente em Lua.
- **Interação com o jogo:** ampliar eventos e bindings de jogadores, inventários, entidades, comandos, permissões e ciclo de vida.
- **Cliente e networking:** ampliar renderização, telas, keybindings, recursos e comunicação/sincronização entre cliente e servidor.
- **Dados e recursos:** expor receitas, tags, loot tables, geração de dados, recursos e outros sistemas usados por mods.
- **Arquitetura e compatibilidade:** dividir os bindings por módulos, manter adaptadores por versão de Minecraft/Fabric e permitir declarar dependências entre mods.
- **Validação:** criar testes de integração para cada área nos lados cliente e servidor e em cada versão suportada.
- **Documentação:** completar a referência por módulo, exemplos Lua funcionais e guias de compatibilidade e migração.

O objetivo é deixar o autor de mods escrever Lua; a bridge e os adaptadores Java continuam necessários para integrar com a JVM e com as APIs versionadas do Fabric. Até os itens acima serem implementados e validados, a Moonie é experimental e não substitui o Fabric API.

## Escopo pretendido da versão 1.0

A versão 1.0 será uma ferramenta local ou autohospedada para desenvolvedores, não um serviço público multiusuário para executar código Lua arbitrário.

- Use os endpoints de execução apenas com scripts em que você confia. Worker, timeout, limite de heap e validação heurística não formam uma fronteira de segurança.
- A API escuta em `127.0.0.1` por padrão. Para escutar em outro endereço, configure `API_KEY`; as rotas `/api` exigirão `Authorization: Bearer <API_KEY>`. A chave controla acesso, mas não isola scripts Lua.
- A simulação dos endpoints de teste é separada do Minecraft real. Os bindings disponíveis no mod Fabric gerado são os descritos na documentação; não presuma que toda função simulada exista no mod.
- O suporte de geração foi validado para Minecraft 1.20.4 com Java 17 e Minecraft 1.21.1 com Java 21.
- `npm run test:server` compila e inicia servidores Fabric limpos em Docker para cada versão declarada e exercita clima, blocos e criação de entidades. Isso não substitui um teste visual do cliente; as funções de crafting e configuração continuam indisponíveis no mod gerado.

### Lua como linguagem de autoria

Quem cria mods escreve somente Lua. O Fabric exige um entrypoint Java; o gerador cria essa classe de integração internamente, enquanto o script permanece em `src/main/resources/lua/script.lua` dentro do JAR e é carregado pelo LuaJ em tempo de execução. O serviço HTTP da Moonie continua sendo Node.js; o JAR produzido é o mod Fabric, não uma reimplementação Java da API HTTP.

---

## 🚀 Início Rápido (3 passos)

```bash
# 1. Clone o repositório
git clone https://github.com/RichterBorges/moonie-api.git
cd moonie-api

# 2. Instale as dependências do projeto
npm run setup

# Requisito para compilar o mod Fabric gerado: Docker Engine em execução

# 3. Inicie a API
npm run dev
```

Por padrão, use a API local em `http://127.0.0.1:3080`. Mesmo com `API_KEY`, não exponha os endpoints de execução à internet nem os use para executar scripts de terceiros: autenticação não substitui isolamento de segurança.

A compilação sempre executa em ambiente Docker com Gradle 9.1 e JDK 21; não é necessário instalar ou executar Gradle/JDK no host. O JAR resultante define a versão Java exigida pelo Minecraft selecionado. Ao executar a API diretamente no host, mantenha Docker Desktop e o Docker Engine iniciados. A primeira compilação pode demorar enquanto a imagem e as dependências do Gradle são baixadas.

### Docker

Configure uma chave forte em `.env` (copie `.env.example` como ponto de partida) e execute o container com a porta publicada somente em loopback:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
# Coloque o valor gerado em API_KEY no arquivo .env
docker build -t moonie-api .
docker run --rm -p 127.0.0.1:3080:3080 --env-file .env -e HOST=0.0.0.0 \
  -v moonie-uploads:/app/uploads/mods moonie-api
```

O container exige uma `API_KEY` com pelo menos 32 bytes porque precisa escutar em `0.0.0.0` dentro da rede Docker. Envie-a como `Authorization: Bearer <API_KEY>` em cada requisição. A rota `GET /api/mods/:id/fabric-jar` baixa o JAR compilado. O arquivo fica no host do serviço até ser baixado.

### Endpoints Fabric

- `POST /api/mods/:id/compile-fabric` - Gerar e compilar um mod Fabric
- `GET /api/mods/:id/fabric-jar` - Baixar o JAR compilado

Consulte [CONTRIBUTING.md](./CONTRIBUTING.md) para validar mudanças, [SECURITY.md](./SECURITY.md) para os limites e a forma de reportar problemas, e [CHANGELOG.md](./CHANGELOG.md) para o estado da preparação da versão 1.0.
