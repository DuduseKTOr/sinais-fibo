# Sinaleiro — Painel de Sinais (PWA)

App de sinais de análise técnica para Cripto (Binance), Forex (Twelve Data) e B3 (brapi.dev).

## Recursos
- 5 indicadores em confluência: RSI, EMA 9/21, MACD, Bollinger, Estocástico
- Medidor COMPRA / VENDA / NEUTRO com força do sinal
- Backtest por estratégia (taxa de acerto no histórico)
- Histórico de sinais ao vivo com resultado (acerto/erro) e placar acumulado
- Alerta sonoro (🔊) e notificação do sistema (🔔) em sinal forte
- Filtro de sessão (🕐): só alerta/loga no pregão da B3 ou nas sessões fortes do forex
- Tudo salvo no navegador (modo, par, chaves, som, histórico)

## Estratégias
- **Confluência (1 TF):** 5 indicadores votam no timeframe escolhido.
- **Gestão de risco · ATR (modo B3):** calcula stop (1,5×ATR), alvo (R:R configurável) e o tamanho da posição a partir do seu capital e do risco por trade (%). É a peça mais importante: define quanto você arrisca antes de entrar.
- **B3 Pro · regime (só B3):** detecta o regime com ADX e troca de lógica — em tendência segue a direção (DI+/DI−, EMA), em lateral reverte à média (RSI/Bollinger). Usa VWAP como viés intradiário e exige volume acima da média pra dar peso ao sinal. Não é bala de prata: o ganho real vem de juntar isso com gestão de risco e controle de custo (corretagem, emolumentos, IR ~20% day / ~15% swing).
- **Fibonacci (todos os modos):** detecta o swing recente por janela e desenha as retrações 38,2 / 50 / 61,8% no gráfico. No MTF, qualifica a entrada: só vale retração entre 38,2% e 78,6%, e marca ★ quando cai na zona dourada (38,2–61,8%). A leitura do % de retração aparece também na Confluência, em qualquer timeframe.
- **MTF · M15→M5:** usa o M15 como filtro de direção (EMA9/21 + linha do MACD) e entra na retração do M5 (recuo à/perto da EMA21 + vela retomando sobre a EMA9). Só marca CALL/PUT a favor da tendência do M15; em mercado lateral, fica fora. Disponível para Cripto e Forex (no Forex, faz 2 chamadas por atualização — atenção ao limite diário da Twelve Data; o auto-refresh no MTF roda a cada 30s).

## Publicar no GitHub Pages
1. Suba TODOS os arquivos na raiz de um repositório.
2. Settings > Pages > Source: branch `main`, pasta `/root`. Salve.
3. Acesse `https://SEU_USUARIO.github.io/REPO/`.

## Instalar / APK
- Celular: abra o link e "Adicionar à tela inicial".
- APK: cole a URL no https://www.pwabuilder.com → Android.

## Notificações — leia isto
As notificações (🔔) e o filtro de sessão funcionam enquanto o app está **aberto ou em segundo plano** (rodando). Se o sistema encerrar o app, elas param.
Para receber alerta com o app **totalmente fechado**, é preciso um servidor de push (Web Push + VAPID, ou Firebase Cloud Messaging) — o GitHub Pages é estático e não envia push sozinho. Dá pra montar com um servidor pequeno/grátis depois, se quiser.

## Chaves (opcional)
- Forex: chave grátis em twelvedata.com.
- B3 (tickers além de PETR4/VALE3/ITUB4/MGLU3): token grátis em brapi.dev.
As chaves ficam salvas só no seu navegador (localStorage), nunca saem do dispositivo.

## Horários de sessão usados
- B3: seg–sex, 10h–17h (horário de Brasília).
- Forex: dom 22h UTC a sex 22h UTC; janela forte Londres+NY (~7h–21h UTC).
- Cripto: 24/7.

## Arquivos
- index.html — app completo
- manifest.json, sw.js — PWA (instalável, abre offline o shell)
- icon-*.png — ícones
