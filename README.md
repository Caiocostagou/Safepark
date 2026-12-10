# Safepark: Estacionar para Não Dirigir

Protótipo de uma plataforma que reúne informações de estacionamentos no Centro do Recife, para o motorista decidir onde deixar o carro **antes de sair de casa**.

Projeto Lente 8 · CESAR School

> **Protótipo demonstrativo.** Os nomes, endereços, preços, horários e posições dos estacionamentos são fictícios. A plataforma não cria vagas e não garante disponibilidade em tempo real.

## O problema

Chegar ao Centro é uma etapa. Descobrir onde estacionar é outra. Informações sobre localização, preço, horário e condições ficam espalhadas, e muitas vezes o motorista só as descobre quando já chegou.

## O que o protótipo faz

- Busca um destino no Centro do Recife
- Mostra os estacionamentos de exemplo em mapa e lista
- Calcula o preço total conforme o horário de chegada e o tempo de permanência
- Ordena por menor custo ou menor distância
- Indica o nível de verificação de cada informação
- Permite relatar um erro e dizer se a ferramenta ajudou (as respostas ficam só na tela)

A página também apresenta o problema, a jornada de inovação, o modelo de negócio e o plano de validação.

## Modelo de negócio (hipótese)

O motorista consulta de graça e o estacionamento paga uma assinatura mensal para divulgar. Os valores ainda não foram validados.

| Indicador | Estimativa |
|---|---|
| Assinatura mensal | R$ 120 |
| Margem de contribuição por parceiro | R$ 84 |
| Custo de aquisição (CAC) | R$ 192 |
| Ponto de equilíbrio | 10 parceiros |

## Validação planejada

Metas de aprendizagem, ainda sem resultados:

- 10 de 15 motoristas relatam dificuldade frequente para estacionar
- 9 de 15 consideram o protótipo útil
- 9 de 15 afirmam que usariam a ferramenta
- 3 de 10 donos de estacionamento aceitam um piloto pago

## Tecnologias

- HTML, CSS e JavaScript em um único arquivo
- [Leaflet](https://leafletjs.com/) para o mapa
- [OpenStreetMap Nominatim](https://nominatim.org/) para a busca de destinos
- Mapa base da Esri (World Street Map)

## Como executar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` no navegador.

É preciso estar conectado à internet para carregar o mapa, as fontes e a busca.
