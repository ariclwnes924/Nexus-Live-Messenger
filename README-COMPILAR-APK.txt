NEXUS LIVE MESSENGER — PROJETO ANDROID (.APK)
==================================================

Nome do App: Nexus Live Messenger
Criado/desenvolvido por: Ariclenes Castro "M-isterious"
Versão: 2026.18 (Auto-Login Master VIT-ELMO-9247-775600 + Pesquisa Universal + Rede Social + Controlo Total)

Este pacote contém o projeto Capacitor oficial configurado para abrir o Nexus Live Messenger
em modo de aplicação nativa em ecrã inteiro (sem cabeçalho/rodapé de website), com ícone oficial Nexus.

URL configurada: https://nexushuman.ai.studio/?app=messenger&autologin=master
Package ID: ao.nexus.livemessenger

REQUISITOS NO SEU COMPUTADOR:
- Node.js 18+
- Java JDK 17+
- Android Studio (com Android SDK instalado)

PASSOS PARA GERAR O FICHEIRO .APK:
1. Extraia este ficheiro .zip para uma pasta (ex: C:\NexusLiveMessenger).
2. Abra o terminal nessa pasta e execute:
   npm install
   npx cap add android
   npx cap sync android
3. Para compilar o APK de instalação imediata:
   - No Windows: cd android && gradlew.bat assembleDebug
   - No Linux/macOS: cd android && ./gradlew assembleDebug
4. O ficheiro .APK ficará pronto em:
   android/app/build/outputs/apk/debug/app-debug.apk
5. Copie o app-debug.apk para o seu telemóvel Android e instale!

NOTA: Para alterar o endereço do servidor no futuro, basta editar "server.url" em capacitor.config.json
e executar novamente "npx cap sync android".
