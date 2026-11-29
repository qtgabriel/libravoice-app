# LibraVoice

App de tradução bilateral **PT-BR ⇄ Libras**.

- **Texto → Libras**: o texto pode ser digitado **ou falado** (pt-BR). O FastAPI devolve a
  sequência de vídeos/sinais. No modo voz, os trechos reconhecidos são acumulados e a API só é
  chamada quando o usuário toca no botão de parar a gravação.
- **Libras → Texto**: o celular detecta os 21 pontos da mão **no próprio aparelho** com MediaPipe
  HandLandmarker (VisionCamera v5 + um módulo Nitro local). Só os landmarks vão para o FastAPI,
  que devolve tokens de letra/palavra e o app monta a frase. Após alguns segundos sem sinal, o app
  fala a palavra traduzida usando TTS.

## Stack

- Expo SDK 58 / React Native 0.88 / Expo Router
- VisionCamera **v5** + `react-native-vision-camera-worklets` (frame output)
- `react-native-nitro-modules` + módulo local [`modules/hand-landmarks`](modules/hand-landmarks)
- iOS: MediaPipeTasksVision (pod) · Android: `com.google.mediapipe:tasks-vision`
- `hand_landmarker.task` empacotado no app (iOS e Android)
- `expo-video` para os vídeos dos sinais
- `expo-speech-recognition` para reconhecimento de voz (pt-BR) e `expo-speech` para TTS
- `expo-device` para escolher o endereço correto da API no emulador Android
- Plugin local [`plugins/withUfscVideoTrust.js`](plugins/withUfscVideoTrust.js) para a cadeia
  TLS dos vídeos da UFSC

> Comandos de instalação, build nativo, SDK do Android, rede e troubleshooting:
> **[BUILD.md](BUILD.md)**.

## Comandos rápidos

```bash
npm ci                    # instala exatamente o package-lock.json
npx tsc --noEmit          # typecheck
npx expo start --dev-client
npx expo run:ios --device     # iPhone físico
npx expo run:android          # emulador Android
npx expo run:android --device # Android físico
npm run specs             # regenera o Nitro após mudar o .nitro.ts
npx expo prebuild         # recria ios/ e android/ (CNG)
npx expo prebuild --clean # após mudar plugins/app.json; apaga e recria as pastas nativas
```

`ios/` e `android/` são gerados pelo CNG e não são versionados. O necessário para as builds está
em `app.json`, `package-lock.json`, [`modules/hand-landmarks`](modules/hand-landmarks) (Swift,
Kotlin, Gradle/CMake, `nitrogen/` e os modelos `.task`) e em `plugins/` (config plugin + CA
pública da UFSC). Não edite `ios/` ou `android/` à mão.

## Voz no Texto → Libras

Na tela **Texto para Libras**, além de digitar, você pode tocar no microfone:

- o reconhecimento é feito em **pt-BR** pelo `expo-speech-recognition`;
- os resultados finais são **acumulados** e exibidos no input;
- **nada é enviado ao backend enquanto você fala**; a chamada a
  `POST /textToLibras/translate` acontece somente ao tocar no botão de parar;
- em Android 12 e anteriores, o motor encerra a sessão a cada trecho; o app reinicia a captura
  automaticamente até você parar;
- o áudio **não é enviado ao backend**: só o texto reconhecido vai para a API. O reconhecimento
  pode usar o serviço de voz do sistema (Google/Apple), que pode processar o áudio na nuvem.

Isso é uma dependência **nativa**: não roda no Expo Go. Depois de mudar o plugin de voz ou as
permissões, faça um novo development build com `npx expo run:ios`/`run:android`. As permissões de
microfone e reconhecimento de fala são declaradas pelo plugin `expo-speech-recognition` no
`app.json` (Android: `RECORD_AUDIO`; iOS: `NSMicrophoneUsageDescription` e
`NSSpeechRecognitionUsageDescription`).

O primeiro request de tradução pode demorar porque o backend carrega o spaCy e consulta o
SignBank; o app usa um timeout de **60 s** justamente para o primeiro uso por voz.

