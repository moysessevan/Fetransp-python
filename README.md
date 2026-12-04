# Códigos: Fenômenos de Transporte com Python

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python)

Bem-vindo ao repositório de códigos do livro *"Fenômenos de Transporte com Python: Escoamento, transferência de calor e massa em processos de alimentos"* (Volume 2 da *Série Engenharia de Alimentos Computacional* — Selo Domínio Discreto).

Este repositório reúne os **45 Jupyter Notebooks** (`.ipynb`) apresentados ao longo da obra, integrando a formulação fenomenológica dos três mecanismos de transporte (quantidade de movimento, calor e massa) à computação científica em Python (`CoolProp`, `NumPy`, `SciPy`, `Matplotlib`, `Pandas` e `SymPy`).

---

## 📂 Estrutura do Repositório

### Parte I — Fundamentos e Transporte de Quantidade de Movimento

#### Capítulo 1 — Introdução aos Fenômenos de Transporte e Análise Dimensional
Este capítulo introduz a unidade conceitual entre os transportes de quantidade de movimento, calor e massa, o cálculo de propriedades de transporte via `CoolProp` e a sistematização de grupos adimensionais.

- **`cap01_ex01_difusividades_coolprop.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap01_ex01_difusividades_coolprop.ipynb)
  - *Descrição:* Consulta de propriedades termofísicas e cálculo comparativo das difusividades de momento ($\nu$), térmica ($\alpha$) e mássica ($D_{AB}$), além dos números de Prandtl e Schmidt com `CoolProp`.
- **`cap01_ex02_teorema_pi_sympy.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap01_ex02_teorema_pi_sympy.ipynb)
  - *Descrição:* Determinação simbólica de grupos adimensionais pelo Teorema $\Pi$ de Buckingham utilizando álgebra linear com `SymPy`.
- **`cap01_ex03_scaleup_semelhanca.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap01_ex03_scaleup_semelhanca.ipynb)
  - *Descrição:* Análise de semelhança geométrica, cinemática e dinâmica aplicada ao escalonamento (*scale-up*) de equipamentos de processamento de alimentos.

#### Capítulo 2 — Reologia de Alimentos e Fluidos Não Newtonianos
Este capítulo trata da caracterização reológica de fluidos alimentícios, do ajuste de modelos constitutivos e de seus impactos no escoamento laminar e no bombeamento.

- **`cap02_ex01_ajuste_reograma.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap02_ex01_ajuste_reograma.ipynb)
  - *Descrição:* Ajuste não linear de dados experimentais de reogramas aos modelos Lei da Potência (Ostwald–de Waele), Herschel–Bulkley, Bingham e Casson via `scipy.optimize.curve_fit`.
- **`cap02_ex02_perfil_velocidade_metzner_reed.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap02_ex02_perfil_velocidade_metzner_reed.ipynb)
  - *Descrição:* Traçado de perfis de velocidade laminar em dutos circulares e cálculo do número de Reynolds generalizado de Metzner–Reed ($\text{Re}_{\text{MR}}$) para fluidos não newtonianos.
- **`cap02_ex03_arrhenius_bombeamento.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap02_ex03_arrhenius_bombeamento.ipynb)
  - *Descrição:* Modelagem da dependência da viscosidade aparente com a temperatura (equação de Arrhenius) e análise de impacto na potência de bombeamento.

#### Capítulo 3 — Estática dos Fluidos e Balanços Macroscópicos em Escoamentos
Este capítulo aplica os princípios da hidrostática e os balanços integrais de massa e quantidade de movimento em volumes de controle para equipamentos industriais.

- **`cap03_ex01_manometria_diferencial.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap03_ex01_manometria_diferencial.ipynb)
  - *Descrição:* Resolução de problemas de manometria diferencial em tubulações e vasos pressurizados de processo.
- **`cap03_ex02_forca_hidrostatica_escotilha.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap03_ex02_forca_hidrostatica_escotilha.ipynb)
  - *Descrição:* Cálculo da força hidrostática resultante e da posição do centro de pressão em escotilhas submersas de tanques de armazenamento.
