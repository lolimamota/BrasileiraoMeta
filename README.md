# BrasileiraoMeta
Atividade proposta pelo Professor Edgar Lacerda Aguiar como desenvolvimento do aprendizado web


ATIVIDADE PRÁTICA – DESENVOLVIMENTO WEB
Projeto: Sistema de Gestão do Campeonato Brasileiro – Série A
Disciplina: Desenvolvimento Web
Conteúdos: HTML5, CSS3 e JavaScript
Tema: Gestão do Campeonato Brasileiro de Futebol

1. Objetivo da atividade
Desenvolver uma página web interativa que simule um sistema de gestão do Campeonato Brasileiro de Futebol
– Série A.
O sistema deverá permitir cadastrar confrontos, registrar resultados, informar datas e rendas das partidas, além
de apresentar uma tabela de classificação atualizada automaticamente.
Ao final da simulação do campeonato, a página deverá apresentar o campeão, vice-campeão, classificados para
a Libertadores, classificados para a Sul-Americana e os quatro clubes rebaixados (Z-4).
2. Arquivos obrigatórios
O projeto deverá ser desenvolvido utilizando três arquivos separados:
 index.html – estrutura e conteúdo da página.
 style.css – estilização e aparência visual.
 script.js – funcionalidades e interatividade.
Os três arquivos deverão ficar na mesma pasta e estar corretamente vinculados.
3. Participantes do campeonato
O sistema deverá apresentar os 20 clubes participantes da Série A de 2026:
1. Athletico-PR
2. Atlético-MG
3. Bahia
4. Botafogo
5. Chapecoense
6. Corinthians
7. Coritiba
8. Cruzeiro
9. Flamengo
10. Fluminense
11. Grêmio
12. Internacional
13. Mirassol
14. Palmeiras
15. RB Bragantino
16. Remo
17. Santos
18. São Paulo
19. Vasco da Gama
20. Vitória

Cada clube deverá possuir um identificador visual, preferencialmente seu escudo ou logotipo, acompanhado do
nome da equipe.
4. Requisitos do HTML
A página deverá conter:
1. Título principal: Gestão do Campeonato Brasileiro – Série A.
2. Identificação da temporada 2026.
3. Área de cadastro de partidas.
4. Campos para selecionar os times mandante e visitante.
5. Campo para informar a rodada.
6. Campo para informar a data do confronto.
7. Campos para registrar os gols de cada equipe.
8. Campo para informar a renda da partida.
9. Botão para cadastrar o confronto.
10. Área para exibir os jogos cadastrados.
11. Tabela de classificação dos 20 clubes.
12. Área para apresentar os resultados finais do campeonato.
5. Requisitos do CSS
O arquivo style.css deverá ser utilizado para personalizar toda a aparência da página.
Deverá conter obrigatoriamente:
 Cores de fundo e cores para os textos.
 Utilização de margin e padding.
 Utilização de border.
 Estilização dos botões e campos de entrada.
 Utilização de :hover para criar efeitos ao passar o mouse sobre botões ou elementos.
 Organização visual das informações.
 Diferenciação das áreas de classificação por cores.
Sugestão: utilizar uma identidade visual inspirada em painéis esportivos, com cores relacionadas ao futebol e
ao Campeonato Brasileiro.
6. Requisitos do JavaScript
O arquivo script.js deverá controlar as funcionalidades do sistema.
Deverá conter:
1. Evento de clique nos botões.
2. Cadastro de novos confrontos.
3. Seleção dos clubes participantes.
4. Registro dos resultados das partidas.
5. Atualização automática da tabela de classificação.
6. Cálculo da pontuação dos clubes.
7. Cálculo de vitórias, empates e derrotas.
8. Cálculo de gols pró, gols contra e saldo de gols.
9. Soma da renda das partidas cadastradas.
10. Utilização de if/else para validar campos vazios e impedir cadastros inválidos.
11. Alteração de textos e elementos HTML utilizando JavaScript.
12. Alteração de classes CSS por meio do JavaScript.
13. Possibilidade de excluir partidas cadastradas.

7. Sistema de pontuação
A classificação deverá seguir o sistema tradicional de pontuação do futebol:
Resultado Pontuação
Vitória 3 pontos
Empate 1 ponto
Derrota 0 pontos
A tabela deverá apresentar:
 Posição;
 Clube;
 Pontos;
 Jogos disputados;
 Vitórias;
 Empates;
 Derrotas;
 Gols pró;
 Gols contra;
 Saldo de gols.
Em caso de empate na pontuação, utilizar como critérios de desempate as vitórias, o saldo de gols e os gols
marcados.
8. Classificação final do campeonato
Ao longo do cadastro dos resultados, o sistema deverá atualizar automaticamente as posições dos clubes.
Ao final da simulação, deverá apresentar as seguintes áreas:
Campeão
1o colocado
Clube com maior pontuação na classificação final.
Vice-campeão
2o colocado
Zona da Libertadores
3o ao 6o colocado
Zona da Sul-Americana
7o ao 12o colocado
Z-4 – Rebaixamento
17o ao 20o colocado

Os quatro últimos clubes da classificação.
Para esta atividade, essas faixas serão utilizadas como critérios simplificados de simulação. Na competição
real, as vagas continentais dependem do regulamento e podem variar.
9. Regras e validações
O sistema deverá impedir situações inválidas, como:
 Cadastrar uma partida sem selecionar os dois clubes.
 Permitir que um clube jogue contra ele mesmo.
 Cadastrar apenas o placar de um dos times.
 Aceitar valores negativos para gols ou renda.
 Permitir partidas sem data ou rodada.
Partidas ainda não realizadas poderão ser cadastradas sem placar, aparecendo como confrontos pendentes.
10. Demonstração do projeto
Após concluir o desenvolvimento, o aluno deverá:
1. Abrir o arquivo index.html em um navegador.
2. Demonstrar o cadastro de pelo menos cinco confrontos.
3. Registrar os placares de algumas partidas.
4. Demonstrar a atualização automática da classificação.
5. Mostrar a alteração das posições dos clubes.
6. Demonstrar a identificação do campeão, vice, zonas continentais e Z-4.
7. Apresentar os efeitos visuais aplicados pelo CSS.
11. Desafio adicional
Para alunos que desejarem ampliar o projeto:
 Criar um botão para gerar confrontos automaticamente.
 Criar filtros por rodada.
 Adicionar um campo para nome do estádio.
 Criar uma área com artilharia do campeonato.
 Permitir editar resultados já cadastrados.
 Salvar os dados no navegador utilizando localStorage.
 Criar um botão para reiniciar o campeonato.
