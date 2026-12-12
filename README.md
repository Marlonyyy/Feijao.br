# 🫘 Feijão.br — Guia Culinário & Calculadora Interativa

Aplicação web *single-file* em HTML, CSS e JavaScript voltada para a culinária brasileira, reunindo consulta de variedades de feijão, calculadora de medidas e tempo de cozimento na pressão, cronômetro integrado com alarme sonoro, receitas interativas e dicas práticas de bancada.

## ✨ Funcionalidades

* **Navegação horizontal em 5 telas (*slides*)**: transições laterais suaves com barra superior em pílulas expansíveis, setas laterais, indicadores inferiores e suporte a setas do teclado (`←` / `→`).
* **Variedades Brasileiras**: catálogo de grãos (*Carioca*, *Preto*, *Fradinho / Corda*, *Branco*, *Mulatinho* e *Jalo Roxo*) com ilustrações em SVG, tempo médio de pressão, indicações de uso, filtros por categoria e atalho direto para a calculadora.
* **Calculadora & Cronômetro**:
  * Seleção do tipo de grão, ajuste de rendimento de **2 a 20 porções** (via *slider* interativo, teclado ou atalhos rápidos) e opção de **remolho (8h a 12h)**.
  * Cálculo automático de gramas/kg de feijão cru, volume de água, tempo de pressão, tamanho sugerido de panela e base de temperos, com botão para **copiar a lista**.
  * **Cronômetro** sincronizado com a calculadora (ou editável manualmente em minutos e pelos botões `-5m`, `-1m`, `+1m`, `+5m`), com iniciar/pausar, zerar, barra de progresso e alarme sonoro via **Tone.js**.
* **Receitas Passo a Passo**: abas para *Feijão Carioca Cremoso do Dia a Dia*, *Feijão Tropeiro Mineiro Tradicional* e *Feijão Preto Completo*, com *checklist* de ingredientes e marcação de etapas concluídas.
* **Segredo do Caldo & Anotações**: boas práticas sobre remolho, sal, ponto do caldo, temperos e armazenamento/congelamento.

## 🛠️ Tecnologias Utilizadas

* **HTML5** e **CSS3** (animações customizadas, física de arraste/borda e efeitos de vidro escuro)
* **Tailwind CSS** (via CDN, configurado em modo *dark*)
* **JavaScript (Vanilla)**
* **Tone.js** (via CDN, para o aviso sonoro ao fim do cronômetro)
* **Google Fonts** (`Poppins`)
