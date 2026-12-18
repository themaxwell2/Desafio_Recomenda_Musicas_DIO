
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

CREATE
  (m_tempo:Musica {GENERO: "TRAP", MUSICA: "Máquina do Tempo"})-[:Recomendacao]->(usuario:Cliente {NOME: "USUARIO"}),
  (usuario)-[:Favoritou]->(m_anos_luz:Musica {GENERO: "TRAP", MUSICA: "Anos Luz"}),
  (usuario)-[:Curtiu]->(m_anos_luz),
  (usuario)-[:Curtiu]->(m_papel:Musica {GENERO: "TRAP", MUSICA: "PAPEL DE PAREDE"}),
  (usuario)-[:Favoritou]->(m_papel),
  (m_ate_que_durou:Musica {GENERO: "PAGODE", MUSICA: "Até que durou"})-[:Recomendacao]->(usuario),
  (:CANTOR {CANTOR: "Péricles"})-[:Criou]->(m_ate_que_durou),

  (c_matue:CANTOR {CANTOR: "Matuê"})-[:Criou]->(m_tempo),
  (c_matue)-[:Criou]->(m_anos_luz),
  (:CANTOR {CANTOR: "WIU"})-[:Criou]->(m_papel),

  (m_sinto:Musica {GENERO: "PAGODE", MUSICA: "Sinto Sua falta"})-[:Recomendacao]->(usuario),
  (usuario)-[:Curtiu]->(m_sinto),
  (:CANTOR {CANTOR: "Ferrugem"})-[:Criou]->(m_sinto),

  (m_nav:Musica {GENERO: "TRAP", MUSICA: "NAV"})-[:Recomendacao]->(usuario),
  (:CANTOR {CANTOR: "JOVEM DEX"})-[:Criou]->(m_nav),

  (m_nem_de_graca:Musica {GENERO: "PAGODE", MUSICA: "Nem de graca"})-[:Recomendacao]->(usuario),
  (:CANTOR {CANTOR: "Pixote"})-[:Criou]->(m_nem_de_graca),

  (m_sem_graca:Musica {GENERO: "RAP", MUSICA: "SEM GRACA"})-[:Recomendacao]->(usuario),
  (usuario)-[:Curtiu]->(m_sem_graca),
  (usuario)-[:Favoritou]->(m_sem_graca),
  (:CANTOR {CANTOR: "HAIKAISS"})-[:Criou]->(m_sem_graca),

  (m_sinceramente:Musica {GENERO: "FUNK", MUSICA: "SINCERAMENTE"})-[:Recomendacao]->(usuario),
  (c_sotam:CANTOR {CANTOR: "SOTAM"})-[:Criou]->(m_sinceramente),

  (m_sem_pausa:Musica {GENERO: "FUNK", MUSICA: "SEM PAUSA"})-[:Recomendacao]->(usuario),
  (usuario)-[:Curtiu]->(m_sem_pausa),
  (c_sotam)-[:Criou]->(m_sem_pausa),

  (m_te_amar:Musica {GENERO: "Love Song", MUSICA: "Te amar demais"})-[:Recomendacao]->(usuario),
  (usuario)-[:Curtiu]->(m_te_amar),
  (usuario)-[:Favoritou]->(m_te_amar),
  (:CANTOR {CANTOR: "SODRÉ"})-[:Criou]->(m_te_amar);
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
