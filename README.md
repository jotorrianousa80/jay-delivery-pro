# JAY DELIVERY PRO

PWA estático em português, com alto contraste, controles por pacote e armazenamento local. Nenhum endereço pessoal ou dado de cliente deve ser adicionado a este repositório.

## Uso

Sirva esta pasta por HTTP local para desenvolvimento; publique por HTTPS para instalação e uso offline. No GitHub Pages, selecione a branch principal e a pasta raiz em Settings > Pages > Deploy from a branch.

No Safari do iPhone, abra o endereço publicado, toque em Compartilhar > Adicionar à Tela de Início e ative Abrir como App quando disponível. Abra uma vez conectado à internet para armazenar os arquivos offline.

Configure origem e destino em Ajustes em cada aparelho. Eles não vêm preenchidos no código público. Importe uma linha por caixa: `número;endereço;latitude;longitude`. Coordenadas são opcionais. Arquivos aceitos: texto delimitado por ponto e vírgula ou tabulação, sem cabeçalho e sem campos multilinha. Revise antes de adicionar.

As caixas recebem sugestão de sacola a cada 10 itens; a localização efetiva é escolhida manualmente. Endereços iguais, ou coordenadas iguais com seis casas decimais, compartilham uma parada mesmo quando chegaram separados nos prints. Unidades, números de pacotes e marcações são mantidos em cada caixa. Conferido e entregue são independentes.

## Limites e privacidade

- Em Rota, Calcular sequência pelas ruas envia somente coordenadas ao serviço público OSRM, após consentimento. Obtém uma matriz de tempos de direção e aplica vizinho mais próximo com múltiplos inícios, 2-opt dirigido e realocação, mantendo origem e casa fixas. Mostra uma prévia antes de aplicar, com possibilidade de voltar à ordem anterior. Não garante ótimo global, trânsito atual, acessos à porta ou ausência de retornos. Tempo exclui atendimento nas entregas. Limite de 200 locais por cálculo; serviço público sem garantia de disponibilidade. Requer todos os endereços com coordenadas e internet. Uma falha preserva a ordem anterior.
- Organizar por proximidade funciona localmente, usando distâncias em linha reta; não considera ruas ou sentidos. A interface distingue esse modo do cálculo pelas ruas. Não omite paradas sem coordenadas: pede localização antes de organizar.
- Em Rota, Localizar endereços importados consulta US Census Bureau ou, por escolha do usuário, Esri/ArcGIS, após consentimento explícito na tela. Envia apenas os endereços sem coordenadas (inclusive origem e destino), sem nomes, números de caixas ou status. Requer internet; processa até 200 endereços únicos de cada vez, com cache local por 90 dias. Resultados aproximados precisam ser conferidos antes de receberem coordenadas. Endereços não encontrados podem ser corrigidos e consultados novamente.
- Mostrar mapa de ruas carrega Leaflet 1.9.4 por jsDelivr e mapas OpenStreetMap, após aviso e confirmação. O serviço recebe as áreas visualizadas. Não há download em lote ou cache offline de mapas. Após aplicar o cálculo OSRM, mostra a geometria pelas ruas. Se a lista, coordenadas ou ordem mudarem, o caminho anterior deixa de ser exibido e as conexões voltam a linhas retas. Lacunas sem coordenadas não são ligadas. O desenho local continua disponível sem mapas externos. Toque na parada para ver os números dos pacotes.
- Google Maps recebe endereços apenas quando o usuário abre um link. Trechos com até três paradas intermediárias preservam a sequência e a continuidade. O trajeto deve ser conferido no Maps.
- WhatsApp recebe o texto preparado apenas ao abrir seu link. O envio final e destinatário são escolhidos no WhatsApp.
- Prints PNG/JPEG/WebP podem ser selecionados em lote (até 60). Tesseract.js 6.0.1 roda no aparelho; o primeiro uso baixa scripts, WebAssembly e idioma de jsDelivr e Project Naptha. Imagens não são enviadas ao servidor. O leitor foi ajustado para listas da GOFO com número grande à esquerda e endereço à direita. Registros cortados, layouts diferentes e imagens ruins podem falhar. Revise números e endereços e confira a contagem total antes de adicionar. Não há garantia de leitura perfeita. Repetições com mesmo número e endereço são ignoradas; conflitos continuam para revisão. A revisão não adicionada não é persistida. Mantenha a tela aberta durante a leitura. O OCR não tem garantia de uso offline.
- Dados ficam no localStorage do navegador, sem servidor, conta, telemetria ou sincronização. O provedor de hospedagem recebe acessos normais aos arquivos do site.
- Faça backups: limpeza de dados, modo privado, limites de armazenamento e troca de aparelho podem perder os registros. Backups JSON contêm dados privados e nunca devem ser commitados.
- Instalação, suspensão e retenção no iPhone físico precisam de validação no aparelho. Não há garantia de navegação offline no Google Maps ou WhatsApp.

## Verificação

`node tests/core.test.cjs` testa parser, validação de backup, agrupamento e continuidade dos trechos. `node tests/ocr.test.cjs` testa associação espacial de número/endereço, recortes incompletos, repetições e conflitos. Os testes usam somente dados fictícios.

`node tests/geo.test.cjs` verifica deduplicação, validação de resultados e preservação de caixas/marcações ao salvar coordenadas. A origem de geocodificação é https://geocoding.geo.census.gov/ e o mapa usa https://tile.openstreetmap.org/. Nenhum endereço privado deve fazer parte do código ou dos testes públicos.

`node tests/route.test.cjs` verifica reordenação, custos assimétricos, origem/destino fixos, agrupamento e preservação dos números e marcações. O cálculo externo usa https://router.project-osrm.org/ e a alternativa de localização usa https://geocode.arcgis.com/. A versão 4.0 mantém a chave de dados local da versão anterior; não precisa apagar nem reinstalar o aplicativo.


## Versão 4.2 — histórico e navegação

Rotas concluídas podem ser guardadas no histórico local e restauradas com pacotes, posições no carro, conferências, entregas, configurações e desenho OSRM. Guardar e começar outra rota preserva os ajustes e só retira os pacotes da tela atual depois da gravação do histórico. As cópias automáticas atual e anterior usam IndexedDB; quando mais recentes que o estado principal, podem recuperar alterações na abertura. Nenhuma rota do histórico é removida automaticamente. A restauração de um backup arquiva a rota atual antes de substituí-la. Backup completo exporta e importa histórico, rota ativa e configurações. Limpar dados do navegador ou trocar de aparelho ainda exige o backup externo: não há sincronização em nuvem nem garantia de retenção pelo sistema operacional. A atualização mantém as chaves dos dados já existentes.

Grupos x2, 2x, x3 e 3x em uma linha separada abaixo do número ou do endereço geram números consecutivos no mesmo endereço, para revisão. Por exemplo, 1487 x2 gera 1487 e 1488. Os botões Google Maps e Waze abrem o destino de cada parada ou pacote; Waze trabalha uma parada por vez. Paradas totalmente entregues saem da navegação sem apagar os pacotes. O cálculo continua heurístico, sem garantia de eliminar todos os retornos.
