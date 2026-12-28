NEXUS LIVE MESSENGER — PROJETO ANDROID (.APK)
==================================================

Este pacote contém o projeto Capacitor oficial configurado para abrir o Nexus Live Messenger
em modo de aplicação nativa em ecrã inteiro (sem cabeçalho/rodapé de website).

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
