Panasonic SC-PMX90 — Android Studio project

Проект создан на основе загруженного Panasonic - N2QAYB001101.irplus.
В приложение импортированы все непустые ИК-команды файла (44 кнопки, включая цифровые и управляющие).
Несущая частота: 37 000 Гц. Передача выполняется через Android ConsumerIrManager.

Сборка APK:
1. Установите Android Studio с Android SDK Platform 37 и Android Gradle Plugin 9.0.0.
2. Откройте эту папку в Android Studio.
3. Дождитесь синхронизации Gradle.
4. Выберите Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK будет в app/build/outputs/apk/debug/app-debug.apk.

Важно:
- Это исходный проект Android Studio, не готовый APK.
- В текущей среде отсутствуют Android SDK и Gradle, поэтому собрать и проверить APK здесь не удалось.
- Телефон должен иметь аппаратный ИК-передатчик. Передача команд по Wi-Fi/Bluetooth не предусмотрена.
- Целевой SDK проекта: Android API 37 (Android 17); минимальная версия — Android 6.0.