- **`cap03_ex03_forca_curva_redutora.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap03_ex03_forca_curva_redutora.ipynb)
  - *Descrição:* Balanço macroscópico de quantidade de movimento para determinação das forças de ancoragem em uma curva redutora de tubulação.
- **`cap03_ex04_esvaziamento_tanque.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap03_ex04_esvaziamento_tanque.ipynb)
  - *Descrição:* Balanço de massa em regime transiente e integração numérica do tempo de esvaziamento de tanques por gravidade.

#### Capítulo 4 — Equação da Energia Mecânica, Perda de Carga e Bombeamento
Este capítulo desenvolve o dimensionamento hidráulico de linhas sanitárias para fluidos newtonianos e não newtonianos, incluindo seleção de bombas e análise de cavitação.

- **`cap04_ex01_dimensionamento_linha_sanitaria.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap04_ex01_dimensionamento_linha_sanitaria.ipynb)
  - *Descrição:* Cálculo iterativo do fator de atrito (Colebrook–White), perdas de carga distribuídas e localizadas e potência hidráulica em tubulação sanitária.
- **`cap04_ex02_ponto_operacao_npsh.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap04_ex02_ponto_operacao_npsh.ipynb)
  - *Descrição:* Determinação numérica do ponto de operação bomba–sistema e verificação da margem de cavitação ($\text{NPSH}_d$ vs. $\text{NPSH}_r$).
- **`cap04_ex03_dodge_metzner_nao_newtoniano.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap04_ex03_dodge_metzner_nao_newtoniano.ipynb)
  - *Descrição:* Cálculo do fator de atrito em regime turbulento e da queda de pressão para fluidos não newtonianos pela correlação implícita de Dodge–Metzner.

#### Capítulo 5 — Balanços Diferenciais de Momento, Camada Limite e Escoamento Externo
Este capítulo explora soluções diferenciais exatas de escoamentos laminares, a teoria da camada limite hidrodinâmica e o arraste sobre partículas em escoamento externo.

- **`cap05_ex01_solucao_blasius_shooting.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap05_ex01_solucao_blasius_shooting.ipynb)
  - *Descrição:* Integração numérica da equação diferencial de Blasius para camada limite sobre placa plana utilizando o método do tiro (*shooting method*).
- **`cap05_ex02_filme_descendente.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap05_ex02_filme_descendente.ipynb)
  - *Descrição:* Modelagem do perfil de velocidade, espessura de película e vazão em escoamento laminar de filme descendente aplicado a evaporadores.
- **`cap05_ex03_sedimentacao_schiller_naumann.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap05_ex03_sedimentacao_schiller_naumann.ipynb)
  - *Descrição:* Cálculo iterativo da velocidade terminal de sedimentação de partículas utilizando a correlação de arraste de Schiller–Naumann.

---

### Parte II — Transferência de Calor por Condução

#### Capítulo 6 — Fundamentos da Condução e Propriedades Térmicas de Alimentos
Este capítulo aborda a predição composicional de propriedades termofísicas de alimentos e a condução unidimensional em regime permanente em geometrias planas e cilíndricas.

- **`cap06_ex01_choi_okos_alimentos.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap06_ex01_choi_okos_alimentos.ipynb)
  - *Descrição:* Estimativa de condutividade térmica, massa específica, calor específico e difusividade térmica de alimentos em função da composição centesimal e da temperatura pelos modelos de Choi & Okos.
- **`cap06_ex02_parede_camara_frigorifica.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap06_ex02_parede_camara_frigorifica.ipynb)
  - *Descrição:* Análise de resistências térmicas em série, perfil de temperatura e verificação do ponto de orvalho em paredes compostas de câmaras frigoríficas.
