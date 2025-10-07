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

<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">A</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">B</td>
</tr>
| Acrônimo | bai_dis | bai_dis_nom | bairro ou distrito | |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">C</td>
</tr>
| Acrônimo | cat | cat_nom | Categoria (Blog) | |
| Acrônimo | comp | mun_cod_comp | Completo: que o atributo não é resumido ou abreviado | |
| Acrônimo | cpf | pes_fis_cpf | Cadastro de Pessoa Física. | Usar sempre em letras maiúsculas para documentos. |
| Acrônimo | dcm | dcm_tipo_sts | documento (campo) | não confundir com o prefixo doc para o pacote documento |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">D</td>
</tr>
| Acrônimo | descr | pod_descr | Descrição. | Usar em campos que fazem uma descrição longa sobre um registro. Geralmente um campo alfa blob |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">E</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">F</td>
</tr>
| Acrônimo | fis | pes_fis_nom | Pessoa Física. | Substituir nas tabelas concretas pelo acrônimo específico. Exemplo: Matrícula funcionário => fun_matr |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">G</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">H</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">I</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">J</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">K</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">L</td>
</tr>
| Acrônimo | logr | loge_nom | Logradouro | Logradouro do endereço |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">M</td>
</tr>
| Acrônimo | mcr | mcr_nom | Microregião (IBGE) | |
| Acrônimo | mes | mes_nom | Mesoregião (IBGE) | |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">N</td>
</tr>
| Acrônimo | nom | usu_nom | nome da pessoa ou do obejto | |
| Acrônimo | num | dcm_num | string número ou identificador de documentos ou similares | |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">O</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">P</td>
</tr>
| Acrônimo | pbl | pbl_ini_dt | Publicação (Blog) | |
| Prefixo Acrônimo Pessoas | pes | tb_pes_fis | relacionado à pessoas físicas e jurídicas | Usar nas tabelas do Package Pessoas |
| Prefixo Acrônimo Publicação | pub | tb_pub_cat | relacionado as tabelas do blog | Usar nas tabelas do Package Publicacao |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">Q</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">R</td>
</tr>
| Acrônimo | rg | pes_fis_rg | Registro Geral. | |
| Acrônimo | rgi | rgi_nom | Região Geográfica imediata (IBGE) | |
| Acrônimo | rgin | rgin_nom | Região Geográfica intermediária (IBGE) | |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">S</td>
</tr>
| Acrônimo | sts | ped_sts | Status (Situação). | Usar para campos que são enumerações que representam uma máquina de estado |
| Acrônimo | subt | pbl_subt | Subtítulo| |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">T</td>
</tr>
| Acrônimo | tit | pbl_tit | Título | |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">U</td>
</tr>
| Prefixo Acrônimo Usuário | usu | tb_usu_usr | relacionado as tabelas relativo a usuários e roles | Usar nas tabelas do Package Usuario |
| Prefixo Acrônimo Usuário | usu | tb_usu_usr | relacionado as tabelas relativo a usuários e roles | Usar nas tabelas do Package Usuario |
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">V</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">W</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">X</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">Y</td>
</tr>
<tr style="background-color:#f0f0f0;">
<td colspan="5" align="center">Z</td>
</tr>