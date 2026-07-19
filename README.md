# 🎮 DarkClient - Cliente de Injeção para Minecraft

![Rust](https://img.shields.io/badge/Rust-1.95.0-orange.svg)
![Minecraft](https://img.shields.io/badge/Minecraft-26.1.2-green.svg)
![License](https://img.shields.io/badge/License-GNU%20GPL-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey.svg)
![Status](https://img.shields.io/badge/Status-Beta%20%2F%20Em%20testes-yellow.svg)

> [!WARNING]
> **Em fase de testes (beta).** Nem todos os módulos e opções estão estáveis ou funcionando corretamente ainda. Use por sua conta e risco.

Um cliente hackeado para Minecraft, construído em Rust, que utiliza JNI (Java Native Interface) para integração perfeita com o ambiente de execução Java do Minecraft. O DarkClient oferece uma arquitetura robusta para o desenvolvimento de modificações de jogos através da injeção dinâmica de bibliotecas.

### Versões do Minecraft compatíveis

- **Versões ofuscadas** (≤ 1.21.11): mapeamentos Mojmap incluídos (`mappings.json`, atualmente 1.21.10).
- **Compilações sem ofuscação** (26.1+): não são necessários mapeamentos — os nomes são resolvidos diretamente, as assinaturas dos métodos são obtidas por meio de reflexão JNI em tempo de execução. Última versão testada: **26.1.2**.

O processo de compilação detecta automaticamente qual modo usar em tempo de execução. Um único binário funciona em ambos os modos.

### Carregadores de Mods Suportados

O DarkClient funciona no **Minecraft vanilla**, no **Fabric** e no **Forge/NeoForge**. Ele descobre automaticamente o carregador de classes do jogo (`KnotClassLoader` para Fabric, `TransformingClassLoader` para Forge/NeoForge), então a injeção é independente do loader.

> [!NOTE]
> O suporte a Fabric e Forge/NeoForge exige uma compilação sem ofuscação (26.1+). Minecraft ofuscado sob um mod loader (nomes intermediary/SRG) não é suportado.

## 🖼️ Preview

![DarkClient GUI](assets/darkclient_gui.png)

## 🚀 Recursos

- **🔧 Injeção dinâmica de bibliotecas**: sistema de módulos hot-swap sem reiniciar o jogo
- **🎨 GUI multiplataforma**: interface do injector com egui
- **🖥️ ClickGUI in-game**: overlay egui com painéis arrastáveis por categoria, settings por módulo, listas com scroll e teclas rebindáveis
- **⌨️ Input em tempo real**: teclado/mouse para ligar/desligar módulos
- **🗺️ Sistema de mappings**: ofuscação automática — mappings inclusos para builds ofuscados; reflexão JNI para não ofuscados
- **📡 Camada de pacotes**: interceptação no pipeline Netty (JNI puro, sem JVMTI) — usada por Sem Queda e AntiKB
- **🔄 Arquitetura de módulos**: sistema extensível para novas features
- **💾 Config persistente**: keybinds, settings, módulos ativos e layout da GUI salvos entre injeções
- **🧩 Mod loaders**: vanilla, Fabric e Forge/NeoForge
- **📊 Logs**: sistema de logging para debug e monitoramento
- **🔒 Thread-safe**: arquitetura multithread com sincronização adequada

## 🏗️ Arquitetura

Workspace Cargo com cinco crates + helper `xtask`:

### **Protocol** (`protocol/`)
Contrato compartilhado entre injector e agent: endereço localhost e comandos tipados, definidos uma vez para as duas pontas não divergirem.

### **Injector** (`injector/`)
Ferramenta de injeção — GUI egui, modo `--tui` e modos headless `--list` / `--inject <pid>` — responsável por:
- Detectar processos (instâncias do Minecraft)
- Injetar a biblioteca no processo alvo (por plataforma, via trait)
- Monitorar status e reportar erros

### **Agent Loader** (`agent_loader/`)
Uma `cdylib` injetada na JVM. Ao carregar, oferece:
- Carregamento dinâmico e hot-reload do client
- Servidor TCP de comandos
- Monitor de saúde da JVM e ciclo de vida limpo do processo

### **Client Library** (`client/`)
Framework principal de modificação:
- Integração JNI com o runtime do Minecraft
- Sistema de módulos (combate, movimento, visual)
- Sistema de mappings para ofuscação
- ClickGUI in-game, input e eventos
- Camada de pacotes (`net/`) no pipeline Netty
- Config persistente de keybinds, settings e layout

### **Mapping Derive** (`mapping_derive/`)
Crate `proc-macro` com `#[derive(MappedObject)]` para wrappers de objetos JVM — gera helpers JNI para cada handle ficar fino e seguro.

## 📋 Pré-requisitos

- **Rust 1.95.0+** com Cargo
- **JDK 21+**
- **Minecraft Java Edition**

## ⬇️ Download

Se preferir binários prontos em vez de compilar:

1. Abra a aba **Actions** no GitHub.
2. Abra o último workflow.
3. Role até a seção **Artifacts**.
4. Baixe os binários da sua plataforma (**Linux** ou **Windows**).

Assim você usa sem esperar a compilação.

## 🛠️ Instalação e setup

### 1. Clonar o repositório
```bash
git clone https://github.com/TheDarkSword/DarkClient
cd darkclient
```

### 2. Compilar o projeto
```bash
cargo build --release
```

### 3. Preparar mappings
O framework usa mappings de ofuscação para interagir com o Minecraft:

#### Converter os mappings da Mojang com o script Python incluído
```bash
python conversion.py
```
#### Colocar o `mappings.json` resultante na raiz do projeto

## 🎮 Uso

### Início rápido

1. **Abrir o Injector**:
   ```bash
   cd target/release
   ./injector
   ```
> [!WARNING]
> `libagent_loader` e `libclient` **precisam** estar no **mesmo diretório** de onde você executa o injector.

2. **Iniciar o Minecraft** — dá para injetar já no menu; os módulos ficam idle até carregar um mundo

3. **Na GUI do Injector**:
- Clique em **Procurar** para detectar o processo do Minecraft
- Selecione e clique em **Injetar Client** para carregar o framework

4. **Usar módulos**:
- Ligue/desligue pelas keybinds
- Veja os arquivos de log para status e debug

### Desenvolvimento de módulos

Crie novos módulos implementando a trait `Module`:

```rust
use crate::module::{Module, ModuleData};

pub struct CustomModule {
   data: ModuleData,
   // Seus campos específicos
}

impl Module for CustomModule {
   fn get_module_data(&self) -> &ModuleData {
      &self.data
   }

   fn get_module_data_mut(&mut self) -> &mut ModuleData {
      &mut self.data
   }

   fn on_start(&self) -> anyhow::Result<()> {
      // Chamado quando o módulo é ativado.
      Ok(())
   }

   fn on_stop(&self) -> anyhow::Result<()> {
      // Chamado quando o módulo é desativado.
      Ok(())
   }

   fn on_tick(&self) -> anyhow::Result<()> {
      // Chamado a cada tick do jogo enquanto estiver ativo.
      Ok(())
   }
}
```

Registre em `register_modules()` em `client/src/lib.rs`. Módulos que precisam ler ou reescrever pacotes de rede também podem implementar o método opcional `handle_packet` — veja Sem Queda e AntiKB como exemplos.

```text
DarkClient/
├── 📁 protocol/             # Contrato IPC injector ⇆ agent
├── 📁 injector/             # Ferramenta de injeção (GUI / TUI / CLI)
├── 📁 agent_loader/         # cdylib injetada: servidor + ciclo de vida do client
├── 📁 client/               # Framework principal de modificação
│   └── 📁 src/
│       ├── 📄 lib.rs        # Pontos de entrada (initialize_client / cleanup_client)
│       ├── 📄 state.rs      # Estado global + mappings
│       ├── 📄 config.rs     # Config persistente (keybinds, settings, layout)
│       ├── 📁 mapping/      # Sistema de mappings (ofuscado + refletido)
│       ├── 📁 graphic/      # Overlay, hooks, input, camada de plataforma
│       ├── 📁 module/       # Framework de módulos + registry
│       └── 📁 net/          # Camada de pacotes Netty
├── 📁 mapping_derive/       # proc-macro: #[derive(MappedObject)]
├── 📁 xtask/                # Task runner do workspace (cargo xtask e2e)
├── 📄 mappings.json         # Mappings de ofuscação do Minecraft
├── 📄 conversion.py         # Utilitário de conversão de mappings
└── 📄 Cargo.toml            # Configuração do workspace
```

## 🔧 Configuração
### Arquivos
O DarkClient **não** grava nada em `.minecraft` — todos os arquivos ficam no diretório de onde o **injector** foi iniciado:
- `app.log` — log do injector
- `agent_loader.log` — log do agent loader
- `dark_client.log` — log do client
- `dark_client_config.json` — keybinds, settings, módulos ativos e layout da GUI

### Rede
Injector e agent se comunicam via TCP `127.0.0.1:7878`, definido uma vez na crate `protocol`:
```rust
// protocol/src/lib.rs
pub const SOCKET_ADDR: SocketAddr = SocketAddr::new(IpAddr::V4(Ipv4Addr::LOCALHOST), 7878);
```

## 🩹 Dependências patchadas

O DarkClient inclui uma **cópia patchada do [`ilhook`](https://crates.io/crates/ilhook)**
(a crate de inline-hook por trás do frame hook) em `vendor/ilhook`, ligada via
`[patch.crates-io]`. O `ilhook` upstream 2.3.0 tem um bug no Linux: o trampoline do hook é uma
alocação no heap que pode atravessar o limite de página, mas só uma página é marcada como
executável — cerca de 1 em 4 injeções terminava em `SIGSEGV` no código nativo.

> 📄 Relatório completo — causas, evidência de crash-log e a correção:
> [`docs/vendored-ilhook-fix.md`](docs/vendored-ilhook-fix.md)

## 🤝 Contribuindo
1. **Faça um fork** do repositório
2. **Crie** uma branch de feature (`git checkout -b feature/amazing-module`)
3. **Commit** das alterações (`git commit -am 'Add amazing module'`)
4. **Push** da branch (`git push origin feature/amazing-module`)
5. **Abra** um Pull Request

### Diretrizes de desenvolvimento
- Siga boas práticas Rust e use `cargo fmt`
- Documente módulos novos de forma clara
- Inclua tratamento adequado de erros e logging

## ⚠️ Aviso legal
Este projeto é destinado a fins educacionais e de pesquisa. Os usuários são responsáveis por cumprir:
- Termos de Serviço do Minecraft
- Diretrizes de Uso Comercial da Mojang
- Leis e regulamentos locais sobre modificações de jogos

## 📄 Licença
Este projeto está licenciado sob a GNU GPL — veja o arquivo [LICENSE](LICENSE) para detalhes.
