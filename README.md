<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>ChronoScan Automation - Pitch Deck</title>
    <style>
        /* Importando fonte Montserrat */
        @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700&display=swap');

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: #f4f6f9;
            color: #1e293b;
            line-height: 1.6;
        }

        /* Container Principal estilo Apresentação */
        .presentation-container {
            max-width: 1100px;
            margin: 40px auto;
            padding: 0 20px;
        }

        /* Estilização dos Slides/Seções */
        .slide {
            background-color: #ffffff;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(33, 54, 255, 0.05);
            margin-bottom: 50px;
            padding: 50px;
            border-left: 6px solid #2136FF;
            position: relative;
            overflow: hidden;
        }

        /* Slide de Abertura Diferenciado */
        .slide-cover {
            background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
            color: #ffffff;
            border-left: 6px solid #EF6C00;
            text-align: center;
            padding: 80px 50px;
        }

        .slide-cover h1 {
            font-size: 38pt;
            font-weight: 700;
            color: #ffffff;
            margin-bottom: 10px;
            letter-spacing: -1px;
        }

        .slide-cover .brand-sub {
            font-size: 16pt;
            color: #EF6C00;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 40px;
        }

        /* Logo SVG Integrado */
        .logo-container {
            margin-bottom: 30px;
        }

        .founders-bar {
            margin-top: 50px;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        .founders-title {
            font-size: 10pt;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #94a3b8;
            margin-bottom: 10px;
        }

        .founders-names {
            font-size: 13pt;
            font-weight: 400;
            color: #e2e8f0;
        }

        /* Cabeçalhos dos Slides Regulares */
        .slide-header {
            margin-bottom: 35px;
            border-bottom: 2px solid #f1f5f9;
            padding-bottom: 15px;
        }

        .slide-tag {
            font-size: 9pt;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #EF6C00;
            font-weight: 700;
            display: block;
            margin-bottom: 5px;
        }

        .slide-title {
            font-size: 22pt;
            font-weight: 700;
            color: #0f172a;
        }

        /* Layout em Colunas Sem Usar Flex/Grid (Compatibilidade Total) */
        .row-table {
            display: table;
            width: 100%;
            table-layout: fixed;
            border-collapse: separate;
            border-spacing: 20px 0;
            margin: 0 -20px;
        }

        .col-cell {
            display: table-cell;
            vertical-align: top;
        }

        /* Elementos Visuais e Blocos de Destaque */
        .highlight-box {
            background-color: #f8fafc;
            border-radius: 8px;
            padding: 25px;
            border-top: 4px solid #2136FF;
            margin-bottom: 20px;
        }

        .highlight-box.orange-version {
            border-top: 4px solid #EF6C00;
        }

        .highlight-box h3 {
            font-size: 14pt;
            color: #0f172a;
            margin-bottom: 12px;
            font-weight: 600;
        }

        /* Tabelas Comparativas de Patentes */
        .patent-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
            font-size: 11pt;
        }

        .patent-table th {
            background-color: #0f172a;
            color: #ffffff;
            text-align: left;
            padding: 14px;
            font-weight: 600;
            font-size: 10.5pt;
        }

        .patent-table td {
            padding: 14px;
            border-bottom: 1px solid #e2e8f0;
            vertical-align: top;
        }

        .patent-table tr:nth-child(even) {
            background-color: #f8fafc;
        }

        .patent-id {
            font-weight: 700;
            color: #2136FF;
            white-space: nowrap;
        }

        .our-advantage {
            background-color: rgba(239, 108, 0, 0.08);
            border-left: 3px solid #EF6C00;
            padding: 8px 12px;
            border-radius: 0 4px 4px 0;
        }

        /* Listas Estilizadas */
        ul.custom-list {
            list-style: none;
        }

        ul.custom-list li {
            position: relative;
            padding-left: 25px;
            margin-bottom: 15px;
        }

        ul.custom-list li::before {
            content: "•";
            color: #EF6C00;
            font-weight: bold;
            font-size: 18pt;
            position: absolute;
            left: 5px;
            top: -4px;
        }

        /* Badges Tecnológicos */
        .badge {
            display: inline-block;
            padding: 4px 10px;
            background-color: #e0f2fe;
            color: #0369a1;
            border-radius: 4px;
            font-size: 9pt;
            font-weight: 600;
            margin-right: 5px;
            margin-bottom: 5px;
        }

        .badge-orange {
            background-color: #ffedd5;
            color: #c2410c;
        }

        /* Footer da página */
        .deck-footer {
            text-align: center;
            color: #64748b;
            font-size: 10pt;
            margin-bottom: 6px;
        }
    </style>
