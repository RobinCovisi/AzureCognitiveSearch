# AzureCognitiveSearch
Desafio Dio Analisando Sentimentos
Criar um recurso Azure AI Search

No portal Azure, clique em Create a resource (Criar recurso).

Pesquise por “Azure AI Search” (antigamente “Azure Cognitive Search”).

Clique em Create.

Preencha:

Subscription: sua assinatura

Resource Group: crie um novo (ex.: rg-ai-lab)

Name: meu-ai-search

Region: mesma região que usará nos outros serviços

Pricing Tier: Free ou Basic (Free tem limites)

Clique em Review + Create → Create.

🔹 Esse recurso será responsável por:
✔ indexar documentos
✔ montar índices inteligentes
✔ permitir buscas semânticas

<img width="1566" height="1064" alt="Azure cognite 1" src="https://github.com/user-attachments/assets/79a22b4d-d409-4c82-a2e4-a2898dfb445f" />

Criar o recurso Azure AI Services

(era “Cognitive Services”; agora unificado como Azure AI Services)

No portal, clique em Create a resource.

Procure por “Azure AI Services”.

Clique em Create.

Preencha:

Subscription: sua assinatura

Resource Group: o mesmo do Search (rg-ai-lab)

Name: meu-ai-services

Region: a mesma do AI Search

Pricing Tier: F0 (gratuito) ou S0

Finalize com Review + Create → Create.

🔹 Esse recurso fornece:
✔ Enriquecimento de conteúdo
✔ Extração de sentimentos
✔ OCR, entidades, detecção de linguagem etc.

<img width="1566" height="1070" alt="Azure cognite 2" src="https://github.com/user-attachments/assets/d19f7fa0-48ca-42e3-a2ec-ffa5b6e50368" />

Criar o Storage Account

No portal, clique em Create a resource.

Busque por “Storage Account”.

Clique em Create.

Preencha:

Name: meuarmazenamentoai

Region: mesma dos serviços anteriores

Performance: Standard

Redundancy: LRS

Clique em Review + Create → Create.

🔹 O StorageAccount será usado como fonte dos documentos que serão indexados.

<img width="1566" height="1075" alt="Azure cognite 3" src="https://github.com/user-attachments/assets/6cdd1b77-ec50-493d-8a40-03cfb78cc9c4" />

Criar um Container e Enviar os Dados

Acesse seu Storage Account recém-criado.

No menu esquerdo, clique em Containers.

Clique em + Container →

Nome: dados

Public Access: Private

Entre no container criado.

Clique em Upload e envie seus documentos:

PDFs

.txt

.docx

imagens (para OCR)

planilhas

etc.

Esses arquivos serão indexados pelo Azure AI Search.
<img width="1915" height="662" alt="Azure cognite 4" src="https://github.com/user-attachments/assets/53692d9a-c33b-41b4-bf8f-1cf1744c54ec" />

<img width="1915" height="1073" alt="Azure cognite 5" src="https://github.com/user-attachments/assets/55e3f5fa-674b-4675-9624-d2fd682cb3d0" />

Importar os Dados no Azure AI Search

Agora vamos conectar tudo:

Acesse o seu recurso Azure AI Search.

No menu esquerdo, clique em Import data.

O assistente vai pedir:

Data Source: Storage Account

Choose your Storage Account: selecione o que você criou

Container: escolha dados

Authentication: deixe Managed Identity

Depois clique em Next: Add cognitive skills (AI Services).

Aqui você deverá associar o Azure AI Services, permitindo:

✔ Sentiment analysis
✔ Key phrases
✔ Entities
✔ OCR
✔ Tradução
✔ Semantic enhancement

Marque as skills desejadas (ex.: Sentiment Analysis).

Clique em Next: Create index.

O Azure vai gerar um índice automaticamente com base nos seus dados.

Clique em Next: Create indexer

Clique em Submit.

O Azure vai agora:

📌 Ler seus documentos
📌 Extrair informações
📌 Enriquecer com IA
📌 Criar o índice para consultas
<img width="1915" height="1075" alt="Azure cognite 6" src="https://github.com/user-attachments/assets/2db6adf3-fe6f-4c80-abc8-9b2185946588" />

Ver o que os clientes estão dizendo (Sentiment Analysis)

Na interface do Search Explorer, procure campos como:

sentiment

sentimentScore

keyPhrases

entities

merged_content

enriched_text

Esses campos são criados pelo Azure AI Services.

Você poderá ver:

✔ Reclamações
✔ Elogios
✔ Categorias
✔ Pontos negativos
✔ Emoções gerais
✔ Tópicos principais
<img width="1915" height="1075" alt="Azure cognite 7" src="https://github.com/user-attachments/assets/0bb0b6b5-9e5e-4528-b854-254d43ced0b2" />





