# Dutra & Amaral Advocacia

**Advocacia previdenciária em Ipatinga, Minas Gerais.**

Site institucional do escritório Dutra & Amaral, das advogadas Dra. Whênia Maria Martins Costa e Dutra (OAB/MG 129.430) e Dra. Gláucia de Oliveira Amaral (OAB/MG 129.513). Uma página só, direta: quem somos, áreas de atuação, o que os clientes dizem e onde encontrar o escritório.

## O problema

Aposentadoria e benefício do INSS são decisões que a pessoa toma poucas vezes na vida, com regra que muda e papelada que confunde. Antes de procurar um escritório, ela quer saber duas coisas: se o escritório trabalha com o caso dela e como falar com ele. O site responde isso sem rodeio.

## Áreas de atuação

- Revisões de aposentadoria
- Aposentadoria especial
- Aposentadoria de profissionais de saúde
- Planejamento de aposentadoria
- Benefícios do INSS
- Benefício por incapacidade
- Aposentadoria da pessoa com deficiência
- Aposentadoria dos profissionais da indústria
- Revisão da Vida Toda

## Como a página é organizada

1. **Quem Somos** — as duas advogadas, com foto e número da OAB.
2. **Áreas de Atuação** — a lista acima, em cartões.
3. **O que nossos clientes dizem** — depoimentos.
4. **Nos encontre** — mapa, endereço, WhatsApp, e-mail e redes sociais.

## Contato

Rua Juiz de Fora, 32 — Sala 403 — Centro, Ipatinga/MG
WhatsApp: [(31) 98361-9686](https://api.whatsapp.com/send?phone=5531983619686) · E-mail: [whenia@dutraeamaral.com.br](mailto:whenia@dutraeamaral.com.br)
[Facebook](https://www.facebook.com/dutraeamaraladvocacia/) · [Instagram](https://www.instagram.com/dutraeamaraladvocacia/)

## Status

Site estático em Nuxt 3, gerado para publicação no GitHub Pages (o `baseURL` em `nuxt.config.js` aponta para `/dutra-e-amaral/`). Conteúdo e contatos estão no código — atualizar texto, depoimento ou telefone é editar componente e republicar.

## Para desenvolver

Stack: Nuxt 3 com SCSS e Font Awesome. A página inteira é montada em `app.vue`, com um componente por seção em `components/` (`QuemSomos`, `Depoimentos`, `Escritorio`, `TheFooter`).

```bash
npm install     # instala as dependências
npm run dev     # servidor de desenvolvimento em http://localhost:3000
npm run build   # gera o site estático (nuxi generate)
npm run generate
npm run preview # prévia local do site gerado
npm run deploy  # publica a pasta dist na branch gh-pages
```

Documentação do Nuxt: [nuxt.com/docs](https://nuxt.com/docs/getting-started/introduction).
