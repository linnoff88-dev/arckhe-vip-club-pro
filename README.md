# Visão 2027: você vai dormir ou vai testar?

[![Banner Visão 2027](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-vip-club-pro/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

A carta de Nei Maldaner para 2027: o centro passa a ser o [ARCKHÉ AI.PRO](https://github.com/linnoff88-dev/arckhe-vip-club-pro.pro), o ARCKHÉ AI.VIP do Telegram continua atualizado, e o convite é testar. A página traz a carta inteira, o número de dezembro (40,7 bilhões de tokens) e a escada de autonomia AL1 a AL7.

## 📖 Guia de uso

**https://linnoff88-dev.github.io/arckhe-vip-club-pro/guia/**

## Quanto custa

Ler a página e o que está no [ARCKHÉ AI](https://github.com/linnoff88-dev/arckhe-vip-club-pro) é grátis. O PRO e as imersões presenciais têm condições próprias, que a carta não informa. O pedido pronto roda na IA que você já tiver, dentro do limite do seu plano.

## As três visões

| Visão | Situação |
|---|---|
| Roadmap | o [guia](https://linnoff88-dev.github.io/arckhe-vip-club-pro/guia/) |
| Playbook | não há: a página não tem sistema para construir |
| Kit | não há: projeto só de leitura |

## O processo, do início ao fim

1. 🧠 O Nei escreve a carta.
2. 🧠 A sessão monta o corpo em `~/projetos/output/vip-club-pro-guia/corpo.pt.html`, com as imagens e os números do [40bilhoes](https://github.com/linnoff88-dev/arckhe-40bilhoes).
3. ⚙️ `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py <repo> --monta` monta a página.
4. 🤖 O mesmo comando com `--idiomas` traduz para EN e ES pelo `arckhe-traduz`.
5. ⚙️ `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py <repo>` confere o padrão.
6. 🤖 `~/projetos/wifi/scripts/revisor.sh --autor claude` revisa.
7. 🧠 Commit e push; o GitHub Pages publica.
