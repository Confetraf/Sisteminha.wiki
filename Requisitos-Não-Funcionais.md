# Especificação Suplementar 

## 1. Introdução
### 1.1 Finalidade
O objetivo deste documento é capturar e organizar todos os requisitos não-funcionais, que envolvem o projeto. Os requisitos não-funcionais capturam os requisitos de sistema que não são obtidos na especificação de casos de uso.

### 1.2 Referências




## 2. Usabilidade


Na usabilidade, deve ser verificado se o sistema é fácil de ser entendido, aprendido ou operado por diversos tipos de usuários, sob determinadas condições. Caso determinado item não seja aplicável no projeto indicar formalmente “não se aplica”.

2.1 Apreensibilidade  
[A apreensibilidade é a facilidade de aprendizado do software. Descreva o requisito.]

2.2 Operacionalidade
[Facilidade de operar e controlar a operação. Descreva o requisito.]

2.3 Inteligibilidade
[Facilidade de entendimento dos conceitos utilizados no produto do software. Descreva o requisito.]

2.4 Fatores Humanos Estéticos 
[Capacidade do produto de software ser atrativo para os usuários. Aqui devem estar citados os padrões de interface definidos pelo BNB. Descreva o requisito.]

## 3. Confiabilidade 

A confiabilidade é a capacidade de o sistema manter um nível de desempenho satisfatório, sob um certo período de tempo sem apresentar falha. Caso determinado item não seja aplicável no projeto indicar formalmente “não se aplica”.

3.1 Maturidade
[Freqüência e severidade de falha. Descreva o requisito.]

3.2 Tolerância a Falhas
[O nível de desempenho é mantido quando ocorrem falhas. Deve estar descrito quanto tempo o sistema pode ficar sem funcionar após uma falha. Tempo médio de falhas – MTBF. Descreva o requisito.]

3.3 Recuperabilidade
[Facilidade de restabelecer e restaurar os dados após a ocorrência de falhas. Descreva o requisito.]

3.4 Políticas de Backup
[Informações sobre os mecanismos, horários, ciclos e tempo de retenção do backup. Descreva o requisito.]

3.5 Políticas de Expurgo
[Informações sobre possibilidade, necessidade, data e regras de realização do expurgo de dados do sistema.]

3.6 Monitoração e Gerenciamento 
 [A monitoração e o gerenciamento do sistema constituem-se na verificação sistemática dos Itens de Configuração (IC’s) necessários para que o serviço esteja disponível para o usuário. Portanto, é necessário informar quais IC’s estão envolvidos, a fim de que estes sejam gerenciados e monitorados.]

3.7 Disponibilidade (Janela de Negócio)
[A disponibilidade é a porcentagem de tempo que o sistema deve estar disponível, as horas de uso. 

Para os Sistemas On Line informar a janela em que o serviço deverá estar disponível para o usuário;
Para os Sistemas Batch informar a janela em que o processo batch deverá iniciar e finalizar, conforme abaixo:
Limite de Recebimento de Eventos/Condições: informar horário limite em que deverão ser recebidos os eventos/condições para iniciar o processamento batch;
Limite de Entrega do Processamento: informar horário limite em que deverão ser realizadas as entregues do processamento batch.
Descreva o Requisito.] 

4. Desempenho

4.1 Tempo de Resposta
[Tempo de resposta para as transações (médio, máximo). Descreva o requisito.]

4.2 Eficiência
[Tempo de transferência dos dados, transação por segundo. Descreva o requisito.]

4.3 Capacidade
[Número de clientes ou de transações que podem ser acomodados pela aplicação. Descreva o requisito.]

5. Suportabilidade
[Inclua todos os requisitos que afetam a suportabilidade do sistema. 

Suportabilidade é a habilidade de o sistema ser facilmente modificado para incluir manutenções evolutivas ou corretivas. Caso determinado item não seja aplicável no projeto indicar formalmente “não se aplica”.

Os requisitos de suportabilidade devem ser numerados seqüencialmente:

5.1.1 < Requisito de suportabilidade 1>

5.2.1 < Requisito de suportabilidade 2 >

        . . . 

5.n.x < Requisito de suportabilidade n >]

5.1 Testabilidade
[Facilidade de ser testado. Deve estar descrito a forma como o sistema irá suportar a execução dos testes. Descreva o requisito.]

5.2 Manutenibilidade
[Como o sistema deverá ser construído para suportar futuras manutenções. Módulos fracamente acoplados, reutilização de componentes, serviços. Descreva o Requisito.]

5.3 Extensibilidade
[Facilidade de adicionar funcionalidade, correspondendo à definição de novos módulos funcionais. Descreva o Requisito.]

5.4 Adaptabilidade
[Facilidade de realizar adaptações. Descreva o Requisito.]

5.5 Compatibilidade
[Facilidade de ser compatível com outros produtos ou componentes. Descreva o Requisito]

5.6 Configurabilidade
[Indica o que pode ser configurado sem a necessidade de re-compilar o mesmo. Descreva o Requisito.]

5.7 Instabilidade
[O quão instável deve ser. Descreva o Requisito.]

5.8 Localizabilidade
[Descreve os objetivos referentes aos múltiplos ambientes e localizações. Descreva o Requisito.]

