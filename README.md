# Карнавальная маска · Лабораторная №1 ЮФУ

[Открыть карнавальную маску на телефоне](https://artyommir.github.io/ar-face-lab1/)

Проект по [условию лабораторной](https://edu-mmcs.sfedu.ru/mod/assign/view.php?id=24799) для варианта Unity + WebAR. Разрешите браузеру доступ к камере и посмотрите в неё. При движении головы маска следует за лицом. Если уйти из кадра, она исчезает.

В основе сцены `Assets/Lab1/party-mask.unity` лежит пример Face Tracking от Qualium Systems. Спрайт закреплён на FaceMesh и выровнен по центрам глаз. Скрипт [FaceTrackingBuild.cs](Assets/Editor/FaceTrackingBuild.cs) собирает сцену в WebGL.

## Подготовка после клонирования

1. Установите Unity **6000.4.11f1** и Web Build Support.
2. Добавьте [WebXR Plugin от Qualium Systems](https://assetstore.unity.com/packages/tools/utilities/webxr-plugin-241842) в My Assets. Пакет версии 1.0 устанавливается отдельно. Откройте проект и импортируйте его через Window → Package Manager → My Assets. Если Unity предложит Safe Mode из-за отсутствующего типа `FaceTrackController`, выберите Ignore и завершите импорт до открытия сцен.
3. Для совместимости с Unity 6 откройте `Assets/Qualium-Systems/WebXRPlugin/Plugins/WebGL/JS_Bridge.jslib`. Перед свойством `LoadScene` добавьте строку `LoadScene__deps: ['malloc', 'free'],`. В начало тела функции `LoadScene` добавьте две строки, чтобы страница могла передавать данные трекера в Unity.

   ```js
   Module['_malloc'] = _malloc;
   Module['_free'] = _free;
   ```

4. Для размещения в подпапках откройте `WebGLTemplates/AR-Renderer/index.html` внутри папки плагина или в `Assets`, если шаблон уже перемещён. Укажите относительный путь по умолчанию в теге `base`.

   ```html
   <base href="{{{ BASE_HREF ? '/' + BASE_HREF : './' }}}"/>
   ```

## Сборка

Закройте редактор и запустите в PowerShell из корня проекта.

```powershell
$unity = 'C:\Program Files\Unity\Hub\Editor\6000.4.11f1\Editor\Unity.exe'
& $unity -batchmode -nographics -quit -buildTarget WebGL -projectPath "$PWD" -executeMethod FaceTrackingBuild.BuildMasks -logFile "$PWD\build.log" | Out-Host
```

Результат появится в `Builds/party-mask/`. Готовый сайт опубликован через GitHub Pages из ветки [gh-pages](https://github.com/ArtyomMir/ar-face-lab1/tree/gh-pages). Для сборки исходного примера используйте метод `FaceTrackingBuild.BuildSample`.

## Материалы

- [Документация Qualium Face Recognition](https://qualium-systems-ltd.github.io/WebXR-for-WebGL-Documentation/#face-recognition)
- [Карнавальная маска](https://openclipart.org/detail/126517/party-mask)
