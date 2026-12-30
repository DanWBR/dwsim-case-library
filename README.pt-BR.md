# Biblioteca de Casos DWSIM

[English](README.md) | **Português**

Uma coleção comunitária de casos de processos industriais reais modelados no [DWSIM](https://dwsim.org): destilação de cru, hidrotratamento, processamento de gás, sistemas de separação e reação, e muito mais. Cada caso documenta o processo, as escolhas termodinâmicas, as dicas de ajuste e convergência e, quando permitido, uma comparação com dados de planta ou de software comercial e o próprio arquivo de fluxograma do DWSIM.

O objetivo é simples: encurtar a curva de aprendizado de novos usuários e mostrar o que o DWSIM faz em problemas industriais, usando exemplos contribuídos por engenheiros que de fato operam esses processos.

## O que entra aqui

- Casos de processo com contexto suficiente para que outro engenheiro os reproduza.
- As escolhas de pacote termodinâmico e o raciocínio por trás delas.
- Notas práticas de ajuste e convergência (estimativas iniciais, parâmetros do solver, o que observar).
- Opcional: o arquivo de fluxograma do DWSIM (`.dwxmz`).
- Casos que precisam do DWSIM Patreon Edition (a Pipe Network, os pacotes de eletrólitos, CCUS ou líquidos iônicos, o Operator Training e os demais componentes Patreon). O DWSIM de código aberto os marca na aba Case Library, para que seus usuários saibam que o caso não abre ali. Veja [Casos que usam o DWSIM Patreon Edition](CONTRIBUTING.pt-BR.md#casos-que-usam-o-dwsim-patreon-edition).
- Opcional: uma comparação dos resultados do DWSIM com dados de planta ou de outro simulador, **somente quando você tem permissão para publicar essa comparação** (veja [Confidencialidade e licenciamento](#confidencialidade-e-licenciamento)).

## O que não entra aqui

- Dados de planta confidenciais ou proprietários que você não tem o direito de publicar.
- Comparações de benchmark que a licença de uma ferramenta comercial proíbe publicar.
- Dados pessoais de qualquer tipo.
- Dúvidas de suporte. Use o [DWSIM Discussions](https://github.com/DanWBR/dwsim10/discussions) para isso.

## Navegar pelos casos

| Categoria | Pasta | Exemplos |
|---|---|---|
| Destilação de cru e a vácuo | [`cases/crude-distillation`](cases/crude-distillation) | torre atmosférica, torre de vácuo |
| Conversão de refino | [`cases/refining-conversion`](cases/refining-conversion) | FCC, reforma, coqueamento, alquilação |
| Hidrotratamento e hidrocraqueamento | [`cases/hydrotreating`](cases/hydrotreating) | HDS de diesel, hidrotratamento de nafta |
| Processamento de gás | [`cases/gas-processing`](cases/gas-processing) | desidratação, adoçamento com amina, recuperação de LGN |
| Captura e uso de carbono | [`cases/carbon-capture`](cases/carbon-capture) | captura de CO2 com amina, transporte e armazenamento |
| Processos de separação | [`cases/separation-processes`](cases/separation-processes) | destilação, absorção, extração |
| Sistemas de reação | [`cases/reaction-systems`](cases/reaction-systems) | reatores, cinética, equilíbrio |
| Bioprocessos | [`cases/bioprocesses`](cases/bioprocesses) | digestão anaeróbia, fermentação, biogás, tratamento de efluentes |
| Eletrólitos e sistemas aquosos | [`cases/electrolytes-and-aqueous`](cases/electrolytes-and-aqueous) | água ácida, gás ácido, salmouras, água do mar |
| Energia limpa | [`cases/clean-energy`](cases/clean-energy) | células a combustível, eletrolisadores, hidrogênio |
| Escoamento de fluidos e tubulação | [`cases/fluid-flow-and-piping`](cases/fluid-flow-and-piping) | redes de tubulação, hidráulica, alívio |
| Integração energética e utilidades | [`cases/heat-integration-utilities`](cases/heat-integration-utilities) | redes de trocadores, fornos, chillers, vapor |
| Treinamento de operadores | [`cases/operator-training`](cases/operator-training) | plantas dinâmicas com alarmes, intertravamentos, telas de operador e cenários pontuados para o Simulador de Treinamento de Operadores |
| Gêmeo digital | [`cases/digital-twin`](cases/digital-twin) | modelos dinâmicos que seguem uma planta por dados ao vivo ou gravados, com resíduos e saúde dos equipamentos |
| Segurança de processos | [`cases/process-safety`](cases/process-safety) | estudos de HAZOP e APR completos, salvos com seus fluxogramas |
| Outros processos | [`cases/other`](cases/other) | qualquer coisa que não se encaixe acima |

Cada caso é uma pasta com um `README.md` construído a partir do [modelo de caso](templates/CASE_TEMPLATE.md), mais os arquivos que ele precisar.

### Casos publicados

A biblioteca tem 97 casos, listados aqui por categoria.

| Caso | Categoria | Destaques |
|---|---|---|
| [Torre atmosférica de petróleo: solver inside-out](cases/crude-distillation/atmospheric-crude-tower-inside-out) | crude-distillation | um petróleo médio inteiro a 360 C, 81 % vaporizado, numa torre de 20 estágios com retiradas de querosene e diesel; o solver Inside-Out (Patreon nível 2) converge em fração de segundo |
| [Torre atmosférica com vapor de retificação e água livre](cases/crude-distillation/atmospheric-crude-tower-steam-stripping) | crude-distillation | sem refervedor, 3 kg/s de vapor de retificação e a água livre decantada no condensador; o ponto de fulgor do resíduo sobe de 187 para 201 C (Patreon nível 2) |
| [Fracionamento de destilados de primeira destilação: curvas dos produtos](cases/crude-distillation/straight-run-distillate-curves) | crude-distillation | curvas PEV, D86, D1160, D2887 e EFV de cada corte com ponto de fulgor, densidades, viscosidades e índice de cetano, conferidas contra o Jet A-1 e a EN 590 |
| [Fracionamento de destilados de primeira destilação: especificações secundárias](cases/crude-distillation/straight-run-distillate-secondary-specs) | crude-distillation | pontos de 95 % D86 do querosene e do diesel de 259 e 377 C atingidos movendo as vazões das retiradas laterais, em três iterações externas |
| [Combustível sustentável de aviação de óleo de pinhão-manso por HEFA](cases/hydrotreating/sustainable-aviation-fuel-hefa-from-jatropha-oil) | hydrotreating | hidrotratamento, hidrocraqueamento e fracionamento na base de projeto do NREL, com o querosene conferido contra a ASTM D7566 |
| [Compressor booster de gás combustível sobre seu mapa de desempenho](cases/gas-processing/compressor-performance-map) | gas-processing | mapa de altura e rendimento a 8000 / 10000 / 12000 rpm, interpolado a 11000 rpm; 44,0 kW |
| [Controle de ponto de orvalho de gás natural (JT auto-refrigerado)](cases/gas-processing/natural-gas-dew-point-control) | gas-processing | trocador gás-gás + válvula JT fechados com reciclo; recuperação de LGN; C5 no gás de venda cai pela metade |
| [Turboexpansor de letdown sobre seu mapa de potência medido](cases/gas-processing/turboexpander-performance-map) | gas-processing | mapa de potência a 14000 / 18000 / 22000 rpm; 300,5 kW a 20000 rpm, gás saindo a 230 K |
| [BECCS em uma usina de cana](cases/carbon-capture/beccs-fermentation-co2-dense-phase-pipeline) | carbon-capture | CO2 da fermentação comprimido, desidratado e transportado por duto em fase densa |
| [Captura de CO2 pré-combustão com um líquido iônico](cases/carbon-capture/ionic-liquid-precombustion-capture) | carbon-capture | absorção física em [hmim][Tf2N] (PC-SAFT) a 40 bar, regenerado só por pressão; 99,2 % do CO2 capturado, 99,6 % do H2 recuperado; dois reciclos fechados |
| [Captura de CO2 pós-combustão com MEA](cases/carbon-capture/post-combustion-co2-capture-mea) | carbon-capture | a planta piloto de Kaiserslautern |
| [Coluna benzeno/tolueno em dinâmica](cases/separation-processes/benzene-toluene-column-dynamics) | separation-processes | hidráulica dos pratos do dimensionamento de internos; controle de nível e pressão num degrau de 10 % na alimentação por uma hora |
| [Parada da coluna benzeno/tolueno](cases/separation-processes/benzene-toluene-column-shutdown) | separation-processes | corte da alimentação, rampa do refervedor a zero sob refluxo total, tambor e fundo drenados pelos controladores de nível |
| [Partida da coluna benzeno/tolueno](cases/separation-processes/benzene-toluene-column-startup) | separation-processes | de uma coluna vazia e fria a 1 atm ao estado estacionário de projeto em duas horas: enchimento, rampa do refervedor, pressurização, refluxo, malhas de nível em automático |
| [Destilação benzeno/tolueno com preaquecimento](cases/separation-processes/benzene-toluene-distillation) | separation-processes | preaquecedor especificado por UA; 99,99 % no topo / 99,98 % no fundo |
| [Cachaça em alambique](cases/separation-processes/cachaca-pot-still-batch-distillation) | separation-processes | destilação em batelada no modo dinâmico do DWSIM, cortada em cabeça, coração e cauda, contra um alambique de laboratório |
| [Desvolatilização de copolímero](cases/separation-processes/copolymer-devolatilization) | separation-processes | copolímero por segmentos no PC-SAFT (etileno-co-propileno); fundido com 99,8 % em massa |
| [Destilaria de etanol](cases/separation-processes/ethanol-distillery) | separation-processes | fermentação → degaseificação → coluna de 25 estágios; destilado abaixo do azeótropo |
| [Liofilização de uma solução de manitol a 5 % em frascos](cases/separation-processes/freeze-drying-mannitol-solution-vials) | separation-processes | Bloco Lyophilizer (Patreon): congelamento, secagem primária a 150 mTorr com prateleiras a -5 °C e secagem secundária de 20000 frascos, com parâmetros publicados do frasco e da torta; secagem primária de 12,8 h, ciclo de 21,9 h, tempos de secagem a até 5 % dos medidos |
| [Liofilização de uma solução de sacarose a 5 % em frascos](cases/separation-processes/freeze-drying-sucrose-solution-vials) | separation-processes | Bloco Lyophilizer (Patreon) para um produto com temperatura de colapso baixa: prateleiras a -30 °C e 65 mTorr mantêm a torta abaixo de -35 °C, com secagem primária de 37,4 h; o mapa de operação encontra um ponto mais rápido que respeita o limite |
| [Destilação de etanol hidratado com vapor direto](cases/separation-processes/hydrated-ethanol-distillation-live-steam) | separation-processes | colunas A e B-B1 de uma destilaria brasileira, aquecidas por borbotagem |
| [Cristalização do ibuprofeno por antissolvente com recuperação do etanol](cases/separation-processes/ibuprofen-antisolvent-crystallization-ethanol-recovery) | separation-processes | solução em etanol cristalizada com água a 25 °C num Cristalizador em modo antissolvente, NRTL ternário ajustado a solubilidades publicadas (reproduz também as duas fases líquidas observadas a 40 °C), filtro, secador, coluna de etanol e reciclo dos dois solventes: rendimento de 98,6 %, refervedor de 573 kW |
| [Secagem por contato a vácuo de uma torta de ibuprofeno](cases/separation-processes/ibuprofen-cake-vacuum-contact-drying) | separation-processes | Bloco Contact Dryer (Patreon): um filtro-secador agitado com camisa a 55 °C e 50 mbar seca bateladas de 1000 kg de torta úmida de heptano em 5,1 h, até 1000 ppm de heptano contra o limite de 5000 ppm do ICH Q3C; condensador para o solvente |
| [Cristalização do ibuprofeno por resfriamento com reciclo do licor-mãe](cases/separation-processes/ibuprofen-cooling-crystallization-with-recycle) | separation-processes | dissolução em n-heptano, Cristalizador com a solubilidade de um par NRTL ajustado, filtro rotativo, secador a vácuo, purga e reciclo com aceleração de Wegstein: rendimento de 97,5 % a 99,2 % em massa com 10 % de purga, contra 81,5 % em uma passagem |
| [Troca de solvente do ibuprofeno, de etanol para n-heptano](cases/separation-processes/ibuprofen-solvent-swap-ethanol-to-heptane) | separation-processes | uma coluna retira o etanol pelo topo com o heptano do azeótropo dos dois, o fundo segue para um Cristalizador por resfriamento em heptano, com filtro, secador a vácuo e reciclo do licor-mãe: rendimento de 99,7 %, 1,60 kg de heptano por kg de produto |
| [Desterpenação de óleo de laranja prensado a frio com CO2 supercrítico](cases/separation-processes/orange-oil-deterpenation-supercritical-co2) | separation-processes | uma coluna em contracorrente e o seu ciclo de CO2 |
| [Desidratação de PEG](cases/separation-processes/peg-dewatering) | separation-processes | associação no PC-SAFT (PEG/água com ligações de hidrogênio); evaporação a vácuo até ~70 % em massa |
| [Ponto de névoa de solução polimérica](cases/separation-processes/polymer-cloud-point) | separation-processes | separação líquido-líquido PC-SAFT de polipropileno/n-pentano; divisão com estimativa automática |
| [Desvolatilização de poliestireno](cases/separation-processes/polymer-devolatilization) | separation-processes | flash PC-SAFT de polímero não volátil; fundido com 99 % em massa, 99,7 % do solvente recuperado |
| [Óleo de reservatório de um relatório PVT a uma separação em dois estágios](cases/separation-processes/reservoir-oil-pvt-two-stage-separation) | separation-processes | a Análise PVT divide o C7+, simula e ajusta os experimentos do relatório, e um teste de separador repetido com operações unitárias dá 133,5 Sm3/Sm3, a 2,4 % do laboratório |
| [Destilação da micela de óleo de soja](cases/separation-processes/soybean-oil-miscella-distillation) | separation-processes | os evaporadores e o stripper de hexano de uma esmagadora |
| [Síntese de amônia, passe único](cases/reaction-systems/ammonia-synthesis-single-pass) | reaction-systems | limitada pelo equilíbrio a 200 bar / 700 K; balanços atômicos H/N exatos |
| [Aspirina por acetilação do ácido salicílico](cases/reaction-systems/aspirin-acetylation-cooling-crystallization-acetic-acid-recovery) | reaction-systems | reação com anidrido acético, Cristalizador por resfriamento no licor da reação com NRTL ternário ajustado a 48 solubilidades publicadas, filtro, secador a vácuo e coluna a vácuo que retira o ácido acético do licor reciclado: 643 kg/h, rendimento de 98,5 % sobre o ácido salicílico |
| [Cumeno por alquilação do benzeno com propeno](cases/reaction-systems/cumene-by-benzene-alkylation) | reaction-systems | a planta de Luyben de 2010: reator tubular resfriado, reciclo de benzeno e duas colunas |
| [Eteno verde a partir de etanol hidratado](cases/reaction-systems/green-ethylene-from-hydrous-ethanol-plant) | reaction-systems | 200 kt/ano: quatro leitos adiabáticos de desidratação, quench, compressão, lavagem cáustica, secagem e splitter de C2 |
| [Ibuprofeno pela rota BHC em três etapas](cases/reaction-systems/ibuprofen-bhc-three-step-synthesis) | reaction-systems | acilação, hidrogenação e carbonilação do isobutilbenzeno com as conversões dos exemplos da patente, depois cristalização em n-heptano com sólidos nas correntes: 4,34 t/h a 99,0 % em massa, solubilidade a cerca de 8 % das medições |
| [Hidrogênio liberado de um carreador orgânico líquido](cases/reaction-systems/lohc-hydrogen-release-from-methylcyclohexane) | reaction-systems | metilciclo-hexano desidrogenado num reator catalítico aquecido pelos gases de exaustão de um motor, contra o modelo de reator de Usman e Cresswell |
| [Síntese de metanol a partir de gás de síntese](cases/reaction-systems/methanol-synthesis-syngas) | reaction-systems | reator de Gibbs + destilação; destilado com 99,8 mol% de MeOH |
| [MTBE por destilação reativa](cases/reaction-systems/mtbe-by-reactive-distillation) | reaction-systems | a coluna reativa de Seader e Henley em uma planta com lavagem com água, recuperação do metanol e dois reciclos; conversão do isobuteno de 97,4 % |
| [Paracetamol por acetilação do 4-aminofenol](cases/reaction-systems/paracetamol-acetylation-evaporative-crystallization) | reaction-systems | reação em ácido acético, remoção do ácido a vácuo, recristalização em etanol num Cristalizador evaporativo com par NRTL ajustado e as duas formas cristalinas do paracetamol, filtro, secador e reciclo do solvente: 399 kg/h, rendimento de 96,0 % sobre o 4-aminofenol |
| [Fábrica de ácido fosfórico pelo processo di-hidrato](cases/reaction-systems/phosphoric-acid-dihydrate-plant) | reaction-systems | 1000 t/d de P2O5 a partir de um concentrado tipo Tapira: digestor com resfriador flash a vácuo, filtro de fosfogesso, concentração a vácuo até 54 % e recuperação de flúor |
| [Planta de hidrogênio por reforma a vapor de metano](cases/reaction-systems/steam-methane-reforming-h2) | reaction-systems | dois reatores de Gibbs (reformador + shift); 89 % de conversão de CH4; balanço de carbono exato |
| [Polimerização do estireno em massa com recuperação do monômero](cases/reaction-systems/styrene-polymerization) | reaction-systems | reator de polimerização via radicais livres (método dos momentos); 78,5 % de conversão, Mn 20 000, PDI 1,50; monômero desvolatilizado |
| [Fábrica de ácido sulfúrico de dupla absorção queimando enxofre](cases/reaction-systems/sulfur-burning-double-contact-sulfuric-acid-plant) | reaction-systems | 3+1: queimador, quatro leitos do conversor, torres de secagem e de absorção num só circuito de ácido |
| [Fábrica de ureia com stripping de CO2](cases/reaction-systems/urea-co2-stripping-plant) | reaction-systems | 2000 t/d: pool condenser, reator, stripper e scrubber de alta pressão, recirculação de baixa pressão, evaporação a vácuo, perolação e dessorvedor de condensado |
| [Biogás para a rede](cases/bioprocesses/biogas-to-grid) | bioprocesses | digestor anaeróbio + upgrader de amina; caminho do H2S verificado de ponta a ponta |
| [Planta de remoção de nutrientes para reúso](cases/bioprocesses/bnr-plant-chemical-phosphorus-uv) | bioprocesses | 18446 m3/d: lodos ativados A2O com ASM2d, polimento de fósforo com FeCl3, filtro de areia e UV |
| [Planta de lodos ativados BSM1](cases/bioprocesses/bsm1-activated-sludge-plant) | bioprocesses | 18446 m3/d: ASM1 em dois tanques anóxicos e três aerados, reciclo de nitrato e decantador de Takacs de dez camadas, contra o Apêndice 4 do BSM1 a até 0,2 % |
| [BSM1 com a estratégia de controle padrão](cases/bioprocesses/bsm1-closed-loop-control) | bioprocesses | malha de OD no tanque 5 e malha de nitrato no tanque 2 com as classes de sensor do BSM, sensor online de amônia e Monitor de Qualidade do Efluente, contra o Apêndice 5 do BSM1 a até 0,1 % |
| [BSM1 em modo dinâmico](cases/bioprocesses/bsm1-dynamic-weather) | bioprocesses | 14 d de tempo seco, chuva e tempestade a cada 15 min, com o afluente alimentado por um script do fluxograma, contra os resultados em malha aberta do relatório do BSM1 |
| [BSM1_LT, a avaliação de longo prazo do BSM1](cases/bioprocesses/bsm1-long-term-evaluation) | bioprocesses | 609 d do gerador de afluente do BSM com chuva e a temperatura sazonal, as malhas de controle do BSM1 e o Monitor de Qualidade do Efluente nos dias 245 a 609 |
| [BSM2 com gases de efeito estufa e energia](cases/bioprocesses/bsm2-greenhouse-gases-and-energy) | bioprocesses | ASM2d com o modelo de N2O NDHA, gasômetro, motor de cogeração, caldeira e flares: 7,2 % do N afluente como N2O, e 249 kW de eletricidade que cobrem 116 % da potência de sopradores e bombas |
| [BSM2 com remoção de fósforo e dosagem de ferro](cases/bioprocesses/bsm2-phosphorus-and-iron-dosing) | bioprocesses | ASM2d A2O com o pH de cada tanque, 350 kg Fe/d de cloreto férrico, e estruvita e fosfatos de cálcio no digestor: balanços de P e Fe fechados, 2,0 mg PT/L no efluente |
| [Tratamento de esgoto da planta inteira BSM2](cases/bioprocesses/bsm2-plant-wide-wastewater-treatment) | bioprocesses | 20648 m3/d: decantador primário, lodos ativados ASM1, adensador, digestor ADM1 com as interfaces do BSM2 e desaguamento, com as correntes laterais retornadas |
| [Etanol celulósico de palha de milho](cases/bioprocesses/cellulosic-ethanol-from-corn-stover) | bioprocesses | caso de projeto do NREL de 2011: pré-tratamento com ácido diluído, hidrólise enzimática, cofermentação e destilação até etanol anidro |
| [Ácido cítrico por fermentação de glicose](cases/bioprocesses/citric-acid-fermentation-evaporative-crystallization) | bioprocesses | Biorreator aeróbio, centrífuga, desgaseificação, Cristalizador evaporativo do ácido anidro a 60 °C com par NRTL ajustado a solubilidades tabeladas, filtro, secador a vácuo e reciclo do licor-mãe: 864 kg/h, 0,58 kg por kg de glicose |
| [Usina de etanol de milho por moagem a seco](cases/bioprocesses/corn-ethanol-dry-grind-plant) | bioprocesses | 143 t/h de milho (1,2 Mt/ano): liquefação do amido, SSF, destilação e peneira molecular, separação da fibra, decanter, evaporação, óleo de milho e secadores do DDG de alta proteína e do produto de fibra |
| [Tratamento de efluentes de laticínio](cases/bioprocesses/dairy-wastewater-treatment-plant) | bioprocesses | 900 m3/d: equalização, neutralização com NaOH, FeCl3, flotação por ar dissolvido e lodos ativados ASM2d com pré-desnitrificação |
| [Planta integrada de biogás e biometano](cases/bioprocesses/integrated-biogas-biomethane-upgrading-plant) | bioprocesses | dejeto suíno: digestor ADM1, dessulfurização com oxigênio, gasômetro, cogeração e upgrader PSA a 94 % de CH4 em 6 bar |
| [Tratamento de efluentes de fábrica de celulose kraft](cases/bioprocesses/kraft-mill-effluent-treatment-plant) | bioprocesses | fábrica de eucalipto branqueado de 1500 tsa/d: decantador primário e lodos ativados de baixa carga, contra os BAT-AELs do PP BREF |
| [Planta MBBR com desamonificação da água de rejeito](cases/bioprocesses/mbbr-plant-with-sidestream-deammonification) | bioprocesses | MBBR de quatro estágios com biofilmes unidimensionais e reator de nitritação parcial/anammox na água de rejeito: 11,5 mg N/L de nitrogênio total no efluente, contra 22,9 sem ele |
| [Planta de biorreator a membrana](cases/bioprocesses/membrane-bioreactor-plant) | bioprocesses | dois tanques anóxicos, dois aerados e um tanque de membranas: 45615 m2 de membrana, idade do lodo de 23,4 d, 10187 mg/L de SSLM no tanque de membranas e 0,57 kWh/m3 |
| [Tratamento de efluentes de fábrica de suco de laranja](cases/bioprocesses/orange-juice-effluent-treatment-plant) | bioprocesses | 2400 m3/d: equalização, neutralização, UASB com biogás e lodos ativados com pré-desnitrificação |
| [Tratamento de efluentes de refinaria](cases/bioprocesses/refinery-wastewater-treatment-plant) | bioprocesses | 250 m3/h: separador API, equalização, FeCl3, flotação por ar dissolvido e lodos ativados com pré-desnitrificação, contra o REF BREF |
| [Planta de reatores em batelada sequencial](cases/bioprocesses/sequencing-batch-reactor-plant) | bioprocesses | quatro reatores de 2500 m3 em ciclo de 4 h: o estado periódico em regime permanente e ciclos defasados em modo dinâmico, 0,615 mg N/L de amônia no efluente |
| [Usina de cana com destilaria anexa](cases/bioprocesses/sugarcane-mill-annexed-distillery) | bioprocesses | 500 t/h de cana, caldo dividido entre a fábrica de açúcar e o mosto com o mel final, Fermentador Alcoólico e colunas A e B: 19,4 t/h de etanol hidratado a 93,2 % m/m com retirada de óleo fúsel |
| [ETE com UASB e lodos ativados](cases/bioprocesses/uasb-activated-sludge-sewage-plant) | bioprocesses | 302 L/s, a partir da ETE brasileira de Saliba (2016): UASB, um tanque aerado de 6,1 h com o decantador de Takacs e o lodo ativado de descarte retornado ao UASB |
| [ETE com UASB e filtro biológico percolador](cases/bioprocesses/uasb-trickling-filter-sewage-plant) | bioprocesses | 302 L/s: UASB com biogás e metano dissolvido, filtro biológico percolador de alta taxa e o lodo húmico retornado ao UASB |
| [Planta de cloro-soda com membranas](cases/electrolytes-and-aqueous/membrane-chlor-alkali-plant) | electrolytes-and-aqueous | 433 t/d de cloro: sala de células bipolares, circuito de salmoura com descloração e purificação, secagem e liquefação do cloro e evaporação da soda a 50 % |
| [Dessalinização de água do mar por destilação de múltiplo efeito](cases/electrolytes-and-aqueous/multi-effect-distillation-seawater-desalination) | electrolytes-and-aqueous | a planta piloto de 14 efeitos da PSA |
| [e-Metanol de CO2 de fermentação e hidrogênio eletrolítico](cases/clean-energy/e-methanol-from-fermentation-co2) | clean-energy | uma malha de síntese com cinética catalítica, validada contra Pérez-Fortes et al. (2016) |
| [Hidrogênio verde: solar + eletrólise](cases/clean-energy/green-hydrogen-solar-electrolysis) | clean-energy | produção de H2 na lei de Faraday; ~48 kWh/kg |
| [Turbina hidrelétrica com recuperação de calor](cases/clean-energy/hydroelectric-heat-recovery) | clean-energy | 20,8 kW = ṁ·g·h·η exato |
| [Planta de propelente em Marte (ISRU)](cases/clean-energy/mars-isru-propellant-plant) | clean-energy | metano e oxigênio a partir da atmosfera marciana e da água do regolito |
| [Bomba dosadora sob controle de vazão (dinâmico)](cases/fluid-flow-and-piping/dosing-pump-flow-control-dynamics) | fluid-flow-and-piping | bomba de deslocamento positivo em malha de vazão: degrau de 1,894 para 2,6 kg/s, 240 para 329,4 rpm |
| [Rede de incêndio de um parque de tanques](cases/fluid-flow-and-piping/fire-water-network-tank-park) | fluid-flow-and-piping | bombas jockey, principal e reserva, anel de hidrantes e dois tanques com resfriamento e espuma: sete cenários da norma atendidos (ITs de São Paulo de 2019), sete casos de golpe de aríete dentro do PN 16 |
| [Anel de combate a incêndio de uma planta de GLP](cases/fluid-flow-and-piping/fire-water-ring-network) | fluid-flow-and-piping | rede de tubulação: anel de 6" e 4", as quatro condições da NBR 15186 e um incêndio aberto por eventos em dinâmica |
| [Campo de petróleo do reservatório à planta](cases/fluid-flow-and-piping/oil-field-reservoir-to-plant) | fluid-flow-and-piping | reservatório (OPM Flow) acoplado à rede de coleta e à planta de produção: 10 anos, 70,3 contra 77,1 milhões de STB com pressão de cabeça fixa |
| [Bomba de água de resfriamento com inversor de frequência](cases/fluid-flow-and-piping/pump-variable-frequency-drive) | fluid-flow-and-piping | curvas medidas a 1450 e 1750 rpm, lidas e interpoladas a 1600 rpm: 62,8 m, 69,7 % |
| [Ciclo de refrigeração a propano (malha fechada)](cases/heat-integration-utilities/propane-refrigeration-cycle) | heat-integration-utilities | primeira lei fecha < 0,01 %; COP 2,62 |
| [Chiller de R-410A resfriado a água](cases/heat-integration-utilities/r410a-water-cooled-chiller) | heat-integration-utilities | ciclo de compressão de vapor com a equação de estado de referência do CoolProp, trocadores em contracorrente e conferência contra tabelas publicadas do R-410A |
| [Ciclo Brayton de CO2 supercrítico com recompressão](cases/heat-integration-utilities/sco2-recompression-brayton-cycle) | heat-integration-utilities | o ponto de projeto de um piloto de 10 MWe, com os recuperadores em pinch perto do ponto crítico do CO2 |
| [Cogeração a vapor com turbina de contrapressão de uma usina de cana](cases/heat-integration-utilities/sugar-mill-back-pressure-cogeneration) | heat-integration-utilities | 150 t/h de vapor a 6700 kPa e 520 °C por uma turbina de contrapressão até 250 kPa: 27,1 MW e 94,9 MW de calor de processo, conferidos à mão contra a IAPWS-95 |
| [Resfriador de descarga de compressor com vaso de knock-out e pacote de cenários](cases/operator-training/compressor-aftercooler-ots) | operator-training | malha de temperatura no duty de resfriamento; falta de água de resfriamento, transmissores congelado e com deriva, válvula de nível travada, falha de ar; passo de 2 s |
| [Separador gás-líquido: a planta do curso de OTS](cases/operator-training/gas-liquid-separator-ots) | operator-training | malhas de pressão e nível; válvula de alimentação falha aberta em 01:00, H em 02:40, HH em 03:20, trip em 03:25; exercício pontuado, intertravamento e duas telas de operador |
| [Trem de separação em dois estágios com pacote de cenários](cases/operator-training/two-stage-separation-ots) | operator-training | separadores de 30 bar e 8 bar, controlador de nível lendo um transmissor; sete cenários incl. blow-by de gás, com os tempos de alarme medidos; dois relatórios de exemplo |
| [Gêmeo digital do resfriador de descarga de compressor com o registro da planta dentro do arquivo](cases/digital-twin/compressor-aftercooler-digital-twin) | digital-twin | duas horas de dados da planta guardadas no arquivo e reproduzidas a 10x; o gêmeo encontra uma perda oculta de 30 % do duty de resfriamento e acompanha um degrau de 20 % na vazão de gás |
| [HAZOP e LOPA de um trem de separação em dois estágios](cases/process-safety/hazop-two-stage-separation) | process-safety | estudo IEC 61882 em inglês e português: 3 nós, 57 causas quantificadas no modelo e no tempo, 8 causas classificadas e 8 ações, e a LOPA das 6 causas graves com os SIL alvo, com os relatórios em PDF e Excel |
| [Análise preliminar de riscos (APR) de um trem de separação em dois estágios](cases/process-safety/pha-two-stage-separation) | process-safety | 28 hipóteses acidentais a partir dos vazamentos e seus efeitos, classificadas pela equipe (moderadas 21 -> 1), com áreas classificadas, locação de prédios, água de incêndio e rotas de fuga |
| [Gestão de mudança de um trem de separação em dois estágios](cases/process-safety/moc-two-stage-separation) | process-safety | PIC-200 de 8 para 9 bar e o alarme H do PIT-200 em 11 bar, em inglês e português: 2 diferenças, 20 itens atingidos no HAZOP, na LOPA e no treinamento, 12 causas rodadas de novo (o tempo de segurança do processo da PV-200 falha fechada cai de 45 para 30 s), com os relatórios em PDF e Excel |
| [Fábrica de celulose kraft de eucalipto branqueada](cases/other/bleached-eucalyptus-kraft-mill) | other | cerca de 1460 tsa/d: digestor até kappa 17,8, deslignificação com oxigênio, dois estágios de dióxido de cloro, evaporação de sete efeitos, caldeira de recuperação, caustificação e forno de cal, com cinco reciclos |
| [Fábrica de clínquer de cimento por via seca](cases/other/dry-process-cement-clinker-plant) | other | 5000 t/d: pré-aquecedor de ciclones de cinco estágios com pré-calcinador, forno rotativo e resfriador de grelha queimando coque de petróleo, com o pó do filtro retornado à farinha |
| [Refinaria de alumina de bauxita gibbsítica](cases/other/gibbsitic-bauxite-alumina-refinery) | other | cerca de 0,95 Mt/ano de alumina grau metalúrgico a partir de uma bauxita do oeste do Pará: digestão a baixa temperatura a 145 °C, lavagem da lama vermelha, precipitação, calcinação e o circuito de licor |
| [Fábrica de suco de laranja](cases/other/orange-juice-fcoj-plant) | other | 100 t/h de fruta: extração, evaporador TASTE de cinco efeitos até FCOJ a 66 Brix, recuperação de essências, óleo de casca prensado a frio, d-limoneno e pellets de polpa cítrica |
| [Usina de açúcar bruto](cases/other/raw-sugar-mill) | other | 100 t/h de cana: difusor, evaporador de filme descendente de cinco efeitos, cozimento em três massas com reciclos dos açúcares B e C, secador de açúcar, caldeira de bagaço e turbina de contrapressão |
| [Esmagadora de soja com refinaria de óleo](cases/other/soybean-crushing-and-refining-plant) | other | 3000 t/d com refinaria de 330 t/d: descascamento, extração com hexano, dessolventização-tostagem, destilação da micela, degomagem, neutralização cáustica, clarificação e desodorização |
| [Leite UHT por injeção direta de vapor](cases/other/uht-milk-direct-steam-injection) | other | pré-aquecimento, injetor de vapor, tubo de retenção, resfriamento por flash a vácuo e homogeneização asséptica, com a letalidade F0, B* e C* integrada ao longo do tubo de retenção |

O README de cada caso diz como o fluxograma foi construído e conferido. Muitos casos são construídos por scripts nos repositórios do DWSIM (por exemplo `tests/DWSIM.FluentAPI.Tests/Samples`): o script constrói o fluxograma pela fluent API, resolve, confere contra as fontes, salva, e depois recarrega e resolve de novo a partir do arquivo salvo.

## Contribuir com um caso

Dois jeitos, escolha o que for mais confortável:

1. **Formulário web (sem git).** Abra uma issue de [Envio de caso](../../issues/new?template=case-submission-pt.yml) e preencha os campos. Um mantenedor transforma em uma pasta de caso.
2. **Pull request.** Copie o [`templates/CASE_TEMPLATE.md`](templates/CASE_TEMPLATE.md) para a pasta da categoria certa, preencha, adicione seus arquivos e abra um PR.

Leia o [CONTRIBUTING.pt-BR.md](CONTRIBUTING.pt-BR.md) antes. Ele cobre o checklist de confidencialidade, os campos do modelo, a nomeação e como os casos são revisados.

## Verificado vs comunidade

- Casos de **comunidade** são publicados como enviados. São úteis, mas não foram checados de forma independente.
- Casos **verificados** foram reproduzidos por um mantenedor ou por um segundo contribuidor: o fluxograma abre, resolve e bate com os resultados relatados. Casos verificados ganham um selo e aparecem primeiro em cada categoria.

Os critérios de verificação estão em [VERIFICATION.pt-BR.md](VERIFICATION.pt-BR.md).

## Confidencialidade e licenciamento

Isto importa, por favor leia antes de enviar.

- **Publique só o que você tem permissão de publicar.** Dado de planta real costuma ser confidencial. Se não puder compartilhar valores absolutos, compartilhe a forma do problema: vazões normalizadas, erros relativos, tendências. Anonimize nomes de correntes, de sites e qualquer detalhe identificável.
- **Comparações com software comercial.** Algumas licenças de simulador restringem a publicação de comparações de benchmark. Verifique sua licença antes de publicar números de Aspen, HYSYS, PRO/II ou similares. Na dúvida, descreva o acordo de forma qualitativa em vez de publicar a saída bruta do concorrente.
- **Licença do que você envia.** Os textos e figuras dos casos são publicados sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Os arquivos de fluxograma do DWSIM que você anexar são compartilhados para outros abrirem e aprenderem. Ao enviar, você confirma que tem o direito de publicar o material e concorda com estes termos. Veja [LICENSE.pt-BR.md](LICENSE.pt-BR.md).

## Relação com o FOSSEE

O [projeto de fluxogramas DWSIM do FOSSEE](https://dwsim.fossee.in/) já hospeda um grande conjunto de fluxogramas contribuídos por usuários, com relatórios, e é um ótimo lugar para olhar e contribuir. Esta biblioteca é complementar: foca em casos industriais com notas de ajuste e, quando possível, comparações com dados reais ou comerciais. Se o seu caso se encaixa melhor no FOSSEE, contribua lá também.

## Aviso

Os casos aqui são fornecidos como estão pelos seus contribuidores, para fins educacionais e de referência. Não são entregas de engenharia validadas. Não os use para decisões de projeto, segurança ou operação sem verificação independente.
