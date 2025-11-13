import csv

# Dados pessoais a serem escritos no CSV
dados = [
    {"Nome": "Ana", "Idade": 28, "Cidade": "São Paulo"},
    {"Nome": "Bruno", "Idade": 34, "Cidade": "Rio de Janeiro"},
    {"Nome": "Carla", "Idade": 25, "Cidade": "Belo Horizonte"},
    {"Nome": "Diego", "Idade": 40, "Cidade": "Porto Alegre"}
]

# Nome do arquivo CSV
nome_arquivo = "dados_pessoais.csv"

# Escrevendo os dados no arquivo CSV
with open(nome_arquivo, mode='w', newline='', encoding='utf-8') as arquivo_csv:
    fieldnames = ["Nome", "Idade", "Cidade"]
    escritor = csv.DictWriter(arquivo_csv, fieldnames=fieldnames)
    escritor.writeheader()
    for pessoa in dados:
        escritor.writerow(pessoa)

print(f"Arquivo '{nome_arquivo}' criado com sucesso!")
