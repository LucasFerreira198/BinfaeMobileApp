# Plano de ação: versão Web do BINFAE (uso no iPhone)

**Objetivo:** permitir que quem usa iPhone (e qualquer navegador) acesse as mesmas funções do app Android, sem App Store, pelo Safari ou instalado na Tela de Início como app (PWA).

**Base técnica:** gerar a versão web a partir do próprio **BinfaeMobileApp** (Expo SDK 57 + react-native-web), e não do Desktop em Flutter. Motivos:

- A interface do app mobile já foi feita para tela de celular. A do Desktop foi feita para monitor grande.
- Um único código para Android e Web: toda correção ou função nova vale para os dois.
- O backend já aceita acesso pelo navegador: `CORSMiddleware` com `allow_origins=["*"]` e `allow_credentials=False`. O app manda o token no cabeçalho `Authorization`, sem cookies, então essa configuração funciona.

---

## 1. Diagnóstico: o que funciona na web hoje

Levantado no código do app e nos pacotes instalados do SDK 57 (`node_modules`).

| Recurso do app | Onde | Situação na web | O que fazer |
|---|---|---|---|
| Telas, listas, filtros, sincronização com a API | todo o app | Funciona (react-native-web) | Só ajustes de layout |
| Armazenamento local (`AsyncStorage`) | `src/storage/*` | Funciona (usa `localStorage`) | Ver segurança (seção 5) |
| **Alertas e confirmações (`Alert.alert`)** | **187 chamadas em 27 arquivos** | **Não funciona: no react-native-web o `Alert.alert` não faz nada** (confirmar na Fase 0) | **Bloqueador:** criar um alerta próprio (Fase 1) |
| Botão "voltar" (`BackHandler`) | 37 usos em modais e telas | Não existe no navegador | Integrar com o histórico do navegador (Fase 1) |
| Scanner QR / código de barras (`expo-camera`) | `ScannerScreen.tsx` | Funciona: usa o `BarcodeDetector` do navegador ou, no Safari, o pacote `barcode-detector` (já é dependência do expo-camera) | Exige HTTPS; testar no iPhone (Fase 2) |
| Foto de perfil (`expo-image-picker`) | `EditProfileModal.tsx` | Funciona: abre o seletor de arquivos/câmera do navegador | Testar no iPhone |
| Importar planilha de militares (`expo-document-picker`) | `ImportMilitaryModal.tsx` | Funciona (tem implementação web) | Testar |
| Imprimir / gerar PDF (`expo-print`) | `ItemDetailModal.tsx` (etiqueta QR), `EscalaScreen.tsx` (escala) | **Parcial:** na web `printAsync` e `printToFileAsync` apenas chamam `window.print()`, que imprime a página inteira, não o HTML da etiqueta/escala | Imprimir o HTML numa janela/iframe próprio (Fase 2) |
| Compartilhar (`expo-sharing`) | `ItemDetailModal.tsx`, `EscalaScreen.tsx` | Parcial: usa `navigator.share` (só em HTTPS) e depende do arquivo gerado pelo `printToFileAsync` | Substituir por "baixar/compartilhar PDF" no navegador (Fase 2) |
| Trava por biometria (`expo-local-authentication`) | `SecurityContext.tsx` | Na web sempre responde "sem biometria" | Manter só o PIN na web (Fase 2) |
| Vibração (`expo-haptics`) | 6 arquivos | Usa `navigator.vibrate`; o Safari do iPhone não tem, então fica sem efeito, sem erro | Nada a fazer |
| Atualização do APK (`UpdateModal`, `expo-file-system`, `expo-intent-launcher`) | `UpdateModal.tsx`, `AppNavigator.tsx`, `DrawerMenu.tsx`, `SettingsScreen.tsx`, `LoginScreen.tsx` | Não se aplica (só Android) | Esconder na web; a web se atualiza sozinha a cada publicação (Fase 1) |

---

## 2. Fases

### Fase 0 — Preparação e prova de conceito (1–2 dias)
1. Adicionar o suporte web ao projeto com `npx expo install react-dom react-native-web` (o comando escolhe as versões compatíveis com o SDK 57). Conferir na documentação do SDK 57 se é preciso mais algum pacote (ex.: `@expo/metro-runtime`).
2. Configurar `app.json` → `expo.web` (nome, cor, ícone, `output` adequado para app **sem Expo Router**, que deve ser `"single"`; confirmar na doc).
3. Rodar `npx expo start --web` e listar tudo que quebra na compilação.
4. Publicar uma versão de teste em HTTPS (preview na Vercel) e abrir **num iPhone de verdade** para confirmar:
   - comportamento do `Alert.alert`;
   - câmera do scanner lendo um QR de etiqueta;
   - login e sincronização com a API.
5. **Entrega:** lista de problemas confirmados e estimativa final.

### Fase 1 — Bloqueadores (3–5 dias)
1. **Alertas multiplataforma:** criar `src/utils/alert.ts` com a mesma assinatura do `Alert.alert` (título, mensagem, botões com `style: 'cancel' | 'destructive'`).
   - Android/iOS: chama o `Alert.alert` nativo, sem mudança de comportamento.
   - Web: mostra um modal próprio com os botões, no tema do app (o `window.confirm` não aceita botões personalizados).
   - Trocar os 187 usos de `Alert.alert` (27 arquivos) para o novo `alert`. É uma troca mecânica e revisável.
