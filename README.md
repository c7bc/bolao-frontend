# Bolão Online · Frontend

Cliente Next.js do Bolão Online. Este repositório reúne as telas públicas e a navegação por perfil da aplicação demonstrada no estudo de caso.

![Mapa das áreas do cliente web.](docs/preview.webp)

<sub>Mapa das áreas do cliente web.</sub>

[Projeto completo](https://github.com/c7bc/bolao) · [Rotas do frontend](src/app/) · [Estudo de caso](https://www.danielneri.pro/pt/work/bolao-online)

## O que revisar

| Área | Código |
| --- | --- |
| Entrada e layout | [src/app](src/app/) |
| Tema e providers | [theme.jsx](src/app/theme.jsx) e [providers.js](src/app/providers.js) |
| Contratos da API | [Backend do workspace completo](https://github.com/c7bc/bolao/tree/main/backend) |

## Executar

~~~sh
npm ci
npm run dev
npm run build
~~~

Abra [localhost:3000](http://localhost:3000). As operações autenticadas usam a API do workspace principal. Configure uma instância de teste para exercitar essas rotas.
