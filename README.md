# Cronômetro

Cronômetro digital de navegador feito para praticar eventos, temporizadores e atualização da tela com JavaScript. Mede tempo decorrido: não é uma contagem regressiva.

![Ilustração de um cronômetro digital](assets/%E2%80%94Pngtree%E2%80%94realistic%20digital%20stopwatch_6755315.png)

*Ilustração de referência mantida do repositório original (Pngtree); não é captura da aplicação.*

## Como usar

Abra [`index.html`](index.html) no navegador. Não há instalação, servidor ou banco de dados.

- **Start:** inicia ou retoma a contagem. Novos cliques não criam intervalos concorrentes.
- **Stop:** pausa e conserva o valor exibido.
- **Reset:** interrompe e zera o cronômetro.

## Como funciona

O [HTML](index.html) contém o visor e os controles. O [CSS](styles.css) aplica a fonte Orbitron e ajusta os tamanhos em telas estreitas. O [JavaScript](script.js) usa `setInterval` para avançar o contador em passos de 10 ms e atualiza horas, minutos, segundos e milissegundos no visor.

O projeto é didático. Como soma intervalos fixos, o contador pode atrasar se o navegador reduzir a frequência de execução, por exemplo em uma aba em segundo plano. O estado não é salvo ao recarregar a página.

[Licença do código](LICENSE)
