# Loja Vue

> Interface de loja construída com Vue 3, TypeScript, PrimeVue e Tailwind CSS para demonstrar catálogo, navegação de produtos e componentes de comércio eletrônico.

## Status

**Projeto de demonstração frontend.** O repositório concentra a interface; confirme no código e no deploy quais fluxos estão simulados e quais dependem de backend.

## O que o projeto demonstra

- Organização de uma interface de loja com Vue 3.
- Uso de componentes PrimeVue e ícones PrimeIcons.
- Estilização com Tailwind CSS.
- Build tipado com TypeScript e `vue-tsc`.
- Estrutura preparada para evoluir catálogo, carrinho e checkout.

## Demonstração visual

![Prévia da interface da loja](src/assets/hero.png)

A imagem acima é um asset já presente no projeto. Adicione screenshots da listagem de produtos, detalhe de produto e carrinho quando esses fluxos estiverem finalizados. Publique também a URL da aplicação quando houver uma demo estável.

## Tecnologias

- Vue 3
- TypeScript
- Vite
- PrimeVue e PrimeIcons
- Tailwind CSS

## Execução local

```bash
git clone https://github.com/Dev-HP/loja-vue.git
cd loja-vue
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

## Estrutura

```text
src/App.vue       composição principal da aplicação
src/main.ts       inicialização do Vue
src/style.css     estilos globais
public/           arquivos estáticos
vite.config.ts    configuração do Vite
```

## Próximas melhorias

Documentar o modelo de dados, incluir uma fonte de produtos de demonstração, explicar se carrinho e checkout são simulados e adicionar testes de componentes. Quando o projeto estiver pronto para portfólio, registre um resultado observável, como responsividade, tempo de carregamento ou fluxo concluído.

## Licença

Este projeto está sob a licença [MIT](LICENSE).

## Autor

**Hélio Paulo Leite de Lima** — [GitHub](https://github.com/Dev-HP)
