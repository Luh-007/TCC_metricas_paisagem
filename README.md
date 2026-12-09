# TCC_metricas_paisagem

Código (1):
Análise de Conectividade Funcional e Caminhos entre UCs no QGIS
Script em Python para o console do QGIS que avalia a conectividade funcional da paisagem, o efeito de áreas urbanas e a conectividade entre Unidades de Conservação (FLONA e APA) para três espécies de aves florestais em múltiplas escalas de resistência.

Requisitos:
- versão QGIS com suporte a PyQGIS e PyQt5, projeto aberto contendo as camadas vetoriais e rasters configurados.
- Bibliotecas Python no ambiente do QGIS: `numpy`, `scipy`, `osgeo` (`gdal`, `ogr`).

O Código(1) executa um fluxo em quatro etapas:
1. Carregamento e cache: Lê polígonos de fragmentos, subconjunto sem áreas urbanas, linhas de ligação candidatas e interseções com UCs; salva um cache comprimido filtrado por um teto físico máximo de distância/custo.

2. Integração raster-linha: Amostra mapas de resistência raster ao longo de cada linha (n_passos baseados em TAMANHO_PIXEL_METROS), aplica penalidade/bloqueio (np.inf) caso o miolo da linha atravesse pixels de resistência menor ou igual a RESISTENCIA_CLASSE_FLORESTA (1.0), e calcula o custo acumulado de cada conexão.

3. Métricas de paisagem: Avalia a rede completa e a rede sem fragmentos urbanos usando grafos esparsos (scipy.sparse.csr_matrix), caminhos mínimos (dijkstra) com decaimento exponencial (exp(-dist)), probabilidade de conectividade (PC), área equivalente conectada (ECA), tamanho efetivo de malha (meff), número de componentes, maior bloco (LCC) e decomposição do Delta_PC_Urbano_pct (intra-urbano, fluxo urbano e conector).

4. Conectividade e gargalos entre UCs: Verifica se os conjuntos de fragmentos ligados às duas UCs (idxs_uc1 e idxs_uc2) se conectam dentro do orçamento máximo de custo (custo_ref) da escala. Quando conectadas, calcula a rota ótima de menor custo, distância acumulada, quantidade de stepping stones, rotas disjuntas aproximadas e gera linhas de Rota_Otima na maior escala (idx_esc == 2). Quando desconectadas, identifica o elo de menor custo que cruza entre os componentes das UCs (Gargalo_Bloqueio).

Camadas e Rasters Esperados no Projeto QGIS
As seguintes camadas precisam estar carregadas no QgsProject ativo com os nomes configurados na seção 1. 
PARÂMETROS DE ENTRADA:
Polígonos totais (CAMADA_TOTAL): Deve conter os campos CAMPO_ID (fid) e CAMPO_AREA_HA (area_ha, ou usa geom.area() / 10000.0 caso ausente). Ao final, recebe uma coluna Alcance_UC (calculado na última escala de Xiphorhynchus_fuscus: +1 para alcance da UC1, +2 para UC2, 3 se ambos).
Polígonos sem urbanos (CAMADA_SEM_URBANOS): Camada de referência para identificar quais fids não são exclusivamente urbanos.
Linhas candidatas (CAMADA_LINHAS): Camada linear com atributos de origem (fid) e destino (fid_2), no projeto foi usada uma camada gerada com no maximo 1200 vizinhos a 2900 metros de distancia.
Fragmentos das UCs (CAMADA_FRAG_UC1 e CAMADA_FRAG_UC2): Camadas vetoriais usadas para mapear os índices (fid) pertencentes a cada UC (fragmentos que tem interserção com as UCs).
Rasters de resistência (RASTERS_RESISTENCIA): Mapas raster em camada no QGIS para cada espécie (Pyriglena_leucoptera, Chiroxiphia_caudata, Xiphorhynchus_fuscus).

Como Executar
Abra o projeto no QGIS com todas as camadas vetoriais e rasters listadas acima carregadas.
Revise os caminhos e nomes de camadas/campos na seção 1.
Abra o Console Python do QGIS (Plugins -> Python Console ou Ctrl+Alt+P), abra o editor de scripts, cole o código e execute.
Acompanhe o progresso no console do QGIS (tempo por etapa, perda de PC e status das UCs por escala).

Saídas
Na pasta definida em PASTA_SAIDA: 
resultados_resistencia_rigoroso().csv - Métricas por espécie e escala;
caminhos_e_gargalos_UCs().csv - Diagnóstico de conectividade entre UC1 e UC2 por espécie e escala (CONECTADAS ou DESCONECTADAS, custo da rota, distância, stepping stones, rotas independentes, áreas alcançadas e rota/gargalo);
ARQUIVO_CACHE.npz - Cache das arestas filtradas (u, v, coordenadas iniciais/finais e distância euclidiana/comprimento);
Rotas_e_Gargalos_UCs - camada temporária com segmentos de Rota_Otima ou Gargalo_Bloqueio para a terceira escala (idx_esc == 2) de cada espécie;
Alcance_UC - coluna gerada na CAMADA_TOTAL indicando quais fragmentos estão conectados a quais UCs.

################################################################################################################