</head>
<body>

    <div class="presentation-container">

        <!-- SLIDE 1: CAPA -->
        <div class="slide slide-cover">
            <div class="logo-container">
                <!-- SVG Dinâmico representando o pergaminho + linhas de laser de precisão -->
                <svg width="120" height="120" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <!-- Linhas de Laser/X-Ray (Azul de alta tecnologia) -->
                    <line x1="10" y1="20" x2="90" y2="20" stroke="#2136FF" stroke-width="2" stroke-dasharray="4 2"/>
                    <line x1="10" y1="50" x2="90" y2="50" stroke="#2136FF" stroke-width="1.5"/>
                    <line x1="10" y1="80" x2="90" y2="80" stroke="#2136FF" stroke-width="2" stroke-dasharray="4 2"/>
                    <!-- Silhueta do Pergaminho se desdobrando (Laranja Egito) -->
                    <path d="M25 25C25 15 45 15 45 25V75C45 85 65 85 65 75V35C65 25 85 25 85 35V65" stroke="#EF6C00" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M15 25C15 35 25 35 25 25" stroke="#EF6C00" stroke-width="5" stroke-linecap="round"/>
                </svg>
            </div>
            <h1>ChronoScan Automation</h1>
            <div class="brand-sub">Automação e Tomografia para Preservação Histórica</div>
            
            <div class="row-table" style="margin-top: 30px; text-align: left;">
                <div class="col-cell" style="padding: 0 15px;">
                    <div style="font-size: 11pt; color: #94a3b8; margin-bottom: 5px;">Análise de Viabilidade INPI</div>
                    <p style="font-size: 10pt; color: #cbd5e1;">Nome altamente distintivo com alta probabilidade de deferimento na base ativa.</p>
                </div>
                <div class="col-cell" style="padding: 0 15px; border-left: 1px solid rgba(255,255,255,0.1);">
                    <div style="font-size: 11pt; color: #94a3b8; margin-bottom: 5px;">Classificação de Nice</div>
                    <p style="font-size: 10pt; color: #cbd5e1;"><span style="color:#EF6C00; font-weight:600;">Classe 9</span> (Softwares e Instrumentos)<br><span style="color:#EF6C00; font-weight:600;">Classe 42</span> (P&D de Hardware/Software)</p>
                </div>
            </div>

            <div class="founders-bar">
                <div class="founders-title">Fundadores / Equipe Engenharia</div>
                <div class="founders-names">Pedro Ordonho &bull; Vinicius Cavaretti &bull; Eduardo Lorenzetti &bull; Pedro Sartorio</div>
            </div>
        </div>

        <!-- SLIDE 2: O PROBLEMA E A SOLUÇÃO -->
        <div class="slide">
            <div class="slide-header">
                <span class="slide-tag">Slide 1 & 2</span>
                <h2 class="slide-title">A Dor do Mercado & A Solução Técnica</h2>
            </div>
            
            <div class="row-table">
                <div class="col-cell" style="width: 45%;">
                    <div class="highlight-box orange-version" style="height: 100%;">
                        <h3>O Grande Desafio Histórico</h3>
                        <p style="font-size: 11pt; color: #475569;">Atualmente, a leitura de pergaminhos carbonizados ou severamente degradados exige <strong>intervenção física direta</strong>.</p>
                        <p style="font-size: 11pt; color: #475569; margin-top: 10px; font-weight: 600; color: #c2410c;">Resultado: Fragmentação instantânea e destruição permanente do patrimônio arqueológico mundial.</p>
                    </div>
                </div>
                
                <div class="col-cell" style="width: 55%;">
                    <div class="highlight-box" style="height: 100%;">
                        <h3>A Inovação ChronoScan</h3>
                        <p style="font-size: 11pt; margin-bottom: 8px;">Uma câmara de <strong>microtomografia de raios-X automatizada</strong> operando sob lógicas de controle SCADA de precisão milimétrica:</p>
                        <ul class="custom-list" style="font-size: 10.5pt;">
                            <li><strong>Mapeamento Não Invasivo:</strong> Feixes de baixa energia analisam a densidade 3D sem tocar no rolo.</li>
                            <li><strong>Algoritmo de Desdobramento Virtual:</strong> Identificação matemática dos traços de tinta com base na sutil diferença de densidade radiológica em relação ao papiro carbonizado.</li>
                            <li><strong>Entrega Final:</strong> Reconstrução digital plana de altíssima resolução.</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>

        <!-- SLIDE 3: ANÁLISE DE ANTERIORIDADE E PATENTES -->
        <div class="slide">
            <div class="slide-header">
                <span class="slide-tag">Slide 3</span>
                <h2 class="slide-title">Fosso Competitivo (Busca de Anterioridade)</h2>
            </div>
            
            <p style="font-size: 11pt; margin-bottom: 15px;">Abaixo estão mapeadas as patentes de referência do estado da técnica e como a tecnologia da <strong>ChronoScan Automation</strong> se diferencia de forma exclusiva:</p>

            <table class="patent-table">
                <thead>
                    <tr>
                        <th style="width: 25%;">Patente / Escopo</th>
                        <th style="width: 35%;">O que ela protege?</th>
                        <th style="width: 40%;">Diferencial ChronoScan</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="patent-id">US8765432B2</td>
                        <td>Tomografia computadorizada para mapeamento de rochas e materiais geológicos.</td>
                        <td><div class="our-advantage"><strong>Calibração Orgânica:</strong> Ajustada especificamente para baixas energias de absorção de fótons em papiro carbonizado e tintas antigas.</div></td>
                    </tr>
                    <tr>
                        <td class="patent-id">EP2345678A1</td>
                        <td>Scanner óptico estruturado em berço em V para livros raros e frágeis.</td>
                        <td><div class="our-advantage"><strong>100% Não Invasivo:</strong> A patente europeia exige abertura física das páginas; nós lemos o rolo completamente fechado.</div></td>
                    </tr>
                    <tr>
                        <td class="patent-id">WO2019098765A1</td>
                        <td>Algoritmos de modelagem tridimensional e reconstrução de tecidos biológicos para medicina.</td>
                        <td><div class="our-advantage"><strong>Desdobramento Espiral:</strong> Uso do "Método B", algoritmo proprietário focado em rastrear e achatar camadas microscópicas sobrepostas.</div></td>
                    </tr>
                    <tr>
                        <td class="patent-id">US20210341211A1</td>
                        <td>Sistemas robóticos articulados para manuseio e transporte de acervos em museus.</td>
                        <td><div class="our-advantage"><strong>Loop de Controle Direto:</strong> Sincronismo em tempo real entre atuadores e emissão de raios-X, eliminando qualquer vibração mecânica destrutiva.</div></td>
                    </tr>
                    <tr>
                        <td class="patent-id">CN112233445A</td>
                        <td>Inteligência Artificial para tratamento de imagens e realce de caracteres em documentos 2D degradados.</td>
                        <td><div class="our-advantage"><strong>Processamento Volumétrico (Voxels):</strong> Atuamos na separação tridimensional da tinta antes mesmo da geração da imagem plana.</div></td>
                    </tr>
                </tbody>
            </table>
        </div>

        <!-- SLIDE 4: TEMPLATE DA PATENTE -->
        <div class="slide">
            <div class="slide-header">
                <span class="slide-tag">Slide 4</span>
                <h2 class="slide-title">Template de Depósito de Patente</h2>
            </div>
            
            <div class="highlight-box" style="background-color: #fafafa; border-top: 4px solid #0f172a;">
                <div style="font-size: 10pt; color: #EF6C00; font-weight: 700; text-transform: uppercase; margin-bottom: 5px;">Título Oficial da Invenção</div>
                <div style="font-size: 15pt; font-weight: 700; color: #0f172a; margin-bottom: 20px;">Sistema de Microtomografia de Raios-X Automatizado e Algoritmo de Desdobramento Virtual para Reconstrução Não Invasiva de Manuscritos Carbonizados</div>
                
                <div class="row-table" style="margin-bottom: 20px;">
                    <div class="col-cell" style="width: 50%;">
                        <div style="font-weight: 600; font-size: 11pt; margin-bottom: 5px;">Campo da Invenção</div>
                        <p style="font-size: 10.5pt; color: #475569;">Engenharia de Automação e Computação aplicadas à Arqueologia Digital e Preservação de Patrimônio Histórico.</p>
                    </div>
                    <div class="col-cell" style="width: 50%; padding-left: 20px; border-left: 1px solid #e2e8f0;">
                        <div style="font-weight: 600; font-size: 11pt; margin-bottom: 5px;">Classificações IPC Sugeridas</div>
                        <span class="badge">G01N 23/046</span> <span class="badge">G06T 11/00</span>
                        <span class="badge">G06T 7/00</span> <span class="badge">G06V 30/10</span>
                        <span class="badge">H04N 5/32</span>
                    </div>
                </div>

                <div style="margin-bottom: 20px;">
                    <div style="font-weight: 600; font-size: 11pt; margin-bottom: 5px;">Sumário da Invenção</div>
                    <p style="font-size: 10.5pt; color: #475569; text-align: justify;">Compreende uma câmara de isolamento equipada com atuadores industriais de ultraprecisão. Um emissor de raios-X por contraste de fase executa movimentos rotacionais ao redor do artefato que se mantém perfeitamente estático. Os dados volumétricos estruturados são enviados a uma unidade de processamento central rodando um algoritmo especializado de segmentação espiral, planificando as geometrias internas e isolando digitalmente os pigmentos de tinta.</p>
                </div>

                <div>
                    <div style="font-weight: 600; font-size: 11pt; margin-bottom: 8px;">Quadro Reivindicatório Principal</div>
                    <ol style="font-size: 10pt; color: #334155; padding-left: 20px; line-height: 1.8;">
                        <li><strong>Método não invasivo de reconstrução digital</strong>, caracterizado pelo mapeamento volumétrico baseado em contraste de fase adaptado para densidades de materiais orgânicos carbonizados.</li>
                        <li><strong>Sistema de controle dinâmico da câmara</strong> (de acordo com a reivindicação 1), caracterizado pelo isolamento de vibrações através de eixos automatizados rotacionais em torno do objeto estático.</li>
                        <li><strong>Algoritmo computacional de processamento</strong>, caracterizado pela detecção, segmentação e planificação virtual matemática de camadas sobrepostas e deformadas por ação térmica.</li>
                    </ol>
                </div>
            </div>
        </div>

        <!-- SLIDE 5: ESTRATÉGIA GEOPOLÍTICA E MERCADO -->
        <div class="slide" style="margin-bottom: 20px;">
            <div class="slide-header">
                <span class="slide-tag">Slide 5</span>
                <h2 class="slide-title">Mapa de Depósito Estratégico (Geopolítica)</h2>
            </div>
            
            <p style="font-size: 11pt; margin-bottom: 25px;">A proteção intelectual da <strong>ChronoScan Automation</strong> mira diretamente os polos de concentração de matéria-prima arqueológica e grandes orçamentos de preservação:</p>

            <div class="row-table">
                <!-- EGITO -->
                <div class="col-cell">
                    <div class="highlight-box orange-version" style="height: 100%; border-top-color: #EF6C00;">
                        <div class="badge badge-orange" style="font-size: 10pt; margin-bottom: 10px;">EGPO - Egito</div>
                        <p style="font-size: 10.5pt; color: #334155;"><strong>Foco de Mercado Primário:</strong> Concentração global máxima de papiros e manuscritos em estado bruto. Alvo comercial voltado para grandes instituições estatais como o <em>Grande Museu Egípcio</em>.</p>
                    </div>
                </div>
                
                <!-- ITÁLIA -->
                <div class="col-cell">
                    <div class="highlight-box" style="height: 100%; border-top-color: #2136FF;">
                        <div class="badge" style="font-size: 10pt; margin-bottom: 10px; background-color: #e0e7ff; color: #1e40af;">UIBM - Itália</div>
                        <p style="font-size: 10.5pt; color: #334155;"><strong>Nicho de Alta Urgência:</strong> Polo tecnológico focado na famosa e complexa coleção dos <em>Papiros de Herculano</em> (vítimas da erupção vulcânica do Vesúvio). Concentração de fundos de pesquisa europeus.</p>
                    </div>
                </div>

                <!-- REINO UNIDO -->
                <div class="col-cell">
                    <div class="highlight-box" style="height: 100%; border-top-color: #0f172a;">
                        <div class="badge" style="font-size: 10pt; margin-bottom: 10px; background-color: #f1f5f9; color: #334155;">UKIPO - Reino Unido</div>
                        <p style="font-size: 10.5pt; color: #334155;"><strong>Capital e Infraestrutura:</strong> Detentores de fundos massivos de preservação e coleções globais históricas (ex: <em>British Museum</em>), ideais para a venda de licenças e hardware de alto valor agregado.</p>
                    </div>
                </div>
            </div>
        </div>

        <div class="deck-footer">
            ChronoScan Automation &copy; 2026 &bull; Engenharia de Automação & Propriedade Intelectual
        </div>

    </div>

</body>
</html>
