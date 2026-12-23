# التشغيل (Linux / macOS / Git Bash)
أول مرة فقط:

    printf "SECRET_KEY=$(openssl rand -hex 32)\nPOSTGRES_PASSWORD=$(openssl rand -hex 16)\n" > .env

ثم:

    docker compose up --build

التوثيق والتجربة: http://localhost:8000/docs
