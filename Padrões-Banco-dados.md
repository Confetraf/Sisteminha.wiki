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
|**Sufixo (Sequence)** | `_seq` | `seq_pes` | Sequencial. | Usado geralmente em colunas de ordenação ou incremento. |
|**Prefixo (Unique Key)** | `unq_pbl_tit` | `unq_nom` | Chave única | Compor com o acronimo da tabela e os acrônimos dos campos que fazem parte da chave única. |

## Tabela de Acrônimos

O objetivo desta tabela é padronizar as abreviações para compor os nomes das tabelas e colunas do banco de dados. Todos os nomes de elementos do banco de dados deverão ser com letras minúsculas.

| **Sigla** | Tipo |  Exemplo de Uso | Significado | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **A** | | | | |
| **B** | | | | |
| `bai_dis` | Acrônimo | `bai_dis_nom` | bairro ou distrito | |
| **C** | | | | |
| `cat` | Acrônimo | `cat_nom` | Categoria (Blog) | |
| `cnae` | Acrônimo | `tb_pes_cnae` | CNAE(Receita federal) |Cadastro Nacional de Atividades Econômicas. Utilizado para caracterizar as atividades principais e secundárias de uma pessoa jurídica. |
| `coo` | Acrônimo | `pes_jur_coo_id` | Cooperativa | |
| `coop` | Acrônimo | `coop_produtor` | Cooperado | |
| `comp`| Acrônimo | `mun_cod_comp` | Completo: que o atributo não é resumido ou abreviado | |
| `corp`| Acrônimo | `pbl_corp` | Corpo de uma publicação no blog | |
| `cpf` | Acrônimo | `pes_fis_cpf` | Cadastro de Pessoa Física. | Usar sempre em letras maiúsculas para documentos. |
| **D** | | | | |
| `dcm` | Acrônimo | `dcm_tipo_sts` | documento (campo) | não confundir com o prefixo doc para o pacote documento |
| `descr` | Acrônimo | `pod_descr` | Descrição. | Usar em campos que fazem uma descrição longa sobre um registro. Geralmente um campo alfa blob |
| **E** | | | | |
| `endr` | Acrônimo | `endr_logr` | Endereço |  |
| **F** | | | | |
| `fis` | Acrônimo | `pes_fis_nom` | Pessoa Física. | Substituir nas tabelas concretas pelo acrônimo específico. Exemplo: Matrícula funcionário => fun_matr |
| **G** | | | | |
| **H** | | | | |
| **I** | | | | |
| **J** | | | | |
| **K** | | | | |
| **L** | | | | |
| `logr` | Acrônimo | `loge_nom` | Logradouro | Logradouro do endereço |
| **M** | | | | |
| `mcr` | Acrônimo | `mcr_nom` | Microregião (IBGE) | |
| `mes` | Acrônimo | `mes_nom` | Mesoregião (IBGE) | |
| `mtz` | Acrônimo | `pes_mtz_id` | Matriz (Pessoa Jurídica) | |
| **N** | | | | |
| `nom` | Acrônimo | `usu_nom` | nome da pessoa ou do obejto | |
| `nom_fant` | Acrônimo | `pes_jur_nom_fant` | Título do Estabelecimento(nome de fantasia) | Cadastro Nacional da Pessoa Jurídica (Receita Federal) |
| `num` | Acrônimo | `dcm_num` | string número ou identificador de documentos ou similares | |
| **O** | | | | |
| **P** | | | | |
| `pbl` | Acrônimo | `pbl_ini_dt` | Publicação (Blog) | |
| `pes` | Prefixo Acrônimo Pessoas |  `tb_pes_fis` | relacionado à pessoas físicas e jurídicas | Usar nas tabelas do Package Pessoas |
| `pub` | Prefixo Acrônimo Publicação |  `tb_pub_cat` | relacionado as tabelas do blog | Usar nas tabelas do Package Publicacao |
| **Q** | | | | |
| **R** | | | | |
| `rg` | Acrônimo | `pes_fis_rg` | Registro Geral. | |
| `rgi` | Acrônimo | `rgi_nom` | Região Geográfica imediata (IBGE) | |
| `rgin` | Acrônimo |  `rgin_nom` | Região Geográfica intermediária (IBGE) | |
| **S** | | | | |
| `sts` | Acrônimo |  `ped_sts` | Status (Situação). | Usar para campos que são enumerações que representam uma máquina de estado |
| `subt` | Acrônimo |  `pbl_subt` | Subtítulo| |
| **T** | | | | |
| `tit` | Acrônimo |  `pbl_tit` | Título | |
| **U** | | | | |
| `usu` | Prefixo Acrônimo Usuário |  `tb_usu_usr` | relacionado as tabelas relativo a usuários e roles | Usar nas tabelas do Package Usuario |
| **V** | | | | |
| **W** | | | | |
| **X** | | | | |
| **Y** | | | | |
| **Z** | | | | |