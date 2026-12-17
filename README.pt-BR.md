# Refund

[English](./README.md) · **Português** · [Demonstração](https://paulfms.github.io/projeto-refund-frontend/)

## Sobre

Monte uma solicitação de reembolso no navegador. Informe descrição, categoria e valor de cada despesa. Remova um item para ver a quantidade e o total serem recalculados.

## Capturas em diferentes dispositivos

![Refund · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![Refund · Tablet](./docs/screenshots/tablet.jpg) | ![Refund · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`scripts.js`](./scripts.js) | Formata valores em reais e recalcula o total a partir da lista quando um item muda. Recarregar inicia outra lista. |
| [`img`](./img) | Os ícones de categoria distinguem os tipos de despesa no relatório. |

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/projeto-refund-frontend/blob/99b6ce641cce84dd37e2101b4489965691a7863f/README.md)

## Como testar localmente

Na raiz do repositório, sirva os arquivos com Python 3 e abra <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Adicione duas despesas de R$ 10 e R$ 20. Remova a primeira e confira que restam um item e R$ 20.
