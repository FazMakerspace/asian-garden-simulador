# Asian Garden — simulador da luminária interativa

Simulador 3D (three.js) de uma luminária-bambu de 3 m: disco de cimento sob o piso elevado, eixo estrutural (fibra de vidro ou alumínio Ø32), pilha de gomos cônicos impressos com encaixe solto, espaçadores (simbólicos) e fita de LED em espiral ou em 3 paralelas.

Abrir: https://fazmakerspace.github.io/asian-garden-simulador/

- **Bastão curvo:** ângulo de saída da base + ângulo no topo (arco). A flexão é calculada numericamente (peso próprio + toque).
- **Toque:** clicar e segurar num gomo empurra o bambu. Ele flexiona, oscila na 1ª frequência e acende de forma gradual (sobe da base ou fade), em branco quente.
- **Números ao vivo:** flechas, FS do tubo, giro das juntas, tombamento do disco, comprimento da fita, uniformidade estimada da luz e queda de tensão.

Arquivo único (`index.html`). `v1.html` é a versão anterior, com o bastão reto. As bibliotecas vêm do jsDelivr (three.js 0.160.0).
