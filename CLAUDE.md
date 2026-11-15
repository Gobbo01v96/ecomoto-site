# Eco Moto: Mobilidade Elétrica (Landing Page)

## Visão geral
Site de uma página só (landing page) para a **Eco Moto, Mobilidade Elétrica**, oficina especializada em conserto e manutenção de veículos elétricos leves.

- **Tagline (hero):** "Seu veículo elétrico sempre em boas mãos!"
- **Slogan do rodapé:** "Mobilidade com qualidade e confiança!"

## Serviços
Conserto e manutenção de:
- Scooter elétrica
- Bicicleta elétrica
- Patinete elétrico

Itens oferecidos:
- Diagnóstico especializado
- Reparo elétrico e mecânico
- Troca de baterias
- Manutenção preventiva

## Unidades
| Unidade | Endereço | WhatsApp | Link |
|---|---|---|---|
| São Caetano do Sul | Rua Marlene, 612 | (11) 99179-0206 | https://wa.me/5511991790206 |
| São Paulo, Zona Norte | Rua Vieira de Melo, 669 | (11) 96354-1667 | https://wa.me/5511963541667 |

Cada unidade deve ter um botão de WhatsApp próprio. Links externos abrem em nova aba (`target="_blank" rel="noopener"`).

## Identidade visual
Cores da marca: **verde**, **amarelo** e **azul escuro**. Os tons devem ser ajustados para combinar com o cartão de visita da empresa (quando o arquivo do cartão estiver na pasta, tirar os tons dele). Definir as cores como variáveis CSS em `:root` para facilitar o ajuste:

```css
:root {
  --verde: #2E9E44;       /* provisório */
  --amarelo: #F5C518;     /* provisório */
  --azul-escuro: #0F2A44; /* provisório */
}
```

Garantir contraste legível (WCAG AA), principalmente texto sobre o amarelo e o verde.

## Tecnologia
- HTML, CSS e JavaScript puros, **sem frameworks nem bibliotecas** e sem etapa de build.
- Estrutura sugerida: `index.html`, `css/style.css`, `js/main.js`, `img/`.
- Layout responsivo e mobile-first (boa parte do público acessa pelo celular).
- HTML semântico, `alt` em todas as imagens, meta tags básicas de SEO e Open Graph.

## Idioma e tom de voz
- Todo o conteúdo em **português do Brasil** (`<html lang="pt-BR">`).
- Tom **direto, claro e profissional**: frases curtas, sem exageros nem jargão técnico desnecessário.

## Seções sugeridas
1. Cabeçalho com logo e navegação por âncoras
2. Hero com a tagline e chamada para o WhatsApp
3. Serviços (tipos de veículo + itens oferecidos)
4. Unidades (endereço, WhatsApp e mapa/link para o Google Maps)
5. Rodapé com o slogan e os contatos
