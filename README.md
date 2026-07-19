# rmcp-rust

Um servidor **Model Context Protocol (MCP)** minimalista escrito em Rust, com um contador thread-safe e uma ferramenta de echo — ótimo ponto de partida para criar seus próprios servidores MCP.

---

## O que é MCP?

O [Model Context Protocol (MCP)](https://modelcontextprotocol.io) é um padrão aberto que permite que modelos de IA (como o Claude) interajam com ferramentas externas e fontes de dados de forma estruturada. Um servidor MCP expõe **ferramentas (tools)** que um cliente de IA pode descobrir e chamar.

---

## Funcionalidades

| Tool | Descrição |
|---|---|
| `increment` | Incrementa o contador compartilhado em 1 e retorna o novo valor |
| `decrement` | Decrementa o contador compartilhado em 1 e retorna o novo valor |
| `get_value` | Retorna o valor atual do contador sem modificá-lo |
| `echo` | Retorna uma mensagem de saudação estática |

- **Estado thread-safe** — o contador utiliza `Arc<Mutex<i32>>`, seguro para acesso concorrente
- **Transporte via stdio** — comunica-se por stdin/stdout, compatível com clientes MCP (ex.: Claude Desktop, VS Code Copilot)
- **Protocolo MCP v2024-11-05**

---

## Tecnologias

| Tecnologia | Uso |
|---|---|
| [Rust](https://www.rust-lang.org/) (edition 2024) | Linguagem de sistemas com segurança de memória e suporte a async |
| [rmcp](https://crates.io/crates/rmcp) | SDK oficial em Rust para o Model Context Protocol |
| [Tokio](https://tokio.rs/) | Runtime assíncrono |
| [Serde / serde_json](https://serde.rs/) | Serialização e desserialização de JSON |

---

## Pré-requisitos

- [Rust](https://rustup.rs/) (stable, compatível com edition 2024 — 1.85+)

---

## Como Rodar

### Compilar e executar

```bash
cargo run
```

O servidor inicia e aguarda mensagens MCP via **stdin/stdout**.

### Gerar binário de release

```bash
cargo build --release
# binário gerado em ./target/release/rmcp-rust
```

---

## Conectando a um Cliente MCP

### Claude Desktop

Adicione ao seu `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "rmcp-rust": {
      "command": "/caminho/absoluto/target/release/rmcp-rust"
    }
  }
}
```

### VS Code (GitHub Copilot)

Adicione ao `.vscode/mcp.json` ou nas configurações do usuário:

```json
{
  "servers": {
    "rmcp-rust": {
      "type": "stdio",
      "command": "/caminho/absoluto/target/release/rmcp-rust"
    }
  }
}
```

---

## Estrutura do Projeto

```
rmcp-rust/
├── src/
│   └── main.rs       # Definição do servidor e implementação das tools
├── Cargo.toml        # Dependências
└── Cargo.lock
```

---

## Como Funciona

O servidor é definido como uma struct (`HelloWorld`) que mantém o estado compartilhado do contador. A macro `#[tool]` da crate `rmcp` registra automaticamente cada método anotado como uma tool MCP, cuidando da geração de schema JSON e do protocolo de comunicação.

```rust
#[tool(description = "Increments the counter and returns the current value.")]
async fn increment(&self) -> Result<CallToolResult, Error> { ... }
```

O servidor é servido via stdio com:

```rust
let service = HelloWorld::new().serve(stdio()).await?;
service.waiting().await?;
```

---

## Licença

MIT