## Rodando o backend

No repositório `libravoice-server`:

```bash
source .venv/bin/activate
PYTHONPATH=src uvicorn main:app --host 0.0.0.0 --port 8000
```

`PYTHONPATH=src` é necessário enquanto os `views.py` importarem `utils.*` como top-level. Se os
imports já usarem `src.utils`, pode rodar só `uvicorn main:app --host 0.0.0.0 --port 8000`.

O `--host 0.0.0.0` é obrigatório para o celular alcançar o Mac na rede local. Se o backend estiver
em `127.0.0.1`, apenas o próprio Mac (e o emulador via `10.0.2.2`) o alcançam.

## Endereço da API no app

O app resolve a URL nesta ordem, em [`getApiBaseUrl`](src/hooks/useLibrasSpelling.ts):

1. `EXPO_PUBLIC_API_URL`, se definido (`.env` ou variável de ambiente do Metro);
2. em **emulador Android**, `http://10.0.2.2:8000` (loopback do Mac);
3. no **aparelho físico**, o host do Metro (`Constants.expoConfig.hostUri`) na porta 8000;
4. fallback `10.0.2.2` (Android) ou `127.0.0.1` (iOS).

Para forçar um endereço:

```bash
EXPO_PUBLIC_API_URL=http://192.168.0.10:8000 npx expo start --dev-client
```

O `EXPO_PUBLIC_API_URL` é embutido no bundle: depois de mudar, reinicie o Metro com `--clear` e
recarregue o app.

Para um **Android físico via USB**, o caminho mais confiável é encaminhar as portas e usar o
loopback:

```bash
adb reverse tcp:8081 tcp:8081
adb reverse tcp:8000 tcp:8000
EXPO_PUBLIC_API_URL=http://127.0.0.1:8000 npx expo start --dev-client --clear
```

No **mesmo Wi-Fi**, mantenha o backend em `--host 0.0.0.0` e permita o Python no firewall do
macOS. O `adb reverse` é temporário: refaça-o depois de desconectar/reconectar o aparelho.

## Rodando no iPhone

O frame processor e o MediaPipe são código nativo: **não roda no Expo Go nem no simulador**
(o simulador não tem câmera). Use um iPhone físico:

```bash
npx expo run:ios --device
```

Na primeira vez, o Xcode pede o time de desenvolvimento (conta Apple). O `ios/` e o `android/`
são gerados (CNG) e estão no `.gitignore`; não edite à mão. Para o microfone/reconhecimento de voz,
o build precisa incluir o plugin `expo-speech-recognition` (o `npx expo prebuild --clean` aplica
as permissões).

## Rodando no Android

Precisa de Android Studio/JDK/SDK local (ou um build EAS). A câmera do emulador não é boa para
testar mãos; use um aparelho físico para a experiência completa.

```bash
npx expo run:android          # emulador
npx expo run:android --device # aparelho físico
```

O SDK precisa de **NDK 27.1.12297006**, **CMake** e **build-tools 37.0.0** (SDK Manager →
Show Package Details). O passo a passo completo está em [BUILD.md](BUILD.md).

- Em **debug** o HTTP local funciona (`android/app/src/debug/AndroidManifest.xml` permite
  cleartext). Em **release**, use HTTPS ou habilite cleartext via `expo-build-properties`.
- O app já declara `CAMERA` e `RECORD_AUDIO`; o plugin de voz adiciona a permissão de gravação.
- No emulador Android, a API usa `10.0.2.2:8000`; no aparelho físico, o `hostUri` do Metro. Para
  USB, use o `adb reverse` descrito acima.
- Para testar a mão no emulador: **Extended Controls → Camera → Front → Webcam0**.

## Vídeos da UFSC (TLS)

Os vídeos do SignBank vêm de `videos.nals.cce.ufsc.br`. O servidor envia apenas o certificado
leaf, sem o intermediário Let's Encrypt **YR2**; o Android não busca esse intermediário via AIA e
o ExoPlayer falha com `Trust anchor for certification path not found`.

O app inclui um workaround **somente Android**:

