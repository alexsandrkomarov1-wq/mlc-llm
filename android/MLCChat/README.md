# Локальный ИИ MLC для Android

Отдельное Android-приложение на базе [MLC LLM](https://github.com/mlc-ai/mlc-llm). Оно не является частью KOMAROVA_CORE и не использует его сайт, маршруты, категории книг, Worker или WebView.

## Назначение

- Запуск языковой модели локально на GPU телефона через MLC LLM / OpenCL.
- Первая загрузка модели выполняется из Hugging Face.
- После полной загрузки весов диалог выполняется на устройстве без подключения к интернету.
- В приложение включена одна исходная модель, без набора демонстрационных моделей.

## Модель по умолчанию

- Qwen3 1.7B, квантование Q4F16_0.
- Окно контекста: 2048 токенов.
- Prefill chunk: 128.
- Идентификатор: `Qwen3-1.7B-q4f16_0-MLC`.
- Источник весов: https://huggingface.co/mlc-ai/Qwen3-1.7B-q4f16_0-MLC

Выбран формат `q4f16_0`, а не `q4f16_1`: в документации MLC отмечена проблема длительного зависания системного интерфейса на части Android-устройств с Adreno для некоторых моделей с суффиксом `_1`; вариант `_0` указан как обходной вариант. Фактическая скорость и стабильность на Samsung Galaxy M55 должны быть проверены на самом телефоне.

## Сборка

Сборка выполняется по официальной инструкции MLC LLM Android SDK:

1. Инициализировать git submodules.
2. Установить Rust, Android SDK/NDK и CMake.
3. Установить совместимые пакеты MLC LLM и TVM.
4. Установить абсолютный `MLC_LLM_SOURCE_DIR`.
5. В каталоге `android/MLCChat` выполнить `mlc_llm package`.
6. Открыть `android/MLCChat` в Android Studio и собрать Release APK.

Официальная инструкция: https://llm.mlc.ai/docs/deploy/android.html

## Проверка выпуска

Release не считается готовым только потому, что Gradle завершился. Нужно отдельно проверить APK, package ID `org.artbuka.localllm`, версию, подпись, наличие MLC runtime и model library, затем установить на физический Samsung Galaxy M55 и проверить первую загрузку модели, повторный запуск офлайн и генерацию ответа.

## Лицензия

MLC LLM upstream распространяется по Apache-2.0. Проверьте лицензии конкретных моделей и зависимостей перед распространением собранного APK.

## Secrets for a signed release

Before the first release, add these four repository Actions secrets in GitHub Settings → Secrets and variables → Actions:

- `ANDROID_KEYSTORE_BASE64`: base64 of the dedicated release keystore file.
- `ANDROID_KEYSTORE_PASSWORD`: keystore password.
- `ANDROID_KEY_ALIAS`: key alias.
- `ANDROID_KEY_PASSWORD`: private-key password.

Keep the keystore and passwords in a safe offline backup. Do not commit them to the repository. The same key must be reused for every update of this separate app; a newly generated key would prevent installing an update over the previous release.
