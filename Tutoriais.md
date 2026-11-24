## 1. Preparação do ambiente de trabalho

Pré-requisitos:
https://github.com/lucasvilari/FitoSfera/wiki/_new
- **Node.js 20 ou superior** — confira com `node -v`.
- **Editor de código** (utilizado: VS Code).
- **Celular Android com o app Expo Go** instalado (Play Store), na **mesma rede Wi-Fi** do
  computador que executará a build: é assim que o app carrega durante o desenvolvimento sem precisar gerar um APK a
  cada mudança.
- **Git** configurado e acesso ao repositório do projeto.

Passo a passo para recriar o projeto:

```bash
# 1. Cria o projeto a partir do template em branco com TypeScript
npm create expo@latest fitosfera-pratica -- --template blank-typescript
cd fitosfera-pratica

# 2. Instala as bibliotecas que o FitoSfera vai usar
npm install @react-native-async-storage/async-storage \
  expo-notifications expo-background-task expo-task-manager \
  expo-router react-native-svg

# 3. Sobe o servidor de desenvolvimento
npx expo start
```

Abra o app **Expo Go** no celular e leia o QR code que aparece no terminal. Qualquer alteração
salva no código recarrega sozinha no aparelho.

Comandos úteis para o dia a dia:

| Comando | O que faz |
|---|---|
| `npx expo start` | Sobe o servidor de desenvolvimento |
| `npx tsc --noEmit` | Checa os tipos do projeto sem gerar arquivos (TypeScript em modo estrito) |
| `npx jest` | Roda os testes de unidade (depois de instalar `jest` e `ts-jest`) |

Não é preciso nenhuma chave de API nem variável de ambiente: o FitoSfera não depende de
serviço externo além do sensor, consultado por HTTP dentro da própria rede local.

---

## 2. Exemplos (how to)

### 2.1 Básico

Uma tela com estado, mais próxima do que o app vai precisar:

```tsx
import { useState } from 'react';
import { View, Text, Pressable, StyleSheet } from 'react-native';

export default function TelaDeTreino() {
  const [regada, setRegada] = useState(false);

  return (
    <View style={estilos.container}>
      <Text style={estilos.titulo}>Samambaia da varanda</Text>
      <Text>{regada ? 'Regada hoje ✅' : 'Ainda não foi regada'}</Text>
      <Pressable style={estilos.botao} onPress={() => setRegada(true)}>
        <Text style={estilos.textoBotao}>Reguei agora</Text>
      </Pressable>
    </View>
  );
}

const estilos = StyleSheet.create({
  container: { flex: 1, alignItems: 'center', justifyContent: 'center', gap: 12 },
  titulo: { fontSize: 20, fontWeight: 'bold' },
  botao: { backgroundColor: '#2f7a3c', padding: 12, borderRadius: 8 },
  textoBotao: { color: 'white', fontWeight: 'bold' },
});
```

Isso já cobre os três blocos que toda tela do app vai usar: estado local (`useState`), evento de
toque e estilo.

### 2.2 Persistência

**Local (usada no FitoSfera):** o app vai guardar tudo no próprio aparelho com AsyncStorage, sem
servidor nem conta de usuário.

```ts
import AsyncStorage from '@react-native-async-storage/async-storage';

const CHAVE = '@tutorial/plantas';

async function salvarPlantas(plantas: string[]): Promise<void> {
  await AsyncStorage.setItem(CHAVE, JSON.stringify(plantas));
}

async function carregarPlantas(): Promise<string[]> {
  const bruto = await AsyncStorage.getItem(CHAVE);
  return bruto ? JSON.parse(bruto) : [];
}
```

