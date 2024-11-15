# Explicação das tabelas

[Vídeo de apresentação da Modelagem do Banco de Dados](https://youtu.be/ymVmAzoo1vw)


### accountants - Contadores

![image](https://github.com/user-attachments/assets/147df6b6-79cb-44fb-bf2d-cce6119315cd)

Objetivo: Armazena dados dos contadores que gerenciam clientes e declarações de imposto, os contadores serão os usuários do sistema.


### roles - Cargos

![image](https://github.com/user-attachments/assets/325e185f-2d81-4d6a-a5f9-2a40bf15a807)

Objetivo: Define o cargo do contador, ou o papel do usário.


### clients - Clientes

![image](https://github.com/user-attachments/assets/dbb44ef4-bb33-4800-b202-fd041d4f3c53)

Objetivo: Armazena as informações dos clientes, que terão as declarações feitas.


### Tabela Intermediária accountants_clients

![image](https://github.com/user-attachments/assets/fcba6f8c-9025-46e9-99f6-1dd9b26cf732)

Objetivo: Resolver a relação NxN entre Clientes e Contadores, pois um contador pode ter vários clientes e um cliente pode ser atendido por vários contadores.


### declarations - Declarações

![image](https://github.com/user-attachments/assets/88fb6fce-f6ed-4094-8c0f-14261bdec4e2)

Objetivo: Armazena as declarações de imposto de cada cliente e informações do status da declaração.


### documents - Documentos

![image](https://github.com/user-attachments/assets/db082a6a-769d-42b7-9dd5-18b43580a01e)

Objetivo: Armazena documentos comprovativos e anexos relacionados a cada declaração de imposto.


### expenses - Despesas

![image](https://github.com/user-attachments/assets/a1f31434-cf0d-4163-8233-743f40f9582e)

Objetivo: Registra as despesas dos clientes, que podem ser usadas para deduções fiscais.


### categories - Ctegorias de despesas

![image](https://github.com/user-attachments/assets/b47219d8-8c6b-4581-bf52-425b6f04a321)

Objetivo: Define categorias para classificação das despesas (ex. Saúde, Educação).


### Tabela Intermediária categories_expenses

![image](https://github.com/user-attachments/assets/16642c0d-303b-4b50-8b04-1314030f920e)

Objetivo: Resolver a relação NxN entre Categorias e Despesas, pois uma categoria pode ter várias despesas e uma despesa pode pertencer a diversas categorias.


### Modelagem completa

![image](https://github.com/user-attachments/assets/7cc9d0b6-9928-4d8b-a2f6-6dfa056aa4f7)