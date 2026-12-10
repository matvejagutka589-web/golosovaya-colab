# F5-TTS сервер для Голосовой

Блокнот запускает внешний F5-TTS сервер в Google Colab на GPU.

1. [Откройте блокнот в Google Colab](https://colab.research.google.com/github/matvejagutka589-web/golosovaya-colab/blob/main/f5_tts_server.ipynb), выберите runtime T4 и запустите ячейку.
2. Если `ADMIN_TOKEN` пустой, скопируйте выданный `F5_SERVER_URL` в настройки студии.
3. Для регистрации общего сервера задайте Worker secret `F5_ADMIN_TOKEN` и укажите то же значение в параметре `ADMIN_TOKEN`.

Сервер и HTTPS-туннель работают, пока активен Colab runtime.
