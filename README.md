# Site da Pleno Tennis

Site de uma página, sem etapa de build e sem dependências externas: é só editar os arquivos e publicar a pasta.

Para ver no computador, abra um servidor simples nesta pasta (o 3D não carrega com dois cliques no arquivo):

```
python3 -m http.server 8000
```

e acesse `http://localhost:8000`.

## Onde mudar cada coisa

| O quê | Onde |
|---|---|
| Telefone | `index.html`: localizar e substituir `5531999237000` (links) e `99923-7000` (texto). O link também está no `404.html` |
| Horário de um dia | `index.html`, lista `regua`: `data-a` abre, `data-b` fecha, e o texto ao lado. O "Aberto agora", a agenda e os botões de horário leem dali |
| Dia fechado | na mesma lista, deixe `data-a` e `data-b` iguais (por exemplo 8 e 8) e escreva "fechado" no texto |
| Horário escrito nos textos | `index.html`: procurar por `22h`, `meio-dia`, `"closes"` e a `description` no começo |
| Endereço | `index.html`: procurar por `Taitson` (texto, dados para o Google, links do Maps e do Waze) |
| Desculpas do sofá e respostas | `index.html`, blocos `<article class="fase ponto">` |
| Torneios | `index.html`, seção `eventos` |
| Fotos | `img/fotos/` (vertical, proporção 2:3) e a lista `fotos` no `index.html` |
| Cores | `css/site.css`, bloco `:root` no começo |
| Feriados e vésperas | `js/site.js`, `FIXOS` e `VESPERAS` (mês e dia juntos: 1225 = 25/12). Os móveis são calculados pela Páscoa. Nesses dias o site pede para confirmar o horário |

## No ar

**https://davisouzalopes.github.io/pleno-tennis/**

Quem hospeda é o GitHub Pages, de graça, a partir da branch `main` deste repositório. Toda alteração enviada para a `main` aparece no site em cerca de um minuto. O navegador pode mostrar a versão antiga por até 10 minutos.

Para editar pelo próprio GitHub: abra o arquivo, toque no lápis, mude o texto e confirme em **Commit changes**.

### Quando tiver um domínio próprio

1. Em **Settings → Pages → Custom domain**, escreva o domínio e siga as instruções de DNS.
2. No `index.html`, troque `https://davisouzalopes.github.io/pleno-tennis/` pelo endereço novo (aparece no começo do arquivo: `og:url`, `og:image`, `canonical` e nos dados para o Google).
3. No `404.html`, troque `/pleno-tennis/` por `/` na linha `<base>`.

### Para as pessoas acharem

Cadastre o endereço no Perfil da Empresa no Google e na bio do Instagram.

## O que se atualiza sozinho

"Aberto agora", o dia marcado na régua de horários, os próximos 7 dias da agenda, os horários que ainda dão tempo hoje, os feriados nacionais e as vésperas de Natal e Ano-Novo. Vale a hora de Ibirité, mesmo que a pessoa abra o site de outro fuso ou deixe a aba aberta de um dia para o outro.

## Como o site se adapta

- **Celular ou computador com placa de vídeo:** a partida contra o sofá roda em 3D conforme a rolagem.
- **Sem placa de vídeo, ou com "reduzir movimento" ligado no aparelho:** a mesma partida vira uma sequência de quadros e o 3D nem é baixado.
- **Sem JavaScript:** todo o conteúdo e o WhatsApp continuam funcionando.

O site não usa cookies, não mede visitas e não guarda dados: o formulário só monta a mensagem do WhatsApp.

## Refazer o 3D

Só é preciso para mudar a quadra, o sofá, as câmeras ou a luz.

- **Câmeras, animação e efeitos:** `src/3d/quadra.js`. Depois, em `src/3d`: `npm install` e `npm run construir`, que gera `js/quadra3d.js`.
- **Modelo e luz:** `src/3d/modelo` (Python com `bpy`, `numpy`, `scipy` e `pillow`). `python bake.py --full` calcula a luz, `python pack.py` gera `3d/quadra.bin` e `3d/luz.webp`, e `python maquete.py --final` desenha `maquete.png`, que vira `img/maquete.webp` e `img/maquete-900.webp`.
- **Imagens paradas de `img/cena/`:** são fotos da própria cena. Se o 3D mudar, refaça com `npx playwright install chromium` (uma vez) e `npm run fotos`.

## Créditos

- Fotos: Instagram [@plenotennis](https://www.instagram.com/plenotennis/).
- Letra: [Archivo](https://github.com/Omnibus-Type/Archivo), licença SIL Open Font (`fonts/OFL.txt`).
- 3D: [three.js](https://threejs.org), licença MIT.
