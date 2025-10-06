## Convenções de Nomenclatura (Banco de Dados)

O objetivo desta tabela é padronizar prefixos, sufixos e abreviações para facilitar a leitura e manutenção dos schemas, tabelas e colunas do banco de dados. Todos os nomes de elementos do banco de dados deverão ser com letras minúsculas.

| Tipo de Elemento | Padrão (Prefixos/Sufixos) | Exemplo de Uso | Significado | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **Prefixo (Tabela)** | `tb_` | `tb_pes_usu` | Nome de tabelas | Obrigatório |
| **Sufixo (Tabela)** | `_hist` | `TB_PEDIDO_HIST` | Tabela que armazena o histórico ou o log de alterações do registro principal. | |
| **Sufixo (Tabela)** | `_TEMP` | `TB_DADOS_TEMP` | Tabela temporária, usada para processamento intermediário ou carga. | |
| **Sufixo (Coluna)** | `_ID` | `ID_USUARIO` | Chave Primária (Primary Key - PK) da tabela. | (Usar `ID_` como prefixo ou `_ID` como sufixo, conforme a convenção da equipe). |
| **Sufixo (Coluna)** | `_FK` | `CLIENTE_ID_FK` | Chave Estrangeira (Foreign Key - FK), que referencia a PK de outra tabela. | Uso opcional, mas útil para identificar referências imediatamente. |
| **Sufixo (Coluna)** | `_DT` | `DATA_CRIACAO_DT` | Coluna que armazena um valor de Data e Hora (`DATETIME` ou `TIMESTAMP`). | |
| **Sufixo (Coluna)** | `_VL` | `VALOR_TOTAL_VL` | Coluna que armazena um valor numérico monetário ou com alta precisão decimal. | |
|**Prefixo (Sequence)** | `seq` | `seq_pes` | Sequencial. | Usado geralmente em colunas de ordenação ou incremento. |
**Recomendação:** Usar `SNAKE_CASE` para garantir compatibilidade entre diferentes SGBDs. |

## Tabela de Acrônimos

O objetivo desta tabela é padronizar as abreviações para compor os nomes das tabelas e colunas do banco de dados. Todos os nomes de elementos do banco de dados deverão ser com letras minúsculas.

| Tipo de Acrônimo | Sigla | Exemplo de Uso | Significado | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **Acrônimo** | `fis` | `pes_fis_nom` | Pessoa Física. | Substituir nas tabelas concretas  pelo acrônimo específico. Exemplo: Matrícula funcionário => pes_fun_matr |
| **Acrônimo** | `CPF` | `NUMERO_CPF` | Cadastro de Pessoa Física. | Usar sempre em letras maiúsculas para documentos. |
| **Acrônimo** | `RG` | `NUMERO_RG` | Registro Geral. | |
| **Prefixo Acrônimo Pessoas** | `pes` | `pes_nom` | relacionado à pessoas físicas e jurídicas | Usar nas tabelas do Package Pessoas |
| **Acrônimo** | `STS` | `STATUS_STS` | Status (Condição). | |
| **Acrônimo** | `DESCR` | `DESCR_PRODUTO` | Descrição. | Abreviar apenas quando necessário devido a limites de caracteres ou por alta repetição. |
| **Padrão Geral** | **CASE** | `SNAKE_CASE` (Ex: `NOME_CLIENTE`) | Todas as letras em maiúsculas, com palavras separadas por *underscore* (`_`). | 