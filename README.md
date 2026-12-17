
Recomendação de Músicas com Neo4j — Desafio DIO

Projeto prático desenvolvido para o desafio de banco de dados em grafos da DIO, modelando relações entre clientes, cantores e músicas no Neo4j usando Cypher.

Contexto e por que usar grafos

Em plataformas de música, recomendações dependem de conexões entre quem ouve, quem canta, o gênero e o tipo de interação (Curtiu, Favoritou, Recomendacao). Em um banco relacional, cruzar esses caminhos exige vários JOINs; no Neo4j, cada interação é um relacionamento direto, o que torna a consulta e a visualização do caminho mais simples.

Modelo do Grafo

• Nós (labels) e propriedades:

• :Cliente — {NOME}

• :CANTOR — {CANTOR}

• :Musica — {MUSICA, GENERO}

• Relacionamentos:

• (:CANTOR)-[:Criou]->(:Musica)

• (:Cliente)-[:Curtiu]->(:Musica)

• (:Cliente)-[:Favoritou]->(:Musica)

• (:Musica)-[:Recomendacao]->(:Cliente)

Como executar

1. Abra o Neo4j Browser (ou AuraDB) em uma instância ativa

2. Execute o script:

CREATE (`Máquina do Tempo`:Musica {GENERO: "TRAP", MUSICA: "Máquina do Tempo"})-[:Recomendacao]->(`Usuário`:Cliente {NOME: "USUARIO"})-[:Favoritou]->(`Anos Luz`:Musica {GENERO: "TRAP", MUSICA: "Anos Luz"})<-[:Curtiu]-(`Usuário`)-[:Curtiu]->(`PAPEL DE PAREDE`:Musica {GENERO: "TRAP", MUSICA: "PAPEL DE PAREDE"})<-[:Favoritou]-(`Usuário`)<-[:Recomendacao]-(:Musica {GENERO: "PAGODE", MUSICA: "Até que durou"})<-[:Criou]-(:CANTOR {CANTOR: "Péricles"}),
(`Máquina do Tempo`)<-[:Criou]-(:CANTOR {CANTOR: "Matuê"})-[:Criou]->(`Anos Luz`),
(:CANTOR {CANTOR: "WIU"})-[:Criou]->(`PAPEL DE PAREDE`),
(:CANTOR {CANTOR: "Ferrugem"})-[:Criou]->(:Musica {GENERO: "PAGODE", MUSICA: "Sinto Sua falta"})<-[:Curtiu]-(`Usuário`)<-[:Recomendacao]-(NAV:Musica {GENERO: "TRAP", MUSICA: "NAV"}),
(:CANTOR {CANTOR: "JOVEM DEX"})-[:Criou]->(NAV),
(:CANTOR {CANTOR: "Pixote"})-[:Criou]->(:Musica {GENERO: "PAGODE", MUSICA: "Nem de graca"})-[:Recomendacao]->(`Usuário`)-[:Curtiu]->(`SEM GRACA`:Musica {GENERO: "RAP", MUSICA: "SEM GRACA"})<-[:Favoritou]-(`Usuário`)<-[:Recomendacao]-(SINCERAMENTE:Musica {GENERO: "FUNK", MUSICA: "SINCERAMENTE"}),
(:CANTOR {CANTOR: "HAIKAISS"})-[:Criou]->(`SEM GRACA`),
(SINCERAMENTE)<-[:Criou]-(:CANTOR {CANTOR: "SOTAM"})-[:Criou]->(:Musica {GENERO: "FUNK", MUSICA: "SEM PAUSA"})<-[:Curtiu]-(`Usuário`)-[:Curtiu]->(`Te amar demais`:Musica {GENERO: "Love Song", MUSICA: "Te amar demais"})<-[:Favoritou]-(`Usuário`),
(:CANTOR {CANTOR: "SODRÉ"})-[:Criou]->(`Te amar demais`)

3. Aperte em "RUN"


Queries de Negócio e Evidências


1. Visualização do esquema

CALL db.schema.visualization();

<img width="1258" height="592" alt="Captura de tela 2026-12-17 175343" src="https://github.com/user-attachments/assets/8cfe5a33-1092-4f84-bba5-f15f33dbb929" />


2. Quais músicas o cliente curtiu?

MATCH (m:Musica)-[r:Curtiu]-(c:Cliente)

RETURN m, r, c;

<img width="1267" height="647" alt="Captura de tela 2026-12-17 175255" src="https://github.com/user-attachments/assets/445308d6-4df8-45a3-83a6-1789ff4a3fde" />


3. Quais músicas e cantores aparecem como recomendação para o cliente?

MATCH (a:CANTOR)-[r1:Criou]->(m:Musica)-[r2:Recomendacao]->(c:Cliente)

RETURN a, r1, m, r2, c;

<img width="1365" height="622" alt="Captura de tela 2026-12-17 175511" src="https://github.com/user-attachments/assets/6774b56e-4c60-4aa3-b557-06d2ad0170da" />


4. Quais músicas o cliente favoritou por gênero?

MATCH (c:Cliente)-[:Favoritou]->(m:Musica)

RETURN m.GENERO AS genero, collect(m.MUSICA) AS favoritas

ORDER BY genero;

<img width="1378" height="287" alt="image" src="https://github.com/user-attachments/assets/f5d4799d-1e58-474f-b61c-f50d2b1eda43" />