- [`plugins/withUfscVideoTrust.js`](plugins/withUfscVideoTrust.js) adiciona um
  `network_security_config` que confia no `YR2` **apenas** para
  `videos.nals.cce.ufsc.br`;
- [`plugins/certs/ufsc-video-yr2.pem`](plugins/certs/ufsc-video-yr2.pem) é o certificado público
  do intermediário (vale até **set/2028**).

Isso exige prebuild/rebuild:

```bash
npx expo prebuild --platform android --clean
npx expo run:android
```

O `android/` é gerado; não edite o XML manualmente. A correção definitiva é o servidor da UFSC
servir o **fullchain** (`leaf + YR2`); nesse caso o workaround pode ser removido. O iOS usa o
trust store do sistema e não recebe esse `network_security_config`; se o vídeo falhar no iPhone,
o servidor precisa enviar a cadeia completa (ou usar um proxy/cache no backend).

Os vídeos são centralizados na tela e ampliados com um zoom controlado. O valor fica em
`VIDEO_ZOOM`, no topo de [`text-to-libras.tsx`](src/app/text-to-libras.tsx); aumente/diminua para
ajustar o enquadramento (valores altos cortam as bordas do gesto).

## Modelo e specs nativas

O `hand_landmarker.task` fica em
[`modules/hand-landmarks/ios/Resources`](modules/hand-landmarks/ios/Resources) (iOS) e em
[`modules/hand-landmarks/android/src/main/assets`](modules/hand-landmarks/android/src/main/assets)
(Android). No iOS ele é copiado para o bundle pelo podspec; no Android, pelos assets da library.

Se alterar a interface Nitro (`modules/hand-landmarks/src/HandLandmarks.nitro.ts`), regenere:

```bash
npm run specs   # cd modules/hand-landmarks && nitrogen
```

Depois rode `npx expo prebuild` (ou `npx expo run:ios` / `npx expo run:android`) para o pod e o
Gradle enxergarem os arquivos novos.

> **Commite `modules/hand-landmarks/nitrogen/generated/**` e os dois `.task`.** O EAS/outra
> máquina não roda o `nitrogen` sozinho; sem esses arquivos a build falha.

## Web

A tela Libras → Texto usa [`libras-to-text.web.tsx`](src/app/libras-to-text.web.tsx), com
`@mediapipe/tasks-vision` carregado da CDN:

```bash
npx expo start --web
```

Funciona em `http://localhost`. Em outro dispositivo (iPhone Safari), a câmera exige HTTPS. A tela
Texto → Libras também roda na web com `expo-video`; o reconhecimento de voz depende do suporte do
navegador.

## Estrutura

```
src/app/                 rotas (index, text-to-libras, libras-to-text)
src/hooks/useLibrasSpelling.ts   landmarks, API, tokens, TTS e inatividade
modules/hand-landmarks/  módulo Nitro iOS (Swift) + Android (Kotlin)
plugins/                 config plugin da UFSC + certificado público YR2
assets/                  logos, splash, ícones e imagens
```

## Contrato com a API

### Libras → Texto

`POST /librasToText/translate`

```json
{ "frames": [[{ "x": 0.1, "y": 0.2, "z": 0.0 }, "... 21 pontos ..."]] }
```

Resposta: `{ "status": 200, "data": { "translated_phrase": "A", "tokens": [...], "predictions_detail": [...] } }`.
O app usa os `tokens` (`letter`, `word`, `neutral`) quando disponíveis e mantém compatibilidade com
`translated_phrase` de backends antigos.

> O backend aceita `frames` (lista de frames) ou `landmarks`, mas o `process_points` atual itera
> `frames: None` quando só `landmarks` é enviado. Por isso o app manda `frames: [frame]` — um frame
> por requisição.

### Texto → Libras

`POST /textToLibras/translate`

```json
{ "text": "CASA" }
```

Resposta: `{ "status": 200, "data": ["https://videos.nals.cce.ufsc.br/.../CASA.mp4"] }`.
O backend pode devolver URLs de vídeo ou textos (sinais sem vídeo); o app exibe os itens em
sequência.