**Em servidor (fora do escopo do FitoSfera):** a arquitetura do projeto foi definida
deliberadamente **sem back-end** (ver [Visão Geral](Visão-Geral)), então não há persistência
remota a implementar. Fica como exercício de cultura geral, caso algum integrante nunca tenha
feito isso: suba uma API fake local com [`json-server`](https://github.com/typicode/json-server)
e grave nela a partir do celular.

```bash
npm install -g json-server
echo '{"plantas": []}' > db.json
json-server --watch db.json --port 3001 --host 0.0.0.0
```

```ts
// No celular, troque localhost pelo IP da máquina na rede local (ex.: 192.168.0.10)
async function salvarNoServidor(nome: string) {
  await fetch('http://192.168.0.10:3001/plantas', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ nome }),
  });
}
```

### 2.3 Comunicação com servidor (aplicação central)

O único ponto de rede do FitoSfera é a leitura do sensor ambiental por HTTP: o "servidor" aqui
é o firmware do próprio dispositivo (ver [Diagrama de Implantação](Diagrama-de-Implantação)),
não uma nuvem. Como o hardware ainda não existe, o treino é consumir um endpoint que devolve o
mesmo formato definido:

```bash
# simula o dispositivo com json-server, devolvendo sempre a mesma leitura
echo '{"leituras": [{"idSensor": "horta-varanda-01", "umidadeRelativa": 58.4, "temperatura": 23.1, "luminosidade": 8200, "medidoEm": "2026-09-07T14:32:00Z"}]}' > sensor.json
json-server --watch sensor.json --port 3002 --host 0.0.0.0
```

```ts
async function lerSensor(idSensor: string) {
  const controlador = new AbortController();
  const tempoLimite = setTimeout(() => controlador.abort(), 5000);

  try {
    const resposta = await fetch(
      `http://192.168.0.10:3002/leituras?idSensor=${idSensor}`,
      { signal: controlador.signal },
    );
    if (!resposta.ok) throw new Error(`Dispositivo respondeu ${resposta.status}`);
    return await resposta.json();
  } finally {
    clearTimeout(tempoLimite);
  }
}
```

Vale treinar também o caminho de erro: desligue o `json-server` e veja o app lidar com a falha
(timeout, sem rede) sem travar a tela, que é exatamente o que a porta `LeitorDeSensor` vai exigir de
qualquer adaptador.

### 2.4 Tecnologia específica do FitoSfera: notificações e tarefa em segundo plano

Notificação local (lembrete de rega):

```ts
import * as Notifications from 'expo-notifications';

async function agendarLembrete() {
  const permissao = await Notifications.requestPermissionsAsync();
  if (!permissao.granted) return;

  await Notifications.scheduleNotificationAsync({
    content: { title: 'Regar planta', body: 'A samambaia da varanda precisa de água.' },
    trigger: { seconds: 10 },
  });
}
```

> **Atenção:** desde o SDK 53, importar `expo-notifications` estaticamente derruba o app dentro
> do **Expo Go**. No treino, chame o `import()` de forma dinâmica (`await import('expo-notifications')`)
> e só use notificações de fato num *development build* (`npx expo run:android`).

Tarefa periódica em segundo plano (o FitoSfera vai reavaliar o jardim a cada 180 minutos):

```ts
import * as TaskManager from 'expo-task-manager';
import * as BackgroundTask from 'expo-background-task';

const NOME_DA_TAREFA = 'verificacao-periodica';

TaskManager.defineTask(NOME_DA_TAREFA, async () => {
  console.log('Verificação rodando em segundo plano');
  return BackgroundTask.BackgroundTaskResult.Success;
});

async function registrarTarefa() {
  await BackgroundTask.registerTaskAsync(NOME_DA_TAREFA, {
    minimumInterval: 60 * 3, // minutos
  });
}
```

Assim como as notificações, essa tarefa só é agendada de verdade pelo Android num
*development build*.

---

## Vídeos da equipe

| Integrante | Tema do vídeo | Link |
| --- | --- | --- |
| Lucas Vilarinho | Básico | [Youtube](https://youtu.be/L1E4f_PPvKw) |
| Felipe Gabriel | Persistência | [Youtube](https://youtu.be/ggH6HvC7dDc) |
| Matheus Carneiro | Comunicação | [Youtube](https://youtu.be/u0Vlfxf3L2I) |
| Gabriel Araújo | Notificações e Segundo Plano | [Youtube](https://youtu.be/77ktdBD7-HM) |

---

## Para aprofundar

- [Documentação do Expo](https://docs.expo.dev/)
- [React Native — Guia oficial](https://reactnative.dev/docs/getting-started)
- [AsyncStorage](https://react-native-async-storage.github.io/async-storage/)
- [expo-notifications](https://docs.expo.dev/versions/latest/sdk/notifications/)
- [expo-background-task](https://docs.expo.dev/versions/latest/sdk/background-task/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)