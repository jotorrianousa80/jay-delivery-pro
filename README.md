# JAY DELIVERY PRO

PWA estático em português, com alto contraste, controles por pacote e armazenamento local. Nenhum endereço pessoal ou dado de cliente deve ser adicionado a este repositório.

## Uso

Sirva esta pasta por HTTP local para desenvolvimento; publique por HTTPS para instalação e uso offline. No GitHub Pages, selecione a branch principal e a pasta raiz em Settings > Pages > Deploy from a branch.

No Safari do iPhone, abra o endereço publicado, toque em Compartilhar > Adicionar à Tela de Início e ative Abrir como App quando disponível. Abra uma vez conectado à internet para armazenar os arquivos offline.

Configure origem e destino em Ajustes em cada aparelho. Eles não vêm preenchidos no código público. Importe uma linha por caixa: `número;endereço;latitude;longitude`. Coordenadas são opcionais. Arquivos aceitos: texto delimitado por ponto e vírgula ou tabulação, sem cabeçalho e sem campos multilinha. Revise antes de adicionar.

As caixas recebem sugestão de sacola a cada 10 itens; a localização efetiva é escolhida manualmente. Endereços consecutivos iguais compartilham uma parada. Endereços não consecutivos não são agrupados automaticamente. Conferido e entregue são independentes.

## Limites e privacidade

- Não calcula otimização, distância, tempo ou trajeto pelas ruas.
- Em Rota, Localizar endereços importados consulta o US Census Bureau, após consentimento explícito na tela. Envia apenas os endereços sem coordenadas (inclusive origem e destino), sem nomes, números de caixas ou status. Requer internet; processa até 200 endereços únicos de cada vez, com cache local por 90 dias. Resultados aproximados precisam ser conferidos antes de receberem coordenadas. Endereços não encontrados podem ser corrigidos e consultados novamente.
- Mostrar mapa de ruas carrega Leaflet 1.9.4 por jsDelivr e mapas OpenStreetMap, após aviso e confirmação. O serviço recebe as áreas visualizadas. Não há download em lote ou cache offline de mapas. Conexões são linhas retas na sequência manual, não roteamento. Lacunas sem coordenadas não são ligadas. O desenho local continua disponível sem mapas externos.
- Google Maps recebe endereços apenas quando o usuário abre um link. Trechos com até três paradas intermediárias preservam a sequência e a continuidade. O trajeto deve ser conferido no Maps.
- WhatsApp recebe o texto preparado apenas ao abrir seu link. O envio final e destinatário são escolhidos no WhatsApp.
- Prints PNG/JPEG/WebP podem ser selecionados em lote (até 60). Tesseract.js 6.0.1 roda no aparelho; o primeiro uso baixa scripts, WebAssembly e idioma de jsDelivr e Project Naptha. Imagens não são enviadas ao servidor. O leitor foi ajustado para listas da GOFO com número grande à esquerda e endereço à direita. Registros cortados, layouts diferentes e imagens ruins podem falhar. Revise números e endereços e confira a contagem total antes de adicionar. Não há garantia de leitura perfeita. Repetições com mesmo número e endereço são ignoradas; conflitos continuam para revisão. A revisão não adicionada não é persistida. Mantenha a tela aberta durante a leitura. O OCR não tem garantia de uso offline.
- Dados ficam no localStorage do navegador, sem servidor, conta, telemetria ou sincronização. O provedor de hospedagem recebe acessos normais aos arquivos do site.
- Faça backups: limpeza de dados, modo privado, limites de armazenamento e troca de aparelho podem perder os registros. Backups JSON contêm dados privados e nunca devem ser commitados.
- Instalação, suspensão e retenção no iPhone físico precisam de validação no aparelho. Não há garantia de navegação offline no Google Maps ou WhatsApp.

## Verificação

`node tests/core.test.cjs` testa parser, validação de backup, agrupamento e continuidade dos trechos. `node tests/ocr.test.cjs` testa associação espacial de número/endereço, recortes incompletos, repetições e conflitos. Os testes usam somente dados fictícios.

`node tests/geo.test.cjs` verifica deduplicação, validação de resultados e preservação de caixas/marcações ao salvar coordenadas. A origem de geocodificação é https://geocoding.geo.census.gov/ e o mapa usa https://tile.openstreetmap.org/. Nenhum endereço privado deve fazer parte do código ou dos testes públicos.
