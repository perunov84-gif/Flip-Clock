# 🕐 Flip-Clock для Android

Простое и элегантное Android приложение с перекидными часами в стиле Fliqlo.

## 📱 Особенности

- ⚡ **Плавная 3D анимация** перелистывания цифр
- 🌙 **Темная тема** с серыми карточками и светлыми цифрами
- 📐 **Адаптивный дизайн** для книжной и альбомной ориентации
- 🎨 **Современный шрифт** без засечек
- 📱 **Полноэкранный режим** без отвлекающих элементов
- ⏰ **24-часовой формат** времени

## 🖼️ Варианты отображения

### Альбомная ориентация (Landscape)
Три серых блока расположены горизонтально: **HH | MM | SS**

### Книжная ориентация (Portrait)
Заголовок "FLIP CLOCK" сверху, три серых блока расположены вертикально:
- **FLIP CLOCK**
- **HH** (часы)
- **MM** (минуты)
- **SS** (секунды)

## 🛠️ Технологии

- **Язык**: Kotlin
- **UI**: WebView с HTML/CSS/JavaScript
- **minSdk**: 24 (Android 7.0)
- **targetSdk**: 34 (Android 14)

## 🚀 Установка и сборка

### Предварительные требования
- Android Studio Arctic Fox или новее
- JDK 11 или новее
- Android SDK 34

### Сборка проекта

1. Клонируйте репозиторий:
```bash
git clone https://github.com/perunov84-gif/Flip-Clock.git
cd Flip-Clock
```

2. Откройте проект в Android Studio

3. Синхронизируйте проект с Gradle:
   - Нажмите **"Sync Project with Gradle Files"**

4. Запустите приложение:
   - Нажмите **"Run"** (зеленый треугольник) или `Shift + F10`

### Сборка через командную строку

```bash
# Debug версия
gradlew assembleDebug

# Release версия
gradlew assembleRelease
```

APK файл будет находиться в: `app/build/outputs/apk/`

## 📂 Структура проекта

```
Flip-Clock/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── assets/
│   │       │   ├── flip_clock_landscape.html  # Альбомная версия
│   │       │   └── flip_clock_portrait.html   # Книжная версия
│   │       ├── java/com/vibecode/flipclock/
│   │       │   └── MainActivity.kt            # Главная активность
│   │       ├── res/                           # Ресурсы Android
│   │       └── AndroidManifest.xml
│   └── build.gradle.kts
├── flip-clock.html                            # Демо HTML версия
└── README.md
```

## 🎨 Настройка

Вы можете изменить внешний вид часов, редактируя CSS переменные в файлах:
- `app/src/main/assets/flip_clock_landscape.html`
- `app/src/main/assets/flip_clock_portrait.html`

```css
:root {
    --bg-color: #0a0a0a;           /* Цвет фона */
    --card-bg: #2a2a2a;            /* Цвет карточек */
    --digit-color: #e0e0e0;        /* Цвет цифр */
    --card-width: 120px;           /* Ширина карточки */
    --card-height: 180px;          /* Высота карточки */
    --font-size: 110px;            /* Размер шрифта цифр */
    --flip-duration: 0.6s;         /* Длительность анимации */
}
```

## 📄 Лицензия

Этот проект создан в образовательных целях.

## 👨‍💻 Автор

[perunov84-gif](https://github.com/perunov84-gif)

## 🙏 Благодарности

Вдохновлено классическими перекидными часами Fliqlo.

---

⭐ Если вам понравился проект, поставьте звезду на GitHub!

