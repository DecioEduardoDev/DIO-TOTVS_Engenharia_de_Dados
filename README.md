# Pipeline de ETL: Automação de Gestão de Acessos e Certificações 🔐

Este projeto foi desenvolvido como parte do desafio de **Pipeline de ETL com Python** (Bootcamp DIO/TOTVS). A solução foca na automação do tratamento de chamados de acesso, garantindo que regras de negócio complexas (como BlockLists e desligamentos) sejam aplicadas de forma consistente e rápida.

## 📋 Cenário do Projeto
O objetivo é processar relatórios de certificação de acessos, identificando pendências e aplicando tratamentos automáticos com base em critérios de conformidade (Compliance) e segurança da informação.

---

## 🛠️ Tecnologias e Bibliotecas
* **Python 3.x**: Linguagem base.
* **Pandas**: Biblioteca principal para extração, filtragem e transformação dos dados.
* **Openpyxl**: Engine para manipulação de arquivos Excel (.xlsx).
* **OS**: Gerenciamento de caminhos e arquivos do sistema.

---

## 🔄 O Fluxo ETL

### 1. Extração (Extract) 📥
O pipeline extrai dados de múltiplas fontes locais e de rede:
* **Relatório S3**: Base de certificações atual.
* **Base Consolidada**: Histórico de IDs já tratados para evitar duplicidade.
* **BlockList**: Lista de CPFs restritos por políticas de segurança.

### 2. Transformação (Transform) ⚙️
Esta é a inteligência do projeto. O script aplica quatro camadas de regras:
1.  **Filtro de Pendências**: Compara o relatório atual com o consolidado, isolando apenas IDs novos com status "NÃO INICIADO" ou "MANUAL".
2.  **Regra de Desligamento**: Identifica solicitações de desligados e marca automaticamente como "FINALIZADA".
3.  **Filtro de Acessos Indevidos**: Monitora termos como "REDE" ou "META" e cancela a solicitação com orientações ao usuário.
4.  **Aplicação de BlockList**: Cruza CPFs com a lista de bloqueio e cancela acessos de usuários restritos.

### 3. Carga (Load) 📤
O resultado é consolidado em um arquivo Excel final (`Acessos_Pendentes.xlsx`), pronto para ser processado pela equipe operacional ou importado em sistemas de gestão.

---

## 💻 Estrutura do Código

```python
# Exemplo de uma das regras de transformação (BlockList)
def blocklist(path_saida, path_blocklist):
    df_saida = pd.read_excel(path_saida)
    block = pd.read_excel(path_blocklist)
    
    # Máscara lógica para identificar CPFs restritos
    mask = df_saida['CPF'].isin(block['CPF'])
    
    # Atualização em lote (Vetorizada com Pandas)
    df_saida.loc[mask, 'STATUS ACESSO'] = 'CANCELADA'
    df_saida.loc[mask, 'OBSERVAÇÃO'] = 'O CPF está na BlockList'
    
    df_saida.to_excel(path_saida, index=False)
