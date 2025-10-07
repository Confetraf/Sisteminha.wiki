## Convenções de Nomenclatura (Banco de Dados)

O objetivo desta tabela é padronizar prefixos, sufixos e abreviações para facilitar a leitura e manutenção dos schemas, tabelas e colunas do banco de dados. Todos os nomes de elementos do banco de dados deverão ser com letras minúsculas.

| Tipo de Acrônimo | **Sigla** | Exemplo de Uso | Significado | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **Acrônimo** | `bai_dis` | `bai_dis_nom` | bairro ou distrito | |
| **Acrônimo** | `cat` | `cat_nom` | Categoria (Blog) | |
| **Acrônimo** | `comp` | `mun_cod_comp` | Completo: que o atributo não é resumido ou abreviado | |
| **Acrônimo** | `cpf` | `pes_fis_cpf` | Cadastro de Pessoa Física. | Usar sempre em letras maiúsculas para documentos. |
| **Acrônimo** | `dcm` | `dcm_tipo_sts` | documento (campo) | não confundir com o prefixo doc para o pacote documento |
| **Acrônimo** | `descr` | `pod_descr` | Descrição. | Usar em campos que fazem uma descrição longa sobre um registro. Geralmente um campo alfa blob |
| **Acrônimo** | `fis` | `pes_fis_nom` | Pessoa Física. | Substituir nas tabelas concretas pelo acrônimo específico. Exemplo: Matrícula funcionário => fun_matr |
| **Acrônimo** | `logr` | `loge_nom` | Logradouro | Logradouro do endereço |
| **Acrônimo** | `mcr` | `mcr_nom` | Microregião (IBGE) | |
| **Acrônimo** | `mes` | `mes_nom` | Mesoregião (IBGE) | |
| **Acrônimo** | `nom` | `usu_nom` | nome da pessoa ou do obejto | |
| **Acrônimo** | `num` | `dcm_num` | string número ou identificador de documentos ou similares | |
| **Acrônimo** | `pbl` | `pbl_ini_dt` | Publicação (Blog) | |
| **Prefixo Acrônimo Pessoas** | `pes` | `tb_pes_fis` | relacionado à pessoas físicas e jurídicas | Usar nas tabelas do Package Pessoas |
| **Prefixo Acrônimo Publicação** | `pub` | `tb_pub_cat` | relacionado as tabelas do blog | Usar nas tabelas do Package Publicacao |
| **Acrônimo** | `rg` | `pes_fis_rg` | Registro Geral. | |
| **Acrônimo** | `rgi` | `rgi_nom` | Região Geográfica imediata (IBGE) | |
| **Acrônimo** | `rgin` | `rgin_nom` | Região Geográfica intermediária (IBGE) | |
| **Acrônimo** | `sts` | `ped_sts` | Status (Situação). | Usar para campos que são enumerações que representam uma máquina de estado |
| **Acrônimo** | `subt` | `pbl_subt` | Subtítulo| |
| **Acrônimo** | `tit` | `pbl_tit` | Título | |
| **Prefixo Acrônimo Usuário** | `usu` | `tb_usu_usr` | relacionado as tabelas relativo a usuários e roles | Usar nas tabelas do Package Usuario |
| **Prefixo Acrônimo Usuário** | `usu` | `tb_usu_usr` | relacionado as tabelas relativo a usuários e roles | Usar nas tabelas do Package Usuario |