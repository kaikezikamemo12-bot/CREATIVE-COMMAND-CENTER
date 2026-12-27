# CREATIVE-COMMAND-CENTER

Este repositório contém o projeto Android Uriel em `UrielAndroidUI-1.1.0.zip`.

## Baixar o APK

O workflow **Build Android APK** compila o projeto com Android SDK 35 e Java 17 quando o ZIP ou o workflow muda. Também pode ser iniciado manualmente pela aba **Actions**. Ao terminar, baixe `UrielAndroidUI-debug-apk` na seção **Artifacts** da execução.

O APK gerado é de depuração e serve para instalação/testes; não é assinado para publicação na Play Store.

## Compilar localmente

Extraia o ZIP, abra a pasta `uriel-android-ui` no Android Studio e execute a tarefa `:app:assembleDebug` com Gradle 8.9, Java 17 e Android SDK 35.