- **`cap06_ex03_tubulacao_vapor_isolamento.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap06_ex03_tubulacao_vapor_isolamento.ipynb)
  - *Descrição:* Cálculo de perdas térmicas em tubulações cilíndricas de vapor, avaliação do raio crítico de isolamento e análise técnico-econômica da espessura isolante.

#### Capítulo 7 — Equação Diferencial da Energia e Condução Multidimensional
Este capítulo estuda a condução com geração interna de energia, a transferência de calor em superfícies estendidas e a solução numérica de condução bidimensional.

- **`cap07_ex01_aquecimento_ohmico.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap07_ex01_aquecimento_ohmico.ipynb)
  - *Descrição:* Modelagem da condução unidimensional com geração volumétrica interna de calor aplicada ao aquecimento ôhmico de alimentos.
- **`cap07_ex02_desempenho_aletas.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap07_ex02_desempenho_aletas.ipynb)
  - *Descrição:* Análise de perfil de temperatura, eficiência, efetividade e taxa de transferência de calor em aletas de diferentes geometrias.
- **`cap07_ex03_conducao_2d_diferencas_finitas.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap07_ex03_conducao_2d_diferencas_finitas.ipynb)
  - *Descrição:* Solução da equação de Laplace/Poisson em regime permanente bidimensional pelo Método das Diferenças Finitas (MDF) com visualização de mapas isotérmicos.

#### Capítulo 8 — Condução em Regime Transiente e Penetração de Calor em Alimentos
Este capítulo apresenta soluções analíticas para o aquecimento e resfriamento transiente de alimentos e sua aplicação direta na avaliação de processos térmicos.

- **`cap08_ex01_resfriamento_ervilhas.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap08_ex01_resfriamento_ervilhas.ipynb)
  - *Descrição:* Avaliação do número de Biot, análise de capacitância global e solução em série de Fourier para o resfriamento transiente de ervilhas (geometria esférica).
- **`cap08_ex02_esterilizacao_pure_abobora.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap08_ex02_esterilizacao_pure_abobora.ipynb)
  - *Descrição:* Condução transiente em cilindro finito por superposição de soluções e integração da letalidade térmica ($F_0$) na esterilização de purê de abóbora enlatado.

#### Capítulo 9 — Condução Transiente Numérica e Mudança de Fase (Congelamento)
Este capítulo dedica-se à predição de tempos de congelamento por métodos semiempíricos e à simulação numérica de condução com propriedades variáveis e mudança de fase.

- **`cap09_ex01_plank_vs_pham_congelamento.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap09_ex01_plank_vs_pham_congelamento.ipynb)
  - *Descrição:* Comparação computacional das equações de Plank e de Pham para estimativa do tempo de congelamento de produtos alimentícios.
- **`cap09_ex02_simulacao_numerica_congelamento.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap09_ex02_simulacao_numerica_congelamento.ipynb)
  - *Descrição:* Simulação transiente por diferenças finitas com formulação de calor específico aparente para capturar a evolução da fração de gelo durante o congelamento.

---

### Parte III — Transferência de Calor por Convecção e Radiação

#### Capítulo 10 — Fundamentos da Convecção e Convecção Forçada Externa
Este capítulo desenvolve o uso de correlações adimensionais para o cálculo do coeficiente convectivo externo em placas, esferas e cilindros.

- **`cap10_ex01_bandeja_secagem_placa_plana.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap10_ex01_bandeja_secagem_placa_plana.ipynb)
  - *Descrição:* Cálculo do coeficiente convectivo local e médio sobre bandejas de secagem utilizando correlações de placa plana em regime laminar e turbulento.
- **`cap10_ex02_hydrocooling_laranjas_whitaker.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap10_ex02_hydrocooling_laranjas_whitaker.ipynb)
  - *Descrição:* Modelagem do pré-resfriamento por água gelada (*hydrocooling*) de laranjas empregando a correlação de Whitaker para esferas.
