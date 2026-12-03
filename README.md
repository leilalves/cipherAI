# Projeto Interativo: Narrativa Hipertextual e Identidade Visual

Este repositório contém o código-fonte do artefato digital desenvolvido como parte do Trabalho de Conclusão de Curso (TCC). O projeto consiste em uma aplicação web narrativa de caráter experimental, estruturada em torno da construção de dossiês, arquivos documentais e exploração hipertextual ambientada em Paranapiacaba.

## Objetivos do Artefato

* Investigar o uso de interfaces web não lineares como suporte para narrativas ficcionais de mistério e suspense.
* Aplicar recursos de tipografia expressiva, composição editorial em tela cheia e estética documental em alto contraste (preto, branco e vermelho) para reforçar a atmosfera da obra.
* Implementar mecanismos de interatividade em JavaScript puro, como transições de distorção visual (glitch) e janelas modais acionadas por elementos gráficos da diegese (como o cartaz de desaparecimento).

## Tecnologias Utilizadas

O projeto foi construído sem o uso de frameworks externos, priorizando controle direto sobre o DOM, desempenho e fidelidade estética:

* **HTML5:** Estruturação semântica das seções narrativas, grades documentais e elementos interativos acessíveis.
* **CSS3:** Layout responsivo baseado em CSS Grid e Flexbox, tipografia customizada via `@font-face` (`AquilineTwo`, `Stamp RSPK One` e `Druk Cond`), filtros monocromáticos e estilização de sobreposições modais.
* **JavaScript (ES6+):** Manipulação de eventos para abertura e fechamento de janelas modais (via clique, tecla `Esc` ou interação externa) e controle das transições visuais entre estados da narrativa.

## Estrutura de Diretórios

```text
cipherAI/
├── README.md                       # Documentação técnica e acadêmica do projeto
└── src/
    ├── index.html                  # Página inicial e ponto de entrada da narrativa
    ├── prompt.html                 # Interface de interação inicial com o sistema
    ├── cipher-card.html            # Apresentação e registro técnico da IA Cipher
    ├── cipher-verdade.html         # Arquivo de revelação documental sobre o sistema
    ├── agnes-perfil.html           # Dossiê documental da personagem Agnes Dim
    ├── chat-agnes.html             # Simulação de diálogo relacionada a Agnes Dim
    ├── chat-incel.html             # Registro conversacional de investigação narrativa
    ├── chat-relacionamento.html    # Registro conversacional complementar da trama
    ├── css/
    │   └── style.css               # Folha de estilos global, tipografia e modais
    ├── js/
    │   └── script.js               # Lógica de interação, modais e transições
    └── assets/
        ├── fonts/                  # Arquivos locais de tipografia (.ttf, .woff, .woff2)
        └── img/                    # Retratos, ornamentos gráficos, cartazes e cenários

Execução Local
Por utilizar fontes locais carregadas via @font-face e caminhos relativos para ativos visuais, recomenda-se executar o projeto por meio de um servidor HTTP local para evitar restrições de CORS dos navegadores:

Clone ou baixe este repositório para o diretório local.

Inicie um servidor local na pasta raiz do projeto (por exemplo, utilizando a extensão Live Server no Visual Studio Code ou o módulo nativo do Python):

Bash
python -m http.server 8000
Acesse http://localhost:8000 no navegador.

Autoria e Contexto Acadêmico
Instituição: Escola SENAI A. JACOB LAFER

Localização de Referência: Santo André / SP

Ano: 2026

