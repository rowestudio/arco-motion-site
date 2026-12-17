---
name: arco-brand-design-system
description: Use when creating, reviewing, animating or implementing Arco Motion brand assets, logo signatures, watermarks, external website branding, social posts or identity-system studies.
---

# Arco Motion — identidade externa

## Escopo

Use o Brand Lab em `docs/brand/brand-lab.html` como laboratório interativo. A fonte de geometria é o Illustrator original `Arco_Logo_vale3(1).ai`; o HTML contém os caminhos conferidos, com temas positivo e negativo. Não alterar o editor, seus controles, cores operacionais ou versão do app. Troca de ativos de marca no app exige tarefa e aprovação específicas. Não publicar ou mesclar automaticamente.

## Regras de fidelidade

- Reutilize os caminhos, proporções internas, terminações e espessuras originais. Não use geração de imagem para reconstruir o logotipo.
- Preserve as diferenças de espessura entre a versão positiva e negativa. Transformações de escala devem ser uniformes.
- O sol e os pontos circulares têm aparência sólida: preencha o interior com a cor do próprio traço, sem alterar a silhueta externa.
- Montanha atrás do frame em todo estado estático e animado. Respeite a ordem de pintura dos SVGs.
- O símbolo fica à direita do lettering na assinatura horizontal. Alinhe pelo centro da altura-x (caixa baixa, letra O), não pelo t ascendente ou ponto do i. Proporção 1,5× altura-x e respiro 0,45× são candidatos ajustáveis; não trate como homologados.
- Preserve a composição vertical aprovada com compensação óptica de aproximadamente 9,4% da largura do símbolo para a esquerda. Para mudanças de escala, derive a compensação da largura real, não do canvas.
- Paleta externa aprovada: petróleo #01363D, ciano escuro #009AAC, ciano #12BECC, gelo #C4FDFF, laranja #F97500, branco #FFFFFF. Branco/petróleo são fundos principais; laranja pontual. Inter é a família de comunicação, não substituto do lettering.

## Processo de produção

1. Confirme a fonte e o estado de aprovação das regras. Se houver conflito com fonte anterior, preserve a última aprovada e relate a divergência.
2. Faça o estudo primeiro em HTML/SVG/CSS/JS com controles reais, sem rasterizar a marca. PNG e MP4 são derivados de exportação. Preserve o SVG editável.
3. Compare as versões em tamanhos reais e em fundos claros/escuros. Marca-d'água: assinatura completa monocromática; cinza claro, gelo, branco e vazada são variantes em teste. Ponto de partida: 82% de opacidade, 38% do lado menor e margem 4%. A opção vazada exige máscara de luminância real; não simule transparência pintando a marca de escuro. Nenhuma configuração final de marca-d'água homologada.
4. Motion: revele os caminhos vetoriais com controle de tempo, sem deformação; círculos sólidos aparecem por opacidade. Símbolo isolado: cerca de 1,55 s como hipótese atual; assinatura completa: cerca de 1,8 s. Permita reprodução, pausa e acesso manual aos estados; não force autoplay. Preserve resultado final igual ao SVG estático.
5. Antes da entrega, valide a geometria e espessura, a ordem de sobreposição, o centro laranja sólido, a legibilidade em redução, o contraste da marca-d'água, a exportação SVG e a responsividade. Teste em Chromium e Safari/iOS sempre que possível, identificando limitações. A aprovação de identidade não é aprovação de implantação.
6. Entregue uma prévia interativa e links verificados. Documente o que mudou, o que foi testado, o que continua em aberto. Nunca declare publicação ou implantação sem evidência.

## Casos preventivos

- Pedido de "só mover a montanha para trás": não redesenhar nenhum componente.
- Pedido de "centralizar horizontal": usar altura-x e ignorar ascendentes para o eixo.
- Pedido de "marca vazada": preservar transparência real do recorte.
- Pedido de "animar mais devagar": alterar tempo, não geometria, paleta ou ordenação.
- Pedido de "aplicar ao app": não alterar o runtime/editor nem cores operacionais sem autorização explícita.

## Estado

Skill candidata para revisão. O laboratório foi testado funcionalmente em Chromium; a skill ainda não foi validada por agentes independentes nem instalada globalmente. Safari/iOS e obras reais permanecem pendentes.
