<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=products-store">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# products-store

[![CI](https://github.com/hexlet-components/products-store/actions/workflows/main.yml/badge.svg)](https://github.com/hexlet-components/products-store/actions/workflows/main.yml)
[![Check](https://github.com/hexlet-components/products-store/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/products-store/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=products-store), образовательного проекта.

## Зачем это нужно

Магазин-подопытный для курсов по тестированию: каталог, фильтры, корзина, оформление заказа.

Нужен стенд, на котором есть что тестировать: несколько экранов, состояние между ними, обращения к API и оформление заказа с проверками. При этом он маленький настолько, что читается целиком.

Собран как SPA плюс собственный API, поэтому работает автономно, без внешних сервисов.

## Prerequisites

Make sure you have the following installed:

- Unix (Linux, Macos)
- Node.js (>= 26.x)
- npm
- Make (build tool)
- Git (version control system)
- Docker (optional, for containerized environments)

## Installation

Install dependencies:

```bash
make install
```

## Usage

Start the development server:

```bash
make start
```

Open your browser and navigate to `http://localhost:8080`.

`make start` runs both the front-end (Vite on `:8080`) and the internal API (Fastify on `:3001`); Vite proxies `/api` to it. In production a single Fastify process serves the built SPA, the product images and the `/api` endpoints.

The product catalogue and images are a self-contained snapshot under `server/data/products.json` and `public/product-images/`. To regenerate it run:

```bash
make seed
```
