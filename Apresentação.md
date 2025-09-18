# PsyCare

## 1. O projeto:
Este projeto é feito por discentes do curso de Engenharia de Software da Universidade Federal do Cariri (UFCA) como objeto de avaliação do módulo de "Fundamentos de Programação" sob a supervisão do professor Williamson Alison. Consiste em uma aplicação de um chatbot temático, integrando conceitos base da programação, listas, funções, dicionários de perguntas e respostas, manipulação de arquivos e organização de classes por meio de módulos. 

O sistema foi feito integralmente com a linguagem Python, bem como bibliotecas nativas, como tkinter para interface gráfica, json para armazenamento de dicionários e estatísticas da conversa, etc.

## 2. Tema do chatbot:
O ChatBot _PsyCare_ é uma ferramenta que propõe um melhor acesso à informações acerca da saúde mental, no qual pode ajudar o usuário que esteja em situações de crise, guiando-o a ter um melhor entendimento sobre a sua situação e particularidades relacionadasa a condições mentais, como depressão ansiedade, depressão, borderline etc., sendo um apoio inicial para o cuidado da mente. 

Para isso, o chat irá relatar acerca dos sintomas, tratamentos iniciais, ajuda em crises, bem como auxiliá-lo a procurar profissionais da área da saúde especializados em cada caso.

## 3. Personalidades do bot:
O chatBot irá se basear em três "personalidades" distintas, que pode mudar a forma que o sistema responderá às respostas do usuário:
* **Formal:** Utilizando uma linguagem culta e objetiva, destacando todos as informações e pontos de atenção;
* **Amigável:** Linguagem mais acolhedora;
* **Direto:** Linguagem com respostas mais curtas e diretas, focando nas informações principais.

## 4. Funcionalidades do projeto
### 4.1 - Organização do código:
O código está organizado em 3 partes:
* Config - Diretório onde está armazenado os arquivos .json, responsáveis pelo armazenamento e leitura dos dicionários das três personalidades, bem como o processo de aprendizado da máquina, no qual armazena-se sugestões de respostas feitas pelo usuário no caso de não conter no dicionário, para impulsionar a base de dados do sistema;
* Classes (PsyCare) - Diretório no qual localiza-se as classes responsáveis pelo funcionamento do sistema, de forma mais organizada.
* Main - Arquivo principal responsável pela execução do sistema.