Código (2):
Análise de Conectividade Funcional e Caminhos entre UCs no QGIS (Sem Megabloco)
Script em Python para o ambiente do QGIS que avalia a conectividade funcional da paisagem, o efeito de áreas urbanas e a conectividade entre Unidades de Conservação (FLONA e APA) — excluindo o maior fragmento da paisagem (megabloco) das análises de rede — para três espécies de aves florestais em múltiplas escalas de resistência.
O Código(2) é quase o mesmo que o Código(1), com as seguintes mudanças:
Na etapa 2, logo após as definições de vetor_areas e mask_sem_urbano, adicionar as linhas no codigo:
idx_megabloco = int(np.argmax(vetor_areas))
area_megabloco = float(vetor_areas[idx_megabloco])
print(f"Megabloco identificado: fid={ids_ordenados[idx_megabloco]} ({area_megabloco:.2f} ha) — EXCLUÍDO desta rodada.")
mask_sem_mega = np.ones(N, dtype=bool)
mask_sem_mega[idx_megabloco] = False
idx_todos = np.where(mask_sem_mega)[0].astype(np.int32)
idx_sem_urb = np.where(mask_sem_urbano & mask_sem_mega)[0].astype(np.int32)

Na etapa 3, dentro da função avaliar_rede, como n_sub agora será N - 1 (e não N), mude a condição que calcula o fluxo_urb de 'if n_sub == N:' para 
if n_sub == len(idx_todos):
    np.fill_diagonal(prob_f64, 0.0)
    sub_sem_urb = mask_sem_urbano[indices_ativos]
    prob_f64[np.outer(sub_sem_urb, sub_sem_urb)] = 0.0
    fluxo_urb = float(areas_sub @ prob_f64 @ areas_sub)

Na etapa 4, antes do loop 'for especie, escalas' atualize soma_intra_urbano:
soma_intra_urbano = float(np.sum(vetor_areas[mask_apenas_urbano & mask_sem_mega] ** 2))

###############################################################################################################
Ranking de Rotas Alternativas (Top 5) e Gargalos entre UCs no QGIS
Script em Python para o ambiente do QGIS que reutiliza o cache de linhas (cache_linhas_2900m_ogr.npz) e os mapas de resistência para extrair até 5 rotas ranqueadas (por penalização iterativa do trecho mais caro da rota anterior) ou os 3 principais gargalos de fronteira entre duas Unidades de Conservação (FLONA e APA) nas 9 combinações de espécie e escala.

Pré-requisitos e Dependências:
QGIS com ambiente Python / PyQGIS e PyQt5, pacotes Python no ambiente do QGIS: numpy, scipy (scipy.sparse, scipy.sparse.csgraph), gdal (osgeo)
Cache prévio: O arquivo ARQUIVO_CACHE (cache_linhas_2900m_ogr.npz) já deve existir na pasta configurada, com as informações da leitura da camada gerada a partir da ferramenta linha mais curta entre feições com distancia maxima de 2900 metros e até 1200 vizinhos (u, v, x1, y1, x2, y2 e dist).

Camadas e Rasters necessarias:
As seguintes camadas precisam estar carregadas no QgsProject ativo com os nomes configurados na seção 1.:
Polígonos totais (CAMADA_TOTAL): Camada de fragmentos com o campo CAMPO_ID (fid);
Polígonos sem urbanos (CAMADA_SEM_URBANOS): Camada de referência usada para identificar fragmentos urbanos (mask_urbano);
Fragmentos das UCs (CAMADA_FRAG_UC1 e CAMADA_FRAG_UC2): Camadas com os fids associados a cada UC;
Rasters de resistência (RASTERS_RESISTENCIA): Mapas raster em camada no QGIS para Pyriglena_leucoptera, Chiroxiphia_caudata e Xiphorhynchus_fuscus.

Processa:
Integração raster-linha: Amostra os rasters de resistência ao longo de cada aresta (TAMANHO_PIXEL_METROS), aplica np.inf se o miolo da linha (n_passos >= 4) atravessar valores menores ou iguais a RESISTENCIA_CLASSE_FLORESTA (1.0) e calcula o custo por linha.

Extração de rotas ranqueadas e gargalos (9 escalas):
Quando conectadas (nos_uc1 & nos_uc2): Filtra elos com custo menor ou igual a custo_ref e executa até MAX_ROTAS_RANKING (5) extrações via dijkstra, bloqueando (np.inf) o trecho de maior custo de cada rota encontrada para buscar alternativas; contabiliza stepping stones e fragmentos urbanos intermediários (Qtd_Urbanos_na_Rota).
Quando desconectadas: Localiza até 3 elos com custo finito ligando diretamente os conjuntos alcançados por UC1 e UC2, ordenados por menor custo, e registra o quanto excedem custo_ref.

Exportação tabular e camada vetorial: Salva o ranking em CSV e adiciona ao projeto QGIS a camada temporária de memória Top5_Rotas_e_Gargalos_9Escalas com atributos de rank, custo do elo, custo da rota, distância e contagem de urbanos na rota.
Arquivo CSV: Lista ranqueada por espécie e escala (Rank_Rota, Status, Custo_Acumulado, Orcamento_Max_Elo, Distancia_Intervalos_m, Qtd_Stepping_Stones, Qtd_Urbanos_na_Rota e Sequencia_FIDs ou descrição do gargalo).
Camada adicionada ao projeto QGIS: todos os trechos extraídos nas 9 escalas (Rota_Otima_Rank1, Rota_Alternativa_Rank2..5 ou Gargalo_Bloqueio), com Tipo, Rank, Especie, Escala_m, FID_A, FID_B, Custo_Elo, Custo_Rota, Dist_m e Urb_Rota.
