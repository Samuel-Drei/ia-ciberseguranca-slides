# Mesma IA, dois lados

Slides de uma palestra sobre inteligência artificial e cibersegurança. É um arquivo HTML só, sem dependências para instalar: abra o `index.html` no navegador. A fonte vem do Google Fonts; sem internet, usa a do sistema.

## Controles

| Tecla | Ação |
|---|---|
| → ↓ Page Down Espaço | Próximo slide |
| ← ↑ Page Up | Slide anterior |
| Home / End | Primeiro / último |
| E | Edita os textos na tela (não salva no arquivo). Para sair, clique fora do texto e aperte E de novo |

No celular, deslize para os lados. `index.html#5` abre direto no quinto slide.

## Estrutura

```
index.html         slides, estilos e controles
ameacas-assets/    imagens usadas nos slides
oops/index.html    demonstração de golpe por QR code
```

- Cada slide é uma `<section class="slide">`. O atributo `data-secs` é o tempo previsto, em segundos. A barra com o cronômetro (tecla T) existe, mas está oculta no CSS (`.hud`).
- `oops/` só encena uma invasão para mostrar o risco de abrir um QR code desconhecido. Não pede, coleta nem envia dados. O QR code do slide aponta para o endereço publicado: mudar o domínio ou a pasta quebra a demonstração.
