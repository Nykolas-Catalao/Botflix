# Botflix
O Botflix recomenda um filme com no que o usuário está sentindo. Sua finalidade é a prática do estudo 
de uso de APIs, automação e Inteligência Artificial trabalhando juntas.
## Desenvolvimento
Foi utilizado linguagens de programação, API, automação e agentes de IA durante a implementação:
* Linguagens utilizadas: **HTML, CSS, JavaScript**;
* O **N8N** foi utilizado para automatização do fluxo de trabalho;
* A **API** *The Movie Data-Base* (TMDB) foi utilizado como banco de dados de filmes;
* O **Google Gemini** foi a **IA** responsável por analisar e recomendar o filme;
### Funcionamento
* O usuário escreve como está se sentindo ou que tipo de filme ele quer ver.<br>
* O **N8N** pega esse texto e envia pro **Google Gemini**. Ele, por sua vez, analisa e recomenda um filme.<br>
* A partir do filme recebido, o **N8N** busca esse filme na **API do TMDB**, e volta com a imagem da capa e informações sobre o filme.<br>
* O resultado é então exibido na tela.
