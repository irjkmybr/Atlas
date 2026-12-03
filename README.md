# Сайт клиники «Атлас»

Полный исходный пакет сайта загружен в этот репозиторий. Из-за размера изображения хранятся в семи ZIP-частях, а HTML, CSS, JavaScript и инструкция по публикации — в `atlas-site-source.zip`.

## Восстановить исходную папку

Скачайте `atlas-site-source.zip` и все части `atlas-site-assets-1.zip` … `atlas-site-assets-7.zip`. Распакуйте их все в одну и ту же папку с объединением содержимого. Готовая папка проекта будет `atlas-site-github/`, сайт — внутри `atlas-site-github/dist/`.

## GitHub Pages

Откройте **Settings → Pages → Build and deployment → Source** и выберите **GitHub Actions**. После этого в разделе **Actions** запустите workflow **Publish Atlas site to GitHub Pages**. При публикации workflow собирает архивы и адаптирует корневые ссылки для адреса репозитория `irjkmybr.github.io/Atlas/`.
