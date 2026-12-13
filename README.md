# JAY DELIVERY PRO

PWA estático em português, com alto contraste, controles por pacote e armazenamento local. Nenhum endereço pessoal ou dado de cliente deve ser adicionado a este repositório.

## Uso

Sirva esta pasta por HTTP local para desenvolvimento; publique por HTTPS para instalação e uso offline. No GitHub Pages, selecione a branch principal e a pasta raiz em Settings > Pages > Deploy from a branch.

No Safari do iPhone, abra o endereço publicado, toque em Compartilhar > Adicionar à Tela de Início e ative Abrir como App quando disponível. Abra uma vez conectado à internet para armazenar os arquivos offline.

Configure origem e destino em Ajustes em cada aparelho. Eles não vêm preenchidos no código público. Importe uma linha por caixa: `número;endereço;latitude;longitude`. Coordenadas são opcionais. Arquivos aceitos: texto delimitado por ponto e vírgula ou tabulação, sem cabeçalho e sem campos multilinha. Revise antes de adicionar.

As caixas recebem sugestão de sacola a cada 10 itens; a localização efetiva é escolhida manualmente. Endereços consecutivos iguais compartilham uma parada. Endereços não consecutivos não são agrupados automaticamente. Conferido e entregue são independentes.

## Limites e privacidade

- Não calcula otimização, distância, tempo ou trajeto pelas ruas.
- O mapa local usa coordenadas informadas pelo usuário e linhas retas. Não geocodifica endereços e não usa mapas externos. Lacunas sem coordenadas não são ligadas.
- Google Maps recebe endereços apenas quando o usuário abre um link. Trechos com até três paradas intermediárias preservam a sequência e a continuidade. O trajeto deve ser conferido no Maps.
- WhatsApp recebe o texto preparado apenas ao abrir seu link. O envio final e destinatário são escolhidos no WhatsApp.
- Prints PNG/JPEG/WebP podem ser selecionados em lote (até 60). Tesseract.js 6.0.1 roda no aparelho; o primeiro uso baixa scripts, WebAssembly e idioma de jsDelivr e Project Naptha. Imagens não são enviadas ao servidor. O leitor foi ajustado para listas da GOFO com número grande à esquerda e endereço à direita. Registros cortados, layouts diferentes e imagens ruins podem falhar. Revise números e endereços e confira a contagem total antes de adicionar. Não há garantia de leitura perfeita. Repetições com mesmo número e endereço são ignoradas; conflitos continuam para revisão. A revisão não adicionada não é persistida. Mantenha a tela aberta durante a leitura. O OCR não tem garantia de uso offline.
- Dados ficam no localStorage do navegador, sem servidor, conta, telemetria ou sincronização. O provedor de hospedagem recebe acessos normais aos arquivos do site.
- Faça backups: limpeza de dados, modo privado, limites de armazenamento e troca de aparelho podem perder os registros. Backups JSON contêm dados privados e nunca devem ser commitados.
- Instalação, suspensão e retenção no iPhone físico precisam de validação no aparelho. Não há garantia de navegação offline no Google Maps ou WhatsApp.

## Verificação

`node tests/core.test.cjs` testa parser, validação de backup, agrupamento e continuidade dos trechos. `node tests/ocr.test.cjs` testa associação espacial de número/endereço, recortes incompletos, repetições e conflitos. Os testes usam somente dados fictícios.
