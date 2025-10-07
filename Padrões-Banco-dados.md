## Convenções de Nomenclatura (Banco de Dados)

O objetivo desta tabela é padronizar prefixos, sufixos e abreviações para facilitar a leitura e manutenção dos schemas, tabelas e colunas do banco de dados. Todos os nomes de elementos do banco de dados deverão ser com letras minúsculas.

| Tipo de Elemento | Padrão (Prefixos/Sufixos) | Exemplo de Uso | Significado | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **Prefixo (Tabela)** | `tb_` | `tb_pes_usu` | Nome de tabelas | Obrigatório |
| **Sufixo (Tabela)** | `_hist` | `tb_ped_hist` | Tabela que armazena o histórico ou o log de alterações do registro principal. | |
| **Sufixo (Tabela)** | `_temp` | `tb_ped_temp` | Tabela temporária, usada para processamento intermediário ou carga. | |
| **Sufixo (Coluna)** | `_id` | `usu_id` | Chave Primária (Primary Key - PK) da tabela. |  |
| **Nome de campo** | `created_at` | `created_at` | dia em que o registro foi criado | obrigatório em todas as tabelas |
| **Nome de campo** | `updated_at` | `updated_at` | dia em que o registro foi alterado pela última vez| obrigatório em todas as tabelas |
| **Sufixo (Coluna)** | `_dt` | `pes_nasc_dt` | Coluna que armazena um valor de Data e Hora (`DATETIME` ou `TIMESTAMP`). | |
| **Sufixo (Coluna)** | `_vl` | `VALOR_TOTAL_VL` | Coluna que armazena um valor numérico monetário ou com alta precisão decimal. | |
|**Prefixo (Sequence)** | `seq` | `seq_pes` | Sequencial. | Usado geralmente em colunas de ordenação ou incremento. |

## Tabela de Acrônimos

O objetivo desta tabela é padronizar as abreviações para compor os nomes das tabelas e colunas do banco de dados. Todos os nomes de elementos do banco de dados deverão ser com letras minúsculas.

| Tipo de Acrônimo | **Sigla** | Exemplo de Uso | Significado | Observações |
| :--- | :--- | :--- | :--- | :--- |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">A</td>
</tr>
| **A** | | | | |
| **B** | | | | |
| Acrônimo | `bai_dis` | `bai_dis_nom` | bairro ou distrito | |
| **C** | | | | |
| Acrônimo | `cat` | `cat_nom` | Categoria (Blog) | |
| Acrônimo | `comp` | `mun_cod_comp` | Completo: que o atributo não é resumido ou abreviado | |
| Acrônimo | `cpf` | `pes_fis_cpf` | Cadastro de Pessoa Física. | Usar sempre em letras maiúsculas para documentos. |
| Acrônimo | `dcm` | `dcm_tipo_sts` | documento (campo) | não confundir com o prefixo doc para o pacote documento |
| **D** | | | | |
| Acrônimo | `descr` | `pod_descr` | Descrição. | Usar em campos que fazem uma descrição longa sobre um registro. Geralmente um campo alfa blob |
| **E** | | | | |
| **F** | | | | |
| Acrônimo | `fis` | `pes_fis_nom` | Pessoa Física. | Substituir nas tabelas concretas pelo acrônimo específico. Exemplo: Matrícula funcionário => fun_matr |
| **G** | | | | |
| **H** | | | | |
| **I** | | | | |
| **J** | | | | |
| **K** | | | | |
| **L** | | | | |
| Acrônimo | `logr` | `loge_nom` | Logradouro | Logradouro do endereço |
| **M** | | | | |
| Acrônimo | `mcr` | `mcr_nom` | Microregião (IBGE) | |
| Acrônimo | `mes` | `mes_nom` | Mesoregião (IBGE) | |
| **N** | | | | |
| Acrônimo | `nom` | `usu_nom` | nome da pessoa ou do obejto | |
| Acrônimo | `num` | `dcm_num` | string número ou identificador de documentos ou similares | |
| **O** | | | | |
| **P** | | | | |
| Acrônimo | `pbl` | `pbl_ini_dt` | Publicação (Blog) | |
| Prefixo Acrônimo Pessoas | `pes` | `tb_pes_fis` | relacionado à pessoas físicas e jurídicas | Usar nas tabelas do Package Pessoas |
| Prefixo Acrônimo Publicação | `pub` | `tb_pub_cat` | relacionado as tabelas do blog | Usar nas tabelas do Package Publicacao |
| **Q** | | | | |
| **R** | | | | |
| Acrônimo | `rg` | `pes_fis_rg` | Registro Geral. | |
| Acrônimo | `rgi` | `rgi_nom` | Região Geográfica imediata (IBGE) | |
| Acrônimo | `rgin` | `rgin_nom` | Região Geográfica intermediária (IBGE) | |
| **S** | | | | |
| Acrônimo | `sts` | `ped_sts` | Status (Situação). | Usar para campos que são enumerações que representam uma máquina de estado |
| Acrônimo | `subt` | `pbl_subt` | Subtítulo| |
| **T** | | | | |
| Acrônimo | `tit` | `pbl_tit` | Título | |
| **U** | | | | |
| Prefixo Acrônimo Usuário | `usu` | `tb_usu_usr` | relacionado as tabelas relativo a usuários e roles | Usar nas tabelas do Package Usuario |
| Prefixo Acrônimo Usuário | `usu` | `tb_usu_usr` | relacionado as tabelas relativo a usuários e roles | Usar nas tabelas do Package Usuario |
| **V** | | | | |
| **W** | | | | |
| **X** | | | | |
| **Y** | | | | |
| **Z** | | | | |