- **`cap10_ex03_churchill_bernstein_cilindro.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap10_ex03_churchill_bernstein_cilindro.ipynb)
  - *Descrição:* Determinação do número de Nusselt e da taxa de transferência de calor em escoamento cruzado sobre cilindros via correlação de Churchill–Bernstein.

#### Capítulo 11 — Convecção Forçada Interna, Convecção Natural e Trocadores de Calor
Este capítulo aborda o escoamento interno em tubulações, a convecção natural em tanques e o dimensionamento térmico de trocadores de calor industriais.

- **`cap11_ex01_conveccao_interna_gnielinski.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap11_ex01_conveccao_interna_gnielinski.ipynb)
  - *Descrição:* Cálculo do coeficiente convectivo em escoamento interno turbulento de transição e plenamente desenvolvido pela correlação de Gnielinski.
- **`cap11_ex02_conveccao_natural_tanque.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap11_ex02_conveccao_natural_tanque.ipynb)
  - *Descrição:* Avaliação das perdas térmicas por convecção natural nas paredes externas de um tanque de processo utilizando correlações em função do número de Rayleigh.
- **`cap11_ex03_trocador_pasteurizador_dmlt_nut.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap11_ex03_trocador_pasteurizador_dmlt_nut.ipynb)
  - *Descrição:* Dimensionamento térmico e análise de desempenho de um trocador de calor pasteurizador pelos métodos da Diferença Média Logarítmica de Temperatura (DMLT) e $\varepsilon\text{-NUT}$.

#### Capítulo 12 — Radiação Térmica, Ebulição e Condensação
Este capítulo cobre a transferência de calor por radiação entre superfícies e os fenômenos convectivos com mudança de fase em evaporadores e trocadores.

- **`cap12_ex01_forno_panificacao_radiacao.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap12_ex01_forno_panificacao_radiacao.ipynb)
  - *Descrição:* Modelagem da troca térmica combinada por radiação (rede de resistências radiativas entre superfícies cinzentas) e convecção em um forno de panificação.
- **`cap12_ex02_ebulicao_rohsenow_coolprop.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap12_ex02_ebulicao_rohsenow_coolprop.ipynb)
  - *Descrição:* Cálculo do fluxo de calor na ebulição nucleada em piscina pela correlação de Rohsenow integrada às propriedades de saturação do `CoolProp`.
- **`cap12_ex03_condensacao_feixe_tubos.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap12_ex03_condensacao_feixe_tubos.ipynb)
  - *Descrição:* Estimativa do coeficiente de transferência de calor e da taxa de condensação de vapor sobre feixes de tubos horizontais pela teoria de Nusselt.

---

### Parte IV — Transferência de Massa e Fenômenos Acoplados

#### Capítulo 13 — Fundamentos da Difusão Mássica em Regime Permanente e Transiente
Este capítulo aplica a Primeira e a Segunda Leis de Fick à permeação em embalagens poliméricas e à difusão transiente em matrizes sólidas alimentícias.

- **`cap13_ex01_vida_prateleira_embalagem.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap13_ex01_vida_prateleira_embalagem.ipynb)
  - *Descrição:* Modelagem da permeação de vapor d'água ou oxigênio através de filmes poliméricos para estimativa da vida de prateleira de alimentos embalados.
- **`cap13_ex02_salga_queijo_crank.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap13_ex02_salga_queijo_crank.ipynb)
  - *Descrição:* Solução analítica de Crank para difusão mássica transiente aplicada ao perfil de concentração e ganho de sal na salga de queijos.

#### Capítulo 14 — Transferência de Massa por Convecção e Entre Fases
Este capítulo desenvolve a analogia entre transferência de calor e massa, as correlações de Sherwood e o dimensionamento de equipamentos de contato contínuo.

- **`cap14_ex01_evaporacao_bandeja_sherwood.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap14_ex01_evaporacao_bandeja_sherwood.ipynb)
  - *Descrição:* Determinação do coeficiente convectivo de massa via correlações de Sherwood e cálculo da taxa de evaporação de água em bandeja aberta.
