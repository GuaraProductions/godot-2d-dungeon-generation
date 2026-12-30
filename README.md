# Geração de Dungeons 2D no Godot com C++

> Extensão **GDExtension** em C++ para a **Godot Engine 4.8** (compatível com 4.5+) que fornece geração procedural de dungeons 2D combinando **Poisson Disk Sampling** para distribuição de salas e o **algoritmo de Prim (MST)** para conexão de corredores.

![Dungeon procedural gerada em C++](docs/media/dungeon.png)

## Sobre o Projeto

Este repositório é uma **tradução para C++ (via GDExtension / `godot-cpp`)** do projeto original em GDScript [**geracaoprocedural2d**](https://github.com/GuaraProductions/geracaoprocedural2d), levando o mesmo gerador procedural de dungeons 2D para código nativo com foco em alto desempenho.

O repositório também inclui o projeto de demonstração em [`geracaoprocedural2d/`](geracaoprocedural2d/) (contendo tanto a cena de teste em C++ quanto a versão original em GDScript para comparação lado a lado, com resultados registrados em [`teste-de-desempenho-resultado.txt`](teste-de-desempenho-resultado.txt)).

### Características Principais

- **Geração Procedural de Salas:** [`PoissonDiskSampling`](src/poisson_disk_sampling.cpp) distribui salas com espaçamento mínimo configurável.
- **Conexão de Corredores:** [`Primm2D`](src/primm2d.cpp) usa árvore geradora mínima (Prim) para conectar todas as salas e abrir automaticamente as portas entre salas e corredores adjacentes.
- **Arquitetura Modular:** Classes abstratas [`RoomGenerator`](src/room_generator.h) e [`CorridorGenerator`](src/corridor_generator.h) extensíveis para novos algoritmos.
- **Coleções de Salas e Corredores:** Recurso [`DungeonCollectionCpp`](src/dungeon_collection.h) para gerenciar múltiplas variações de `PackedScene`.
- **Documentação Integrada no Editor:** Arquivos XML em [`doc_classes/`](doc_classes/) embutidos no binário em builds `editor`/`template_debug` (acessíveis via **F1** no Editor da Godot).

## Classes Principais

| Classe | Código-fonte | Documentação XML | Função |
| --- | --- | --- | --- |
| `DungeonGenerator2D` | [`dungeon_generator_2d.h`](src/dungeon_generator_2d.h) / [`.cpp`](src/dungeon_generator_2d.cpp) | [`DungeonGenerator2D.xml`](doc_classes/DungeonGenerator2D.xml) | Orquestra a grade da dungeon, salas e corredores |
| `RoomGenerator` | [`room_generator.h`](src/room_generator.h) / [`.cpp`](src/room_generator.cpp) | [`RoomGenerator.xml`](doc_classes/RoomGenerator.xml) | Classe base abstrata para geradores de salas |
| `PoissonDiskSampling` | [`poisson_disk_sampling.h`](src/poisson_disk_sampling.h) / [`.cpp`](src/poisson_disk_sampling.cpp) | [`PoissonDiskSampling.xml`](doc_classes/PoissonDiskSampling.xml) | Distribuição de salas por Poisson Disk Sampling |
| `CorridorGenerator` | [`corridor_generator.h`](src/corridor_generator.h) / [`.cpp`](src/corridor_generator.cpp) | [`CorridorGenerator.xml`](doc_classes/CorridorGenerator.xml) | Classe base abstrata para geradores de corredores |
| `Primm2D` | [`primm2d.h`](src/primm2d.h) / [`.cpp`](src/primm2d.cpp) | [`Primm2D.xml`](doc_classes/Primm2D.xml) | Conexão de salas via algoritmo de Prim (MST) |
| `Dungeon2DCpp` | [`dungeon_2d.h`](src/dungeon_2d.h) / [`.cpp`](src/dungeon_2d.cpp) | [`Dungeon2DCpp.xml`](doc_classes/Dungeon2DCpp.xml) | Representa uma sala ou corredor com abertura de portas |
| `DungeonCollectionCpp` | [`dungeon_collection.h`](src/dungeon_collection.h) / [`.cpp`](src/dungeon_collection.cpp) | [`DungeonCollectionCpp.xml`](doc_classes/DungeonCollectionCpp.xml) | Recurso que agrupa cenas (`PackedScene`) de salas/corredores |
| `VectorMarker2DCpp` | [`vector_marker_2d.h`](src/vector_marker_2d.h) / [`.cpp`](src/vector_marker_2d.cpp) | [`VectorMarker2DCpp.xml`](doc_classes/VectorMarker2DCpp.xml) | Marcador direcional de portas (`Vector2i`) dentro de uma sala |

## Requisitos

- **Godot Engine:** 4.8 (compatibilidade mínima 4.5)
- **Compilador C++17:** GCC, Clang (Linux/macOS) ou MSVC (Windows)
- **Build:** **CMake** (3.17+) **ou** **SCons** + Python 3.6+

## Instalação e Compilação

### 1. Clone o repositório com submódulos

```bash
git clone --recursive https://github.com/GuaraProductions/godot-2d-dungeon-generation.git
cd godot-2d-dungeon-generation
```

Se já clonou sem `--recursive`:

```bash
git submodule update --init --recursive
```

### 2. Compile a extensão

**Opção A — CMake ([`CMakeLists.txt`](CMakeLists.txt)):**

```bash
# Build Debug (recomendado para testar no editor e rodar o projeto)
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DGODOTCPP_TARGET=template_debug
cmake --build build -j

# Build Release
cmake -B build-release -DCMAKE_BUILD_TYPE=Release -DGODOTCPP_TARGET=template_release
cmake --build build-release -j
```

**Opção B — SCons ([`SConstruct`](SConstruct)):**

```bash
# Build Debug
scons target=template_debug

# Build Release
scons target=template_release
```

Ambos os fluxos copiam automaticamente a biblioteca compilada para `geracaoprocedural2d/addons/godot2d-dungeon-generation/bin/<plataforma>/`, referenciada por [`godot2d-generation.gdextension`](geracaoprocedural2d/addons/godot2d-dungeon-generation/godot2d-generation.gdextension).

### 3. Execute o projeto de exemplo

1. Abra a **Godot 4.8**, clique em **Importar** e selecione [`geracaoprocedural2d/project.godot`](geracaoprocedural2d/project.godot).
2. Pressione **F5** para executar a cena principal [`dungeon_generator_2d.tscn`](geracaoprocedural2d/Teste/dungeon_generator_2d.tscn).
3. Use **WASD** ou as **Setas** para movimentar a [`FreeCam.tscn`](geracaoprocedural2d/Teste/FreeCam/FreeCam.tscn) pela dungeon gerada.

## Como Usar em Outro Projeto

1. Copie a pasta [`geracaoprocedural2d/addons/godot2d-dungeon-generation/`](geracaoprocedural2d/addons/godot2d-dungeon-generation/) (com os binários compilados em `bin/`) para o `addons/` do seu projeto Godot.
2. Monte uma cena com a hierarquia:
   ```text
   DungeonGenerator2D (DungeonGenerator2D)
   ├── PoissonDiskSampling (PoissonDiskSampling)
   └── Primm2D (Primm2D)
   ```
3. Configure no Inspetor do `DungeonGenerator2D`:
   - `dungeon_size` (ex.: `Vector2i(50, 50)`) e `room_size` (ex.: `Vector2i(320, 320)`)
   - `on_ready = true`
   - `room_generator` apontando para o nó `PoissonDiskSampling` e `corridor_generator` para o `Primm2D`
   - `room_collection` e `corridor_collection` usando recursos `DungeonCollectionCpp` com cenas raiz `Dungeon2DCpp` contendo filhos `VectorMarker2DCpp` para cada direção de porta (`(0, -1)`, `(0, 1)`, `(-1, 0)`, `(1, 0)`).

## Estrutura do Projeto

- [`src/`](src/) — Código-fonte C++ da extensão e registro de tipos ([`register_types.cpp`](src/register_types.cpp))
- [`doc_classes/`](doc_classes/) — Documentação XML das classes expostas ao Editor da Godot
- [`geracaoprocedural2d/`](geracaoprocedural2d/) — Projeto Godot 4.8 de demonstração:
  - [`addons/godot2d-dungeon-generation/godot2d-generation.gdextension`](geracaoprocedural2d/addons/godot2d-dungeon-generation/godot2d-generation.gdextension) — Manifesto da extensão
  - [`Teste/dungeon_generator_2d.tscn`](geracaoprocedural2d/Teste/dungeon_generator_2d.tscn) — Cena de teste da extensão em C++
  - [`Teste/GeradorDungeon2D/GeradorDungeon2DTest.tscn`](geracaoprocedural2d/Teste/GeradorDungeon2D/GeradorDungeon2DTest.tscn) — Cena equivalente em GDScript
- [`CMakeLists.txt`](CMakeLists.txt) e [`SConstruct`](SConstruct) — Scripts de compilação
- [`teste-de-desempenho-resultado.txt`](teste-de-desempenho-resultado.txt) — Comparativo de desempenho

## Licença

Este projeto está licenciado sob a licença MIT — veja [`LICENSE`](LICENSE) e [`ORIGINAL_LICENSE.md`](ORIGINAL_LICENSE.md) para detalhes.