5.9 Padrão de Codificação
[Utilização de padrões de nomenclatura, padrões de implementação, frameworks e componentes. Descreva o Requisito.]

6. Segurança
[Inclua todos os requisitos que afetam a segurança do sistema conforme [1]. 

Incluir também outros requisitos identificados e ou requisitos específicos para o contexto do projeto.

Os requisitos de segurança devem ser observados com o objetivo de prevenir contra perdas, mau uso ou utilização das informações por pessoas não autorizadas. Caso determinado item não seja aplicável no projeto indicar formalmente “não se aplica”.

Os requisitos de segurança devem ser numerados seqüencialmente, respeitando os respectivos níveis da numeração.

6.1.1 < Requisito de segurança 1>

6.1.2 < Requisito de segurança 2 >

        . . . 

6.n.x < Requisito de segurança n >]

6.1 Identificação e Autenticação
[Mecanismos para garantia da identidade, autenticidade e autorização de acesso do usuário, por exemplo o ISKEY [1]. Descreva o requisito.]

6.2 Controle de acesso
[Mecanismos que permitem ou negam o acesso a um objeto (propriedade, função, aplicativo, etc.) apenas para entidades (usuários, aplicativo, etc.) autorizadas segundo seus privilégios.

Métodos que garantam o sigilo das informações, de acordo com nível de criticidade que detenham e com os privilégios da entidade [1]. Descreva o requisito.]

6.3 Integridade de dados
[Mecanismos para garantia de que informações serão alteradas por entidade autorizada. Por exemplo, devem estar descritas as regras de validações dos dados [1]. Descreva o requisito.]

6.4 Gerenciamento de exceções
[Mecanismos para gerenciamento das exceções [1]. Descreva o requisito.]

6.5 Controle de sessão
[Devem estar especificados que ao estabelecer uma sessão, dados como data, hora, tipo e local devem ser apresentados [1]. Descreva o requisito.]

6.6 Canais de comunicação
[Mecanismos que garantam a segurança da comunicação e interface entre o aplicativo, suas partes (componentes) e demais entidades.

A identificação de ambas as partes é importante para garantir a autenticidade dos dados trocados, bem como garantir o não-repúdio da informação, seja de origem, submissão ou de recepção.

Quando os dados trafegam de forma remota, como Internet, intranet, linha discada, etc, é imprescindível dispor de meios para garantir confidencialidade e integridade dos dados trafegados.

Informações como a proteção dos dados trafegados entre produtos/usuários remotos [1]. Descreva o requisito.]

6.7 Auditoria
[A autenticação identifica quem acessa o sistema, a autorização determina o que uma entidade autenticada pode fazer, e a auditoria diz o que a entidade fez.

Informações que garantam a integridade e confidencialidade do acesso às trilhas de auditoria [1]. Descreva o requisito.

Informe os Requisitos Funcionais que são passíveis (aqueles que o Usuário Gestor entenda pertinente ser registrado em trilha) de registro em trilhas de auditoria observando minimamente os eventos previstos no Manual de Procedimentos de Segurança, 3028-MANUAL DE PROCEDIMENTOS-SEGURANÇA CORPORATIVA [2]

]



6.8 Gerência de Configuração
[Mecanismos que garantem a segurança com relação às mudanças nos artefatos e ou arquivos fontes. 

Descrever forma de controle de versão. Descrever possíveis vulnerabilidades ao se incluir novas funcionalidades. Descreva o requisito.[1]]

6.9 Uso do correio eletrônico pelo aplicativo
[Justificar a possível utilização do uso do correio eletrônico pelo aplicativo [1]. Descreva o requisito.]

6.10 Outros 
[Descreva o requisito e justifique seu uso.]

7. Restrições de Design
[Indique todas as restrições de design referentes ao sistema. Essas restrições representam decisões de design que foram impostas e que devem ser seguidas.]

7.1 <Restrição de Design 1>
[Descreva a restrição.]

8. Requisitos de Sistema de Ajuda e de Documentação de Usuário
[Descreva os requisitos de documentação de usuário, sistemas de ajuda, etc.]

9. Componentes Adquiridos
[Apresente todos os componentes adquiridos (se for o caso) a serem usados no sistema, restrições de utilização ou de licenciamento aplicáveis, além de outros padrões associados à compatibilidade, interoperabilidade, ou interface.]

10. Interfaces
[Defina as interfaces do projeto.]

10.1 Interfaces do Usuário
[Descreva restrições específicas de interação visual pelo usuário a ser considerado. Ex: usuário com deficiência visual, interação por dispositivos etc.].

[Nesta seção devem ser referenciados somente os padrões visuais diferentes do padrão visual do BNB e necessários ao contexto do projeto ].

10.2 Interfaces de Hardware
[Descreva as interfaces de hardware que devem ser suportadas pelo software: estrutura lógica, endereços físicos, comportamento esperado, etc.]

10.3 Interfaces de Software
[Descreva as interfaces de software para componentes adquiridos ou reutilizados com os quais o sistema deve interagir.]

10.4 Interfaces de Comunicação
[Descreva as interfaces de comunicação com outros sistemas ou dispositivos.]

 Anexos
[Apresente os anexos previstos neste documento.]