# Painel de Tráfego — Monitoramento por Visão Computacional

Painel interativo (HTML + JS puro, sem dependências) com os indicadores da base
`trafego_detalhado.csv` e o vídeo do monitoramento rodando em loop.

🔗 **Ver online:** https://jairoanalytics-maker.github.io/painel-trafego/

## Estrutura

```
painel-trafego/
├── index.html                 # o painel
├── resultado_completo_web.mp4 # vídeo exibido no topo (mesma pasta!)
└── README.md
```

## Destaques
- 107 veículos contados em 45,4 s, com classificação por tipo e sentido
- Gráficos de dispersão, histograma, contagem acumulada e fluxo por intervalo
- Filtros por tipo, sentido e status de excesso de velocidade (> 80 km/h)
- Confronto entre a base de registros e o painel exibido no vídeo

## Rodar localmente
Abra a pasta e sirva com qualquer servidor estático:

```bash
python -m http.server 8000
# acesse http://localhost:8000
```
