# Entrega e Detalhamento do Protótipo

Esta página reúne o que é preciso para **instalar, replicar e usar** o protótipo do FitoSfera entregue na
**release v1.0**, os **padrões de projeto** usados (com o código que os comprova) e um **resumo do que foi
entregue**, de como funciona e de como foi implementado. Os detalhes de cada parte estão nas páginas
[Visão Geral](Visão-Geral), [Detalhamento dos Módulos](Detalhamento-dos-Módulos),
[Diagrama de Implantação](Diagrama-de-Implantação), [Definição Tecnológica](Definição-Tecnológica) e
[Planejamento das Iterações](Planejamento-das-Iterações), e nos READMEs das pastas do repositório.

> **Resumo:** o FitoSfera é um app **Android** (React Native + Expo) que acompanha as plantas de cada jardim
> (sala, varanda, horta...). Um **sensor ESP32** mede temperatura, umidade do ar e luz e envia as leituras ao
> celular por **Bluetooth Low Energy (BLE)**. O app compara as leituras com as faixas ideais de cada espécie,
> soma a luz recebida no dia e **avisa por notificação** quando algo sai do ideal. Não há servidor: tudo fica no
> aparelho. Sem o sensor físico, o app funciona com um **sensor simulado**.

---

## Sumário

1. [Como usar o protótipo](#1-como-usar-o-protótipo)
   - [1.1 O que é preciso](#11-o-que-é-preciso)
   - [1.2 Caminho A: instalar o APK da release v1.0](#12-caminho-a-instalar-o-apk-da-release-v10)
   - [1.3 Caminho B: replicar a partir do código](#13-caminho-b-replicar-a-partir-do-código)
   - [1.4 Usar com o sensor real](#14-usar-com-o-sensor-real)
   - [1.5 Usar sem o sensor real](#15-usar-sem-o-sensor-real)
   - [1.6 Roteiro rápido de uso](#16-roteiro-rápido-de-uso)
   - [1.7 Problemas comuns](#17-problemas-comuns)
2. [Padrões de projeto](#2-padrões-de-projeto)
3. [O que é entregue, como funciona e como foi implementado](#3-o-que-é-entregue-como-funciona-e-como-foi-implementado)

---

## 1. Como usar o protótipo

### 1.1 O que é preciso

| Para... | Você precisa de |
| --- | --- |
| Só usar o app | Um celular **Android 7.0 ou superior** (mínimo do Expo SDK 57), com Bluetooth para usar o sensor |
| Usar com o sensor real | O celular acima + o sensor montado (ver [1.4](#14-usar-com-o-sensor-real)) + um carregador USB de 5 V / 1 A |
| Gerar o app a partir do código | **Node.js 22+**, **Git**, **JDK 17** e **Android SDK** (o Android Studio instala o SDK) |
| Gravar o firmware no ESP32 | **VS Code** com a extensão **PlatformIO** e um cabo USB de dados |

O app **não pede conta, login nem internet**. A única comunicação externa é com o sensor, por Bluetooth.

### 1.2 Caminho A: instalar o APK da release v1.0

É o jeito mais rápido, e é a versão entregue.

1. Abra a página da [release v1.0.0](https://github.com/lucasvilari/FitoSfera/releases/tag/v1.0.0).
2. Em **Assets**, baixe o arquivo `.apk` pelo navegador do celular.
3. Abra o arquivo e permita a instalação de **fontes desconhecidas** quando o Android pedir.
4. Abra o **FitoSfera**. Na primeira vez, o app pede permissão para **notificações**. Aceite, para receber os
   avisos de desvio.

O APK da release é um build de produção. Nele o app usa o **sensor Bluetooth** e não mostra o sensor simulado.
Sem sensor pareado, tudo funciona (cadastro, jardins, regas, colheitas, catálogo), mas as plantas aparecem como
**"sem dados"**. Para testar com leituras sem ter a placa, veja a [seção 1.5](#15-usar-sem-o-sensor-real).

### 1.3 Caminho B: replicar a partir do código

```bash
git clone https://github.com/lucasvilari/FitoSfera.git
cd FitoSfera
git checkout v1.0.0      # tag da release v1.0 (ou fique na branch main)
npm ci                   # instala as dependências exatas do package-lock.json
```

Confira se está tudo certo antes de seguir. São os mesmos passos do CI:

```bash
npm run typecheck        # tipos do app e dos testes
npm run validar-catalogo # valida o catálogo de espécies
npm test                 # testes de unidade e de tela
```

Escolha o modo de execução:

| Modo | Comando | Sensor | Bluetooth | Notificações |
| --- | --- | --- | --- | --- |
| **Development build** no celular (USB com depuração ativa) ou no emulador | `npm run android` | simulado por padrão | ✅ com `EXPO_PUBLIC_SENSOR=bluetooth` | ✅ |
| **APK de produção** gerado na máquina | ver abaixo | Bluetooth por padrão | ✅ | ✅ |
| **Expo Go** (QR code) | `npm start` | simulado | ❌ (código nativo) | ⚠️ sem garantia (sem tarefa de fundo) |
| **Prévia web** | `npm run web` | simulado | ❌ | ❌ |

O app escolhe o sensor pela variável `EXPO_PUBLIC_SENSOR`, lida no momento do build. Os valores aceitos são
`bluetooth`, `simulado` e `indisponivel`. Sem a variável, o desenvolvimento usa o simulado e a produção usa o
Bluetooth. A variável pode ficar num arquivo `.env` na raiz do projeto. Depois de mudar o valor, reinicie o Expo
com `--clear`.

**Gerar o APK de produção, igual ao da release:**

```bash
npx expo prebuild --platform android --clean   # gera a pasta android/ (ela não fica no Git)
cd android
./gradlew assembleRelease                      # no Windows: .\gradlew.bat assembleRelease
```

O APK sai em `android/app/build/outputs/apk/release/app-release.apk`. Copie-o para o celular e instale como no
[Caminho A](#12-caminho-a-instalar-o-apk-da-release-v10).

### 1.4 Usar com o sensor real

#### Montar o sensor

| Peça | Função |
| --- | --- |
| ESP32 DevKit V1 (ESP32-WROOM-32) | Microcontrolador com BLE |
| DHT11 (dado no GPIO18) | Temperatura e umidade do ar |
| BH1750 / módulo GY-302 (I2C: SDA = GPIO21, SCL = GPIO22, endereço 0x23) | Luminosidade em lux, até cerca de 120 mil lux |
| Protoboard, jumpers macho-macho e carregador USB de 5 V / 1 A | Montagem e alimentação |

A ligação fio a fio está em
[`firmware/intrucoes_montagem.md`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/firmware/intrucoes_montagem.md).
Alimente o sensor por um **carregador de tomada**. Power banks costumam se desligar sozinhos com o consumo baixo
do ESP32 (de 40 a 50 mA).

#### Gravar o firmware

```bash
cd firmware
pio run --target upload     # compila e grava (ou use o botão "Upload" do PlatformIO no VS Code)
pio device monitor          # opcional: o monitor serial deve listar "# I2C: 0x23"
```

As bibliotecas (DHT, BH1750, NimBLE) são baixadas sozinhas pelo `platformio.ini`. Depois de gravado, o ESP32
anuncia o nome **`FitoSfera`** e envia uma leitura **a cada minuto**.

#### Parear e associar ao jardim

1. Com o sensor ligado e perto do celular, abra o app. Na aba **Jardim**, toque no cartão **SENSOR DO AMBIENTE**
   e depois em **Parear novo sensor**. O mesmo caminho existe em **Ajustes → Parear sensor**.
2. Permita o **Bluetooth** (no Android 11 ou anterior, a **localização**).
3. O app procura por 15 s e lista os sensores do mais forte para o mais fraco, identificados pelo final do
   endereço (ex.: `FitoSfera · final 3C`). Toque no seu e espere a **primeira leitura**, que leva até 20 s.
4. De volta ao **Jardim**, no cartão do sensor, toque em **Usar FitoSfera · final XX**. Parear não associa o
   sensor sozinho, e cada jardim usa o seu próprio sensor.
5. Pronto: as plantas desse jardim passam a mostrar as condições atuais, e o app reconecta sozinho quando o
   sensor sai e volta ao alcance.

> O sensor aceita **um celular por vez**. Enquanto um celular estiver conectado, ele não aparece na busca de
> outros aparelhos.

**Modo de demonstração (apresentações):** quando o sensor só é ligado na hora de apresentar, a luz do dia fica
pequena. Toque **20 vezes seguidas** na aba **Ajustes**, com menos de 1,5 s entre os toques, para revelar o cartão
**Modo de demonstração**. O botão **Simular sol desde as 7h** preenche a luz de hoje até o ponto em que o sensor
começou a medir e mantém a luz que o sensor mediu de verdade. O modo vale até fechar o app.

### 1.5 Usar sem o sensor real

O **sensor simulado** gera leituras plausíveis de um ambiente doméstico, que variam ao longo do dia, a cada 5 s.
Ele usa o mesmo caminho do sensor real, inclusive o contador de luz acumulada. Há três formas de usá-lo:

| Forma | Como | Quando usar |
| --- | --- | --- |
| **Development build** | `npm run android` (o simulado é o padrão) | Experiência completa, com notificações |
| **APK com simulador** | `EXPO_PUBLIC_SENSOR=simulado` antes do `./gradlew assembleRelease` da [seção 1.3](#13-caminho-b-replicar-a-partir-do-código) (no PowerShell: `$env:EXPO_PUBLIC_SENSOR="simulado"`) | Instalar em qualquer celular sem precisar da placa |
| **Expo Go ou web** | `npm start` (QR code no Expo Go) ou `npm run web` | Ver telas e fluxos rapidamente (sem notificações) |

Com o simulador ativo:

1. No **Jardim**, abra o cartão do sensor e associe o **sensor simulado** ao jardim. Em **Ajustes**, o cartão
   **Sensor simulado · \<jardim\>** também oferece **Usar o simulador neste jardim**.
2. Em **Ajustes**, controle o cenário: **Tudo automático**, o atalho **Quente, seco e ensolarado** ou uma
   **combinação personalizada** de umidade, temperatura e luz (baixa, alta ou automática). Também dá para desligar
   o sensor, para ver o app sem conexão.
3. O **Relógio da simulação** (±1 hora, ±1 dia) adianta o tempo para ver as leituras mudarem e testar dados
   antigos, sem mudar a hora do celular.
4. **Simular sol desde as 7h** preenche a luz de hoje com sol forte, para testar o cartão "Luz de hoje" e o aviso
   de falta de luz.

Cada jardim tem o seu simulador, com cenário próprio. Esses controles **nunca aparecem** no build de produção
com o sensor Bluetooth.

### 1.6 Roteiro rápido de uso

| Ação | Caminho a partir do Jardim |
| --- | --- |
| Cadastrar planta | **Nova planta** → buscar a espécie (filtro por dificuldade) → aparência → apelido |
| Ver o detalhe e as condições | Tocar no vaso da planta |
| Registrar rega (hoje ou em outro dia) | Vaso → **Registrar rega** |
| Registrar colheita (frutíferas) | Vaso → formulário de colheita → **Registrar colheita** |
| Comparar rendimento | Vaso → **Comparar com outras plantas** |
| Editar ou excluir | Vaso → **Editar** / **Excluir** |
| Criar ou trocar de jardim | Cartão do jardim → escolher ou **Criar jardim** |
| Horário dos avisos | **Ajustes** → **Mudar o horário dos lembretes** (padrão: das 8h às 21h) |
| Atualizar as leituras | Puxar a tela do Jardim para baixo |

Tocar numa notificação abre direto o detalhe da planta citada.

### 1.7 Problemas comuns

| Sintoma | Causa provável e solução |
| --- | --- |
| "Esta versão do app não consegue usar o Bluetooth" | Você está no Expo Go ou na web. Use o APK ou `npm run android`. |
| O sensor não aparece na busca | Outro celular está conectado a ele, o Bluetooth está desligado ou o sensor está longe. Desconecte o outro aparelho e tente de novo. |
| Plantas sempre em "sem dados" | O jardim não tem sensor associado. Associe um sensor no cartão **SENSOR DO AMBIENTE**. |
| Nenhuma notificação com o app fechado | Permissão de notificação negada, aviso fora da janela de horário ou economia de bateria agressiva, que impede a tarefa de fundo (feita a cada ~15 min). |
| `npm run android` falha no build | Confira o JDK 17 e a variável `ANDROID_HOME`, e rode `npx expo prebuild --clean`. |

---

## 2. Padrões de projeto

O app segue a **arquitetura hexagonal (portas e adaptadores)** em camadas: `dominio` → `aplicacao` →
`infraestrutura` / `apresentacao`, com uma **raiz de composição** (`composicao`). O teste
[`arquitetura.test.ts`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/testes/unidade/arquitetura.test.ts) faz o
CI falhar se o domínio importar Expo, React Native, BLE ou AsyncStorage, ou se a aplicação ou a apresentação
importarem a infraestrutura.

| # | Padrão | Categoria | Onde está |
| --- | --- | --- | --- |
| 1 | Ports and Adapters + **Adapter** | Arquitetural / Estrutural | `SensorDeAmbiente` ← `SensorBluetooth`, `SensorSimulado`, `SensorIndisponivel`; `ClienteBle` ← `ClienteBlePlx` |
| 2 | **Factory** (Simple Factory) | Criacional | `escolherSensor`, `escolherNotificador`, `escolherToquesNaNotificacao`, `criarSensorBluetooth` |
| 3 | **Singleton** (por processo) | Criacional | A central Bluetooth em `criarSensorBluetooth` |
| 4 | **Decorator** | Estrutural | `SensorComCache`, `ArmazenamentoComMigracao` |
| 5 | **Null Object** | Comportamental | `SensorIndisponivel`, `NotificadorInativo`, `ToquesInativos` |
| 6 | **Observer** | Comportamental | `observarLeituras` / `observarConexao` da porta do sensor |
| 7 | **Strategy** | Comportamental | `EstimadorDeColheita`, `Relogio` |
| 8 | **Command** | Comportamental | As migrações (`Migracao`) executadas pelo `MigradorDoArmazenamento` |
| 9 | **Facade** | Estrutural | `AvaliadorDoJardim` |
| 10 | **Repository** + **Data Mapper** | Persistência | `Repositorio*AsyncStorage`, `MapeadorDePlanta`, `DecodificadorDoPacote` |
| 11 | **Injeção de dependência** + **Composition Root** | Arquitetural | `criarContainer` + `ProvedorDoAplicativo` |

### 2.1 Ports and Adapters + Adapter

**Problema:** o app precisava funcionar com a placa ESP32 (que ficou pronta depois do começo do
desenvolvimento), com um sensor simulado e sem sensor nenhum, sem que as regras de cuidado soubessem qual está
em uso.

**Solução:** o domínio declara a **porta**
[`SensorDeAmbiente`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/dominio/portas/SensorDeAmbiente.ts#L11)
e cada fonte de dados é um **adaptador** que a implementa:

- [`SensorBluetooth`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/SensorBluetooth.ts#L69)
  traduz o protocolo BLE do firmware (pacotes de 19 bytes em base64) para `Leitura`;
- [`SensorSimulado`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/SensorSimulado.ts#L51)
  gera as leituras localmente;
- [`SensorIndisponivel`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/SensorIndisponivel.ts#L9)
  nunca tem leitura.

A própria biblioteca BLE também fica atrás de um adaptador: a interface
[`ClienteBle`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/ClienteBle.ts#L49)
descreve só o que o sensor precisa, e
[`ClienteBlePlx`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/ClienteBlePlx.ts#L29)
é o **único arquivo** do projeto que importa a `react-native-ble-plx`. Os erros dela viram `FalhaBle`, sem o
vocabulário da biblioteca
([`ClassificadorDeErroBle.ts`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/ClassificadorDeErroBle.ts)).
O mesmo arranjo aparece no `Notificador` (`NotificadorExpo`) e nos repositórios.

```ts
// src/dominio/portas/SensorDeAmbiente.ts — o domínio só conhece isto
export interface SensorDeAmbiente {
  lerLeituraAtual(): Promise<Leitura | null>;
  aguardarLeitura(): Promise<Leitura | null>;
  observarLeituras(aoReceber: (leitura: Leitura) => void): CancelarObservacao;
  consultarEstadoDaConexao(): Promise<EstadoDaConexao>;
  observarConexao(aoMudar: (conexao: ConexaoDoSensor) => void): CancelarObservacao;
}
```

**Evidência de que funciona:** o sensor simulado permitiu construir o painel e as notificações antes de a placa
ficar pronta (Retrospectiva da Sprint I). Para acrescentar um sensor novo, basta criar uma classe e um `case` em
`escolherSensor`, sem mudar `aplicacao/` nem `apresentacao/`.

### 2.2 Factory

**Problema:** quem decide qual implementação usar depende do ambiente (variável `EXPO_PUBLIC_SENSOR`,
desenvolvimento ou produção, Android ou web, módulo nativo presente ou não). Espalhar essa decisão pelas telas
acoplaria tudo à infraestrutura.

**Solução:** funções-fábrica na raiz de composição devolvem a interface, nunca a classe concreta.

```ts
// src/composicao/escolherSensor.ts
export function escolherSensor(variavel, relogio, emDesenvolvimento = false, criarBluetooth = () => null): SensorDeAmbiente {
  switch (variavel?.trim().toLowerCase()) {
    case 'simulado':  return new SensorSimulado(relogio);
    case 'bluetooth': return criarBluetooth() ?? new SensorIndisponivel();
    case undefined:
    case '':          return emDesenvolvimento ? new SensorSimulado(relogio) : (criarBluetooth() ?? new SensorIndisponivel());
    default:          return new SensorIndisponivel();
  }
}
```

Fábricas no código:
[`escolherSensor`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/composicao/escolherSensor.ts),
[`escolherNotificador`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/composicao/escolherNotificador.ts)
(`NotificadorExpo` no Android, `NotificadorInativo` no resto),
[`escolherToquesNaNotificacao`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/composicao/escolherToquesNaNotificacao.ts)
e [`criarSensorBluetooth`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/composicao/criarSensorBluetooth.ts#L17),
que só carrega a biblioteca BLE (`require` sob demanda) quando o módulo nativo existe. Por isso o Expo Go, a web e
os testes nunca a importam. As fábricas são testadas em `testes/unidade/criarSensorBluetooth.test.ts` e
`sensores.test.ts`.

### 2.3 Singleton (por processo)

**Problema:** o app aberto e a tarefa de segundo plano montam cada um o seu container. Com duas centrais
Bluetooth, a tarefa tentaria uma segunda conexão com um sensor que, pelo firmware, aceita **uma só**, e ficaria
sem leitura.

**Solução:** a central é criada uma única vez por processo e reaproveitada:

```ts
// src/composicao/criarSensorBluetooth.ts
let centralDoProcesso: CentralDeSensoresBluetooth | null | undefined;

export function criarSensorBluetooth(armazenamento, relogio) {
  if (centralDoProcesso !== undefined) return centralDoProcesso;
  // ... carrega a biblioteca BLE só aqui ...
  centralDoProcesso = bluetoothDisponivel() ? new CentralDeSensoresBluetooth(/* ... */) : null;
  return centralDoProcesso;
}
```

### 2.4 Decorator

**Problema:** acrescentar comportamento (cache offline, contabilidade da luz, migração de dados) sem mexer no
protocolo BLE nem nos repositórios, e sem que quem usa perceba a diferença.

**Solução:** classes que implementam a **mesma interface** do objeto que envolvem:

- [`SensorComCache`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/SensorComCache.ts#L8)
  implementa `SensorDeAmbiente` e envolve outro `SensorDeAmbiente`. Cada leitura recebida é guardada no cache do
  jardim e tem a luz contabilizada. Se o sensor falha, ele devolve a **última leitura salva**: é isso que faz o app
  abrir com dados mesmo longe do sensor. Quem aplica o decorador é o
  [`FontesDosJardins`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/FontesDosJardins.ts#L30)
  (`new SensorComCache(sensor, this.leituras, idJardim, this.luz)`).
- [`ArmazenamentoComMigracao`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/persistencia/ArmazenamentoComMigracao.ts#L9)
  implementa `ArmazenamentoChaveValor` e envolve o AsyncStorage. Antes do primeiro `getItem`/`setItem`, ele roda
  as migrações de dados **uma única vez**. Os repositórios nem sabem que a migração existe.

```ts
// src/composicao/criarContainer.ts
const armazenamento = new ArmazenamentoComMigracao(AsyncStorage, new MigradorDoArmazenamento(AsyncStorage));
```

### 2.5 Null Object

**Problema:** sem sensor, sem notificação (web, testes) ou sem Bluetooth (Expo Go), o código teria que verificar
`null` em todo lugar, e um esquecimento derrubaria o app.

**Solução:** implementações que respeitam a interface mas não fazem nada, com um comportamento neutro e seguro:

- [`SensorIndisponivel`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/SensorIndisponivel.ts):
  nunca tem leitura, e as plantas ficam "sem dados". O app **nunca finge** ter leituras;
- [`NotificadorInativo`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/notificacoes/NotificadorInativo.ts):
  nunca obtém permissão, então o caso de uso de avisos para antes de avaliar;
- [`ToquesInativos`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/notificacoes/ToquesInativos.ts):
  não há toques em notificação para tratar.

### 2.6 Observer

**Problema:** o painel, o indicador de conexão e o cartão "Luz de hoje" precisam reagir assim que chega uma leitura
ou muda o estado da conexão, sem ficar consultando o sensor em laço.

**Solução:** a porta do sensor oferece assinaturas que devolvem a função de cancelamento:

```ts
observarLeituras(aoReceber: (leitura: Leitura) => void): CancelarObservacao;   // SensorDeAmbiente.ts, L23
observarConexao(aoMudar: (conexao: ConexaoDoSensor) => void): CancelarObservacao; // SensorDeAmbiente.ts, L26
```

Os casos de uso
[`ObterLeituraAtual.observar`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/aplicacao/casos-de-uso/ObterLeituraAtual.ts#L14)
e [`AcompanharConexaoDoSensor`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/aplicacao/casos-de-uso/AcompanharConexaoDoSensor.ts)
repassam a assinatura ao sensor **do jardim** em uso. As telas assinam ao abrir e cancelam ao sair. O indicador de
conexão muda na hora, sem polling. O `SensorComCache` só repassa uma leitura observada depois de contabilizar a
luz dela, para o cartão "Luz de hoje" nunca mostrar um total atrasado.

### 2.7 Strategy

**Problema:** algoritmos que podem variar, ou que precisam ser trocados nos testes, não devem ficar fixos em quem
os usa.

**Solução:**

- A porta [`EstimadorDeColheita`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/dominio/portas/EstimadorDeColheita.ts#L21)
  define *como estimar a próxima colheita*. A estratégia em uso,
  [`EstimadorDeColheitaPorCondicoes`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/dominio/regras/EstimadorDeColheitaPorCondicoes.ts#L14),
  ajusta o ciclo médio da espécie pelo tempo fora da faixa ideal. Ela é escolhida no container e pode ser trocada
  por outro modelo sem alterar a tela.
- A porta [`Relogio`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/dominio/portas/Relogio.ts) tem a
  estratégia real
  ([`RelogioDoSistema`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/tempo/RelogioDoSistema.ts))
  e a de teste ([`RelogioParado`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/testes/apoio/fakes.ts#L410)).
  Por isso regras que dependem da hora (meia-noite, dia/noite, janela de avisos) são testadas de forma
  determinística.

### 2.8 Command

**Problema:** cada mudança no formato dos dados gravados precisa ser aplicada em ordem, uma vez só, e poder ser
refeita se o app fechar no meio, sem apagar o jardim de quem já instalou o app.

**Solução:** cada migração é um objeto com `paraVersao` e `aplicar()`
([`migracoes.ts`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/persistencia/migracoes.ts)).
O [`MigradorDoArmazenamento`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/persistencia/MigradorDoArmazenamento.ts#L26)
executa, em sequência, só os comandos posteriores à versão gravada:

```ts
export const MIGRACOES: readonly Migracao[] = [
  MIGRACAO_PARA_VERSAO_1,
  criarMigracaoParaVersao2(new RepositorioDeEspeciesLocal()),
  { paraVersao: 3, aplicar: async () => undefined },
  criarMigracaoParaVersao4(new RepositorioDeEspeciesLocal()),
];
```

### 2.9 Facade

[`AvaliadorDoJardim`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/aplicacao/casos-de-uso/AvaliadorDoJardim.ts#L11)
esconde atrás de duas operações (`lerSensor` e `avaliar`) a orquestração entre o sensor do jardim, o catálogo, o
relógio e a regra de status. A lista do jardim (`ListarJardimVirtual`) e o detalhe (`ObterPlantaDoJardim`) usam a
mesma fachada, e por isso uma planta **nunca mostra um status diferente** na estante e no detalhe.

### 2.10 Repository + Data Mapper

- **Repository:** o domínio declara coleções como
  [`RepositorioDePlantas`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/dominio/portas/RepositorioDePlantas.ts),
  `RepositorioDeRegas`, `RepositorioDeColheitas` e `RepositorioDeJardins`. As implementações
  `*AsyncStorage` (ex.:
  [`RepositorioDePlantasAsyncStorage`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/persistencia/RepositorioDePlantasAsyncStorage.ts#L10))
  escondem as chaves, que ficam todas em `chaves.ts`, e o JSON. O catálogo de espécies segue a mesma ideia
  (`RepositorioDeEspeciesLocal`, que lê um JSON embutido).
- **Data Mapper:** [`MapeadorDePlanta`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/persistencia/MapeadorDePlanta.ts)
  converte `Planta` ⇄ `RegistroDePlanta` (`paraRegistro` / `deRegistro`, que recusa registros corrompidos sem
  quebrar o app), e o
  [`DecodificadorDoPacote`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/sensores/DecodificadorDoPacote.ts#L27)
  converte os bytes do firmware em medições. A conversão é testada com os pacotes de exemplo do README do firmware.

### 2.11 Injeção de dependência + Composition Root

**Problema:** React Native não tem um contêiner de injeção de dependência. Sem um lugar central, cada tela daria
`new` em classes concretas.

**Solução:** [`criarContainer`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/composicao/criarContainer.ts#L53)
é o **único** lugar que instancia as classes concretas e as injeta **pelo construtor** dos casos de uso, que
recebem só portas:

```ts
registrarRega:  new RegistrarRega(regas, gerador, relogio),
avaliarLeitura: new AvaliarLeitura(plantas, sensor, notificador, avisos, relogio, fontes, preferencias, { ... }),
```

O container chega às telas pelo contexto React
[`ProvedorDoAplicativo` / `useAplicativo`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/apresentacao/contextos/ContextoDoAplicativo.tsx#L35),
que também aceita um container **injetado**. É assim que os testes de tela rodam com fakes
(`criarContainerDeTeste` em `testes/apoio/fakes.ts`), sem Bluetooth nem AsyncStorage. Cada ação da pessoa é
uma classe de caso de uso com um método `executar` (`CadastrarPlanta`, `RegistrarRega`, `ExcluirPlanta`...), o
papel de *Application Service*.

### 2.12 Do planejado ao implementado

A página [Detalhamento dos Módulos](Detalhamento-dos-Módulos) registrou os padrões **planejados** antes da
implementação. Alguns mudaram de forma ao longo das sprints:

| Planejado | Implementado | Por quê |
| --- | --- | --- |
| Portas separadas `LeitorDeSensor` e `MonitorDeSensor` | Uma porta `SensorDeAmbiente`, com leitura pontual e observação | Todo adaptador precisava das duas coisas, e a separação não trazia ganho |
| `FabricaDeSensor` com registro de fontes | Fábrica `escolherSensor` + `FontesDosJardins`, que resolve o sensor de **cada jardim** | O app passou a ter vários jardins, cada um com o seu sensor |
| `AdaptadorSensorHttp` (Wi-Fi) | `SensorBluetooth` / `CentralDeSensoresBluetooth` (BLE) | O firmware adotou BLE: dispensa rede Wi-Fi e configuração de IP |
| Strategy `RegraDeCuidado` + `AvaliadorDeCuidados` | Funções puras em `dominio/regras` (`StatusDaPlanta`, `AvaliacaoDaLeitura`, `DesvioDaLeitura`) | As regras são comparações com faixas; funções puras ficaram mais simples de testar. A Strategy ficou no `EstimadorDeColheita` |

---

## 3. O que é entregue, como funciona e como foi implementado

### 3.1 O que é entregue

| Artefato | Onde |
| --- | --- |
| **App Android** (APK) | [Release v1.0.0](https://github.com/lucasvilari/FitoSfera/releases/tag/v1.0.0) |
| **Código-fonte do app** (TypeScript) | [`app/`](https://github.com/lucasvilari/FitoSfera/tree/v1.0.0/app) (rotas) e [`src/`](https://github.com/lucasvilari/FitoSfera/tree/v1.0.0/src) (camadas) |
| **Firmware do sensor** (C++/Arduino, PlatformIO) | [`firmware/`](https://github.com/lucasvilari/FitoSfera/tree/v1.0.0/firmware), com contrato BLE e guia de montagem |
| **Catálogo de espécies** | 33 espécies, com faixas de dia e de noite, meta diária de luz, rega, dificuldade e ciclo até a colheita ([`catalogo-plantas.json`](https://github.com/lucasvilari/FitoSfera/blob/v1.0.0/src/infraestrutura/catalogo/catalogo-plantas.json)) |
| **Testes automatizados** | [`testes/`](https://github.com/lucasvilari/FitoSfera/tree/v1.0.0/testes): mais de 1.200 testes de unidade e de tela, rodados no CI a cada pull request |
| **Documentação** | Esta wiki, o `README.md`, o `CONTRIBUTING.md` e os READMEs de `catalogo`, `persistencia`, `sensores`, `notificacoes` e `firmware` |

**Funcionalidades** (histórias do [Product Backlog](https://github.com/orgs/ES2-UFPI/projects/119)):

| Área | O que a pessoa consegue fazer |
| --- | --- |
| Jardins e estante | Criar vários jardins (sala, varanda...), cada um com o seu sensor, e ver as plantas numa estante com selo **ok / atenção / sem dados** |
| Cadastro | Buscar a espécie com autocomplete e filtro por **fácil / média / exigente**, escolher a aparência e dar um apelido; editar e excluir com confirmação |
| Condições do ambiente | Ver temperatura, umidade e luz atuais ao lado da faixa ideal, com destaque do que está fora e faixas noturnas à noite |
| Luz de hoje | Ver quanto da meta diária de luz (DLI) a planta já recebeu, com projeção para o dia e aviso de "dados incompletos" |
| Avisos | Receber notificação quando uma condição sai da faixa ou a planta vai fechar o dia com pouca luz, dentro da janela de horário escolhida e sem repetir o mesmo aviso |
| Regas | Registrar rega (hoje ou num dia passado), desfazer, ver o histórico e a próxima rega |
| Frutíferas | Ver o estágio (muda → colheita), a estimativa da próxima colheita, registrar colheitas em frutos ou gramas e comparar o rendimento entre plantas |
| Sensor | Parear por Bluetooth, ver o status da conexão, reconectar sozinho e usar a última leitura sem conexão |

### 3.2 Como funciona

```mermaid
flowchart LR
    subgraph HW["Sensor ESP32"]
        S1["DHT11<br/>temp. e umidade"]
        S2["BH1750<br/>luz"]
        FW["firmware<br/>pacote de 19 bytes a cada 1 min<br/>+ contador de luz acumulada"]
        S1 --> FW
        S2 --> FW
    end

    subgraph APP["App FitoSfera (Android)"]
        BLE["SensorBluetooth<br/>decodifica e confirma o pacote"]
        CACHE["SensorComCache<br/>guarda a leitura e soma a luz"]
        REG["Regras de domínio<br/>status, desvios, luz do dia, colheita"]
        UI["Telas<br/>estante, detalhe, Luz de hoje"]
        AV["AvaliarLeitura<br/>avisos sem repetição"]
        DB[("AsyncStorage<br/>plantas, regas, colheitas,<br/>leituras, luz, avisos")]
        BLE --> CACHE --> REG
        REG --> UI
        REG --> AV
        CACHE <--> DB
    end

    FW -- "BLE (notify)" --> BLE
    BLE -- "confirmação 02 seq" --> FW
    AV -- "notificação local" --> N["Android"]
```

1. **Medição:** o ESP32 mede a cada minuto e envia um pacote BLE com sequência, id do reinício, **luz acumulada
   desde que ligou**, temperatura, umidade e lux. O app confirma cada pacote (`02 seq`).
2. **Recepção:** o `SensorBluetooth` decodifica o pacote. O `SensorComCache` grava a leitura do jardim (até 24 h)
   e entrega a diferença do contador de luz ao `RegistroDeLuzRecebida`. Por isso a luz medida enquanto o
   celular estava **longe** entra na conta quando a conexão volta, sem contar a mesma luz duas vezes.
3. **Avaliação:** as regras comparam cada medição com as faixas que a planta **guardou no cadastro**, usando as
   noturnas das 18h às 6h, e calculam o status, os desvios e a luz do dia (de lux × minutos para DLI). Dia com
   reinício do sensor ou mais de 20 min sem contato fica marcado como **incompleto**.
4. **Avisos:** `AvaliarLeitura` roda na abertura do app, a cada minuto com o app aberto e a cada ~15 min com o
   app fechado (tarefa `expo-background-task`, registrada em `index.ts` antes do roteador). Ela notifica só
   desvios **novos** que persistem, dentro da janela de horário, e avisa a falta de luz a partir das 17h.
5. **Persistência:** tudo fica no AsyncStorage do aparelho, em chaves versionadas (`fitosfera:v4:...`), com
   **migração automática** dos dados de versões anteriores.

### 3.3 Como foi implementado

| Aspecto | Escolha |
| --- | --- |
| Stack | Expo SDK 57, React Native 0.86, Expo Router (rotas por arquivo em `app/`), TypeScript estrito |
| Bluetooth | `react-native-ble-plx` (exige development build ou APK; não roda no Expo Go) |
| Notificações e segundo plano | `expo-notifications` (canal `desvios`) + `expo-background-task` / `expo-task-manager` |
| Persistência | AsyncStorage atrás de repositórios, com schema versionado e migrações |
| Firmware | C++ sobre Arduino, PlatformIO, NimBLE, DHT e BH1750; um celular por vez |
| Testes | Jest + Testing Library: unidade (`testes/unidade`) e telas (`testes/telas`), com fakes das portas |
| Qualidade | CI no GitHub Actions (tipos, validação do catálogo e testes) obrigatório para o merge em `dev` e `main`; branches protegidas; revisão de pelo menos uma pessoa |
| Textos | Todo texto visível fica em `src/textos/index.ts`, e um teste impede texto solto nas telas e jargão técnico |
| Processo | Scrum em sprints, Conventional Commits em português e uma branch por issue (ver `CONTRIBUTING.md`) |

**Estrutura do código:**

```
app/                      rotas do Expo Router (finas, só delegam para as telas)
src/
├── dominio/              modelos, regras puras e portas (sem nenhuma dependência externa)
├── aplicacao/            casos de uso, um por ação da pessoa
├── infraestrutura/       adaptadores: sensores (BLE, simulado), persistência, catálogo, notificações, tempo
├── apresentacao/         telas, componentes, contexto e tema
├── composicao/           raiz de composição: escolhe e monta as implementações concretas
└── textos/               todos os textos do app
firmware/                 código do ESP32 e guia de montagem
testes/                   testes de unidade e de tela
```

**Limitações conhecidas da v1.0:**

- Distribuído só para **Android**. A web é apenas uma prévia de desenvolvimento.
- A conversão de lux para DLI usa o fator da luz do sol e erra mais com luz de LED ou lâmpada.
- O intervalo de ~15 min da tarefa de fundo é decidido pelo Android. Com economia de bateria agressiva, os avisos
  podem só sair ao abrir o app.
- O cadastro de planta por foto com IA (US16) ficou fora do escopo entregue.