- **`cap14_ex02_carbonatacao_coluna_htu_ntu.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap14_ex02_carbonatacao_coluna_htu_ntu.ipynb)
  - *Descrição:* Dimensionamento da altura de recheio de uma coluna de absorção para carbonatação de bebidas pelo método $\text{HTU}\text{-}\text{NTU}$.

#### Capítulo 15 — Transferência Simultânea de Calor e Massa em Alimentos
Este capítulo integra os balanços acoplados de energia e espécies químicas em processos psicrométricos, de secagem e de resfriamento evaporativo.

- **`cap15_ex01_secagem_batata_psicrometria.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap15_ex01_secagem_batata_psicrometria.ipynb)
  - *Descrição:* Cálculos psicrométricos e modelagem acoplada da secagem convectiva de fatias de batata nos períodos de taxa constante e decrescente.
- **`cap15_ex02_torre_resfriamento_merkel.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap15_ex02_torre_resfriamento_merkel.ipynb)
  - *Descrição:* Dimensionamento de uma torre de resfriamento de água pelo método integral de Merkel com integração numérica via `SciPy`.

---

### Parte V — Projetos Integradores de Engenharia

#### Capítulo 16 — Aprendizagem Baseada em Projetos (ABP) em Fenômenos de Transporte
Este capítulo consolida os conceitos das Partes I a IV em quatro estudos de caso integradores que combinam escoamento, transferência de calor, transferência de massa e otimização de processos.

- **`cap16_abp01_pasteurizacao_polpa_manga.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap16_abp01_pasteurizacao_polpa_manga.ipynb)
  - *Descrição:* Projeto integrado de uma linha de pasteurização de polpa de manga não newtoniana (reologia, perda de carga, dimensionamento térmico e segurança microbiológica).
- **`cap16_abp02_tunel_congelamento_iqf.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap16_abp02_tunel_congelamento_iqf.ipynb)
  - *Descrição:* Simulação e dimensionamento de um túnel de congelamento rápido individual (*IQF*) acoplando convecção externa, propriedades variáveis e tempo de congelamento.
- **`cap16_abp03_secador_recirculacao_ar.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap16_abp03_secador_recirculacao_ar.ipynb)
  - *Descrição:* Balanços psicrométricos de massa e energia em secador convectivo com recirculação parcial de ar para otimização do consumo energético.
- **`cap16_abp04_otimizacao_esterilizacao_nutrientes.ipynb`** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/fenomenos-transporte-python/blob/main/cap16_abp04_otimizacao_esterilizacao_nutrientes.ipynb)
  - *Descrição:* Otimização de perfis tempo–temperatura de esterilização térmica balanceando a letalidade comercial ($F_0$) e a retenção de nutrientes termolábeis.

---

## 🚀 Como Utilizar

Todos os arquivos deste repositório estão no formato Jupyter Notebook (`.ipynb`).

### Opção 1 — Google Colab (Recomendado)
1. Clique diretamente no botão **Open in Colab** ao lado de qualquer notebook listado acima.
2. No Colab, `numpy`, `scipy`, `matplotlib`, `pandas` e `sympy` já vêm pré-instalados; basta executar a primeira célula (`!pip install -q CoolProp`) para habilitar o `CoolProp` na sessão.

### Opção 2 — Execução Local (Jupyter / VS Code)
Clone o repositório e instale as dependências necessárias em seu ambiente Python 3:

```bash
git clone [https://github.com/moysessevan/fenomenos-transporte-python.git](https://github.com/moysessevan/fenomenos-transporte-python.git)
cd fenomenos-transporte-python
pip install CoolProp numpy pandas matplotlib scipy sympy jupyter