2. **Voltar do navegador / gesto de voltar do iPhone:** ao abrir tela ou modal, registrar uma entrada no histórico (`history.pushState`); ao voltar (`popstate`), fechar o modal ou voltar a tela, reaproveitando a lógica que hoje está nos `BackHandler`. Sem isso, o "voltar" sai do app.
3. **Funções só do Android:** esconder na web o modal de atualização do APK e o botão "verificar atualização" (`Platform.OS === 'web'`).
4. **Layout:** limitar a largura em telas grandes (coluna central de ~480–600px) e respeitar a área segura do iPhone (`react-native-safe-area-context` já é usado).

### Fase 2 — Paridade de funções (4–6 dias)
1. **Impressão de etiqueta QR e da escala:** na web, gerar o mesmo HTML de hoje e imprimir num iframe oculto (ou janela nova) com `print()`, para sair só a etiqueta/escala.
2. **Compartilhar PDF:** na web, oferecer "Imprimir / Salvar como PDF" pelo diálogo de impressão (no iPhone há "Compartilhar → Salvar em Arquivos") e, quando houver `navigator.share`, compartilhar o link/texto.
3. **Trava de segurança:** na web, usar só o PIN (o `SecurityContext` já trata "sem biometria"); revisar textos que falam em digital.
4. **Scanner:** testar no iPhone os formatos usados nas etiquetas (QR, Code128, EAN) e o pedido de permissão da câmera; ajustar a mensagem quando a permissão for negada.
5. **Fotos e planilhas:** testar foto de perfil (câmera e galeria) e importação de planilha no Safari.

### Fase 3 — PWA (app na Tela de Início do iPhone) (2–3 dias)
1. Manifesto web (nome "BINFAE-GL", ícones, cor do tema, `display: standalone`) e as tags da Apple (`apple-touch-icon`, `apple-mobile-web-app-capable`, cor da barra de status).
2. *Service worker* para carregar a interface rápido e funcionar com rede ruim. Os dados continuam vindo da API e do cache local, como no Android.
3. Página/instrução curta "Como instalar no iPhone": Safari → Compartilhar → **Adicionar à Tela de Início**.
4. Aviso de nova versão: quando houver publicação nova, mostrar "Atualização disponível — recarregar".

### Fase 4 — Publicação e CI (1–2 dias)
1. Build web: `npx expo export --platform web` (gera a pasta `dist/`).
2. Hospedagem com HTTPS: **Vercel** (o backend já está lá), com domínio do tipo `binfae-app.vercel.app` ou domínio próprio.
3. GitHub Actions: no push para a `main`, publicar a web junto com o APK (o workflow `build-apk.yml` já roda na `main`).
4. Atualizar o README com o link e as instruções para iPhone.

### Fase 5 — Testes e lançamento (2–3 dias)
1. Roteiro de testes no **iPhone (Safari e app instalado)**, em um **Android (Chrome)** e num navegador de computador. Para cada um: login, estoque (cadastrar, editar, excluir, movimentar), scanner, cautelas e missões, pendências, escala (gerar e imprimir), relatório diário, administração (usuários e militares, importação de planilha), configurações e trava por PIN.
2. Piloto com 2–3 usuários de iPhone por alguns dias.
3. Liberação para todos.

**Estimativa total:** cerca de 13 a 21 dias de trabalho, a confirmar no fim da Fase 0.

---

## 3. Riscos e cuidados no iPhone

- **HTTPS obrigatório:** câmera e compartilhamento só funcionam em HTTPS (a Vercel já entrega).
- **Dados locais podem ser apagados pelo Safari:** o Safari pode limpar dados de sites pouco usados. Quando instalado na Tela de Início, o app fica mais protegido. Como os dados vêm da API, no pior caso o usuário só precisa entrar de novo. Testar no piloto.
- **Notificações:** só funcionam com o app instalado na Tela de Início (iOS 16.4 ou mais recente). Hoje o app não usa notificações, então não bloqueia nada.
- **Câmera no app instalado:** testar o scanner tanto no Safari quanto no app aberto pela Tela de Início.
- **Mudanças no app Android:** as trocas da Fase 1 (alertas e voltar) mexem em muitos arquivos. O comportamento no Android tem de continuar igual; testar o APK antes de publicar.

## 4. Fora do escopo (por enquanto)
- App nativo na App Store (exige conta de desenvolvedor Apple e revisão da Apple).
- Funcionar totalmente sem internet com edição offline. Hoje o app depende da API para gravar, e a web segue igual.

## 5. Segurança
- Na web, o token de acesso fica no `localStorage` do navegador. A "criptografia" atual de `src/storage/secureStorage.ts` usa uma chave fixa dentro do código, então protege pouco. Na web isso pesa mais, porque qualquer script injetado na página leria o token.
- Recomendações:
  - Manter a sessão de 24h e o "sair" limpando tudo.
  - Publicar com cabeçalhos de segurança (Content-Security-Policy restrita ao domínio da API).
  - Avaliar no backend um token de vida mais curta para a web.

## 6. Próximo passo
Começar a **Fase 0** numa branch própria: adicionar o suporte web, compilar, publicar um preview na Vercel e testar num iPhone real (login, alertas e scanner).
