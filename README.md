# Biblioteca Técnica BIM & Engenharia — Eficácia

Portal interno de documentação técnica e padrões operacionais de **BIM, Revit, Orçamento (EAP) e Exportação IFC** da **Eficácia Projetos e Consultoria**.

Desenvolvido em **HTML, CSS e JavaScript puro** em um único arquivo (`index.html`), sem backend, sem instalação e sem dependências externas obrigatórias — pronto para abrir diretamente no navegador a partir de uma **pasta somente leitura no servidor da empresa** (ou via GitHub Pages).

---

## Funcionalidades

- **100% Offline e Estático:** funciona diretamente via rede local (`file://` ou `\\servidor\...`) sem acesso à internet.
- **Busca em Tempo Real:** filtra simultaneamente títulos, resumos, palavras-chave, conteúdos dos guias, tabelas e perguntas do FAQ (ignorando acentos).
- **Filtros por Categoria:** *Todos*, *Revit / Modelagem*, *Orçamento / EAP*, *EAP por Disciplina* e *IFC / Interoperabilidade*.
- **Diagramas em SVG Inline:** 4 fluxogramas vetoriais embutidos no código com nitidez em qualquer zoom.
- **Sistema Híbrido de Imagens (`assets/`):** suporte a capturas de tela e logo da empresa em `assets/` com *fallback* visual automático caso algum arquivo não exista.
- **Impressão / PDF:** botão *Imprimir / Salvar PDF* direto no painel de leitura de cada guia.

---

## Conteúdo da Biblioteca (11 Guias + 13 FAQs)

### Revit / Modelagem
- **Revit — Modelo Central, Arquivo Local, Desvincular e eTransmit:** diferença entre Modelo Central e Arquivo Local, o que não fazer, abertura via *Criar novo local* com *Worksets: Todos*, regra de limpeza de 15 dias na pasta *Documentos*, *Desvincular* × *Transmitir Modelo (eTransmit)*, *Sincronizar com o Central* (15–20 min) e *Liberar todos os meus*.

### Orçamento / EAP
- **Orçamento — Nível EAP no Revit (Até o 3º Nível):** alinhamento prévio com a equipe de orçamento, preenchimento somente por nome (sem numeração fixa), regra dos 3 níveis (onde para no 2º nível × onde exige 3º nível), cuidado com espaços extras/grafia, importância da **Descrição** correta dos elementos e uso de `NÃO CODIFICAR`.

### EAP por Disciplina
- **Sistema de Climatização (HVAC)**
- **Hidrossanitárias e Gases** *(Hidrossanitárias com 3 níveis sempre, incluindo Irrigação)*
- **Elétricas, SPDA, Fotovoltaica, Subestação e Cênica** *(com 3º nível obrigatório para TAGs de Quadros Elétricos)*
- **Prevenção e Combate a Incêndio (PCI)**
- **Telecom, CFTV, Sonorização e Detecção (DAI)**
- **Arquitetura** *(grupos com 3º nível vs. grupos até o 2º nível)*
- **Estruturas de Concreto e Metálica**

### IFC / Interoperabilidade
- **IFC — O que é e por que exportar novamente a cada atualização:** uso do `.ifc` para extração de quantitativos no **AltoQi** (enquanto a compatibilização utiliza `.nwc`) e motivo da reexportação a cada revisão do `.rvt`.
- **IFC — Como configurar a Vista 3D e exportar pelo Plugin (ARQFlow / FluxoMEP):** preparação da vista 3D em 10 passos (Fase, Detalhe, VG, Worksets/Vínculos, Caixa de Corte), uso das 3 abas do plugin (*Seleção*, *Configurações* com perfis `.json` em `\\SERVER02\produção 2026\BIM\PLUGIN\ConfExport` e *Processamento*) e verificação pós-exportação de 30 segundos.

---

## Estrutura de Pastas

```text
├── index.html                           # Aplicação completa (layout, estilos, dados e scripts)
├── README.md                            # Documentação do repositório
└── assets/                              # Imagens e capturas de tela opcionais
    ├── logo-empresa.png                 # Logo exibida no cabeçalho principal
    ├── revit-abrir-local-desvincular.png
    ├── revit-etransmit-padrao.png
    ├── eap-tabela-revit.png
    ├── ifc-plugin-selecao.png
    └── ifc-plugin-config.png
```

---

## Como Publicar no Servidor Interno

1. Copie `index.html` e a pasta `assets/` para a pasta oficial no servidor da rede.
2. Configure permissões de **somente leitura** para os usuários gerais (mantendo escrita apenas para a coordenação BIM).
3. *(Opcional)* Deixe a pasta `assets/` marcada como **oculta** no Windows para que a equipe visualize apenas o `index.html` ao abrir o diretório.

---

## Como Manter e Adicionar Novos Guias

Todo o conteúdo fica concentrado em duas constantes JavaScript dentro de `index.html`:

- `const ARTIGOS = [...]` — lista dos guias técnicos (com suporte a blocos `texto`, `alerta`, `passos`, `tabela`, `svg` e `imagem`).
- `const FAQS = [...]` — lista de perguntas e respostas rápidas do acordeão.

Para adicionar um novo tópico ou atualizar uma disciplina, basta editar essas estruturas em `index.html` sem alterar o layout HTML ou CSS.
