# Roteiro de homologação da identidade corporativa

## Objetivo

Demonstrar que, em uma estação Windows ingressada no domínio, a sessão corporativa abre automaticamente o catálogo hospedado em Linux. Na mesma sessão do portal, o usuário deve conseguir consultar o catálogo sem novo desafio e confirmar sua identidade de forma interativa no provedor oficial antes de iniciar cada envio ou baixar um instalador aprovado.

## Preparação e solicitações à TI

| Responsável | Solicitação | Evidência antes da execução |
| --- | --- | --- |
| Identidade | Confirmar o **provedor de identidade**, pendente de confirmação. Disponibilizar integração de homologação e acesso aos registros sanitizados da autenticação. | Identificação do provedor, configuração de homologação e campos que comprovam identidade e nova autenticação. |
| Identidade e estações | Confirmar o **mecanismo de entrada automática**, pendente de confirmação. Disponibilizar estação Windows ingressada no domínio, navegador gerenciado e duas contas de teste. | Estação, versão do navegador, políticas aplicadas e mecanismo adotado registrados. |
| Identidade | Confirmar a **política de nova autenticação**, pendente de confirmação. Definir a interação aceita, como o portal verifica sua ocorrência e qual prazo vale para a confirmação de cada operação. Viabilizar os cenários de troca de conta e expiração. | Política documentada e indicação de quais registros permitem comprovar a confirmação ou a negativa. |
| Infraestrutura e equipe do portal | Disponibilizar portal de homologação em Linux, com DNS interno, HTTPS confiável e rotas representativas. Habilitar registros de decisões do portal e alinhar os relógios com o provedor. | URL real de homologação validada pela TI e amostra de eventos com horário e identificador de correlação. |

A stack fica em aberto. O roteiro depende do comportamento observável no navegador e das decisões registradas pelo portal. Execute-o depois que a TI disponibilizar o ambiente e as integrações necessários.

### Massa fictícia e estado inicial

1. Use `homologa.alice` (A) e `homologa.bruno` (B). Conceda a ambas permissão de consulta, envio e download no sistema fictício **Catálogo Aurora**, para que o cenário de troca de conta isole a regra de identidade.
2. Prepare duas versões aprovadas, `1.0.0` e `1.0.1`, com instaladores de teste `Aurora-1.0.0.msi` e `Aurora-1.0.1.msi`. Disponibilize `Aurora-1.0.0.zip` contendo o instalador, além do `README.md` autorizado. Guarde os SHA-256 esperados dos arquivos oferecidos para download. Durante a prova, baixe os arquivos sem executá-los.
3. Prepare a pasta de envio `Aurora-Rascunho/`, com `README.md` e `docs/guia.md`. Peça à equipe do portal as URLs de teste e as requisições normais correspondentes às rotas de envio e download. Registre os resultados HTTP esperados conforme o contrato do portal.
4. Mantenha ativa a sessão Windows do domínio com A. Com a TI, prepare o perfil gerenciado com as políticas corporativas aplicadas e sem sessão web prévia do portal ou do provedor. Use esse estado no início da prova mínima e restabeleça-o antes de T01. Após T01, preserve a sessão web de A no provedor e confirme que ela está ativa antes de T03a e T03b. Inicie cada caso protegido sem confirmação anterior válida, salvo quando o próprio teste exigir verificar o vínculo de uma confirmação.

## Prova mínima de identidade

1. Na estação do domínio, com a sessão Windows de A ativa e o perfil gerenciado no estado inicial acima, abra uma página de homologação que exiba a conta reconhecida. No navegador, verifique que ela mostra `homologa.alice` sem interação. No servidor, confira que a identidade reconhecida corresponde a A. Se não for possível comprovar o estado inicial, registre a limitação e classifique a entrada automática como bloqueada.
2. Com a sessão web de A já ativa no provedor, selecione **Confirmar ação de teste**. No navegador, observe uma nova interação na interface oficial do provedor e o retorno à página. No servidor, confira o registro da nova autenticação e o vínculo com a identidade original. A ação fictícia só deve indicar sucesso após essa validação.
3. Registre a conta exibida, a interação observada e os registros sanitizados do provedor e da página, com horário e identificador de correlação quando disponível.

A prova mínima verifica se a entrada automática e a nova autenticação interativa da mesma identidade podem coexistir no ambiente representativo. Reserve o upload, o download e as verificações das rotas de transferência para a matriz de homologação completa.

## Matriz de testes

Execute na ordem indicada. Nos casos T04 a T07, faça uma execução para upload e outra para download. Use um envio novo em cada tentativa e, nos cenários de download, use um artefato aprovado.

| ID | Como executar | O que observar no navegador | O que conferir no portal |
| --- | --- | --- | --- |
| T01 | Com a sessão Windows do domínio de A ativa, abra a URL de homologação no perfil gerenciado sem sessão web prévia do portal nem do provedor. Se não puder comprovar esse estado inicial, registre o que não foi possível verificar e classifique T01 como bloqueado. | O catálogo abre sem solicitar interação de autenticação. | Uma sessão é criada para a identidade corporativa de A. |
| T02 | Na mesma sessão, pesquise `Catálogo Aurora`, abra o detalhe e leia o `README.md`. | A busca e a documentação abrem sem novo desafio. | As consultas são autorizadas para A sem exigir confirmação de operação protegida. |
| T03a | Com a sessão web do provedor ativa para A, selecione `Aurora-Rascunho/`, solicite o envio e confirme como A na interface oficial. | O provedor solicita interação mesmo com a sessão já ativa. O progresso de envio começa após a confirmação. | Registre a nova autenticação de A e seu vínculo com o identificador do envio. A API só aceita bytes da pasta após validar a confirmação. |
| T03b | Com a sessão web do provedor ativa para A, clique em **Baixar instalador** na versão `1.0.0` e confirme como A. | Há nova interação na interface oficial. O arquivo baixado é `Aurora-1.0.0.msi`. | A confirmação identifica A, a operação, a versão e o artefato. O arquivo é liberado após a validação e seu SHA-256 coincide com o esperado. |
| T04 | Abra o desafio e cancele pelo provedor. | O portal informa que a ação foi cancelada. O arquivo não é enviado nem recebido. | O evento correlacionado registra o cancelamento ou a ausência de confirmação válida. O servidor aceita zero bytes da pasta ou entrega zero bytes do instalador. |
| T05 | Inicie a ação como A e conclua o desafio como B pelo fluxo oficial de troca de conta. | O portal recusa a ação. | O evento mostra que a identidade retornada diverge da sessão que iniciou a ação. A operação original fica bloqueada, mesmo com B tendo permissão no sistema. |
| T06 | Conclua a autenticação com A e adie o consumo da confirmação até além do prazo acordado, usando a condição de teste preparada pela equipe do portal. | O portal recusa a tentativa ou solicita nova autenticação antes de transferir. | O horário de consumo excede a validade registrada e a confirmação vencida não libera a transferência. |
| T07 | Obtenha uma confirmação válida para um envio ou para a versão `1.0.0`. Tente usá-la em outro envio, na versão `1.0.1` ou na outra operação, conforme a condição de teste preparada. | A outra ação é negada ou solicita sua própria confirmação. | O portal verifica o vínculo com a operação e o alvo. Nenhuma transferência é autorizada com a confirmação anterior. |
| T08 | Com A e sem confirmação válida, abra a URL direta do instalador e a do ZIP. Faça as requisições normais às rotas de envio e download da API pelo meio combinado com a equipe do portal. | A URL mostra bloqueio ou encaminha ao provedor antes de qualquer download. Nas requisições feitas pelo navegador, confira também a resposta na aba **Rede**. | As rotas exigem confirmação além da sessão. Registre o resultado HTTP e confirme zero bytes de conteúdo protegido aceitos no upload ou liberados no download, inclusive pelo ZIP. |

## Evidências esperadas

- Para cada execução, registre ID do teste, data, hora e fuso, conta fictícia, estação, navegador, ação, alvo, resultado esperado e observado. Classifique como **passou**, **falhou** ou **bloqueado**.
- Anexe captura do navegador mostrando a consulta, a interação oficial ou a recusa, conforme o caso. Registre respostas HTTP relevantes e o resultado da transferência. Em downloads autorizados, registre o SHA-256 observado.
- Correlacione os eventos do portal e do provedor pelo identificador disponível ou pelos horários e contas de teste. Associe cada decisão ao envio ou artefato. Registre horário da nova autenticação, validade e motivo da decisão quando aplicáveis. Remova senhas, códigos, cookies e tokens das evidências.

## Critérios para aprovar a hipótese

Aprove quando todos os casos passarem no ambiente representativo, com evidência de entrada automática, navegação comum sem desafio e nova autenticação interativa para as duas ações protegidas. Os registros devem confirmar que o portal aplicou o vínculo com a mesma identidade, a operação, o alvo e a validade em todas as rotas testadas.

Registre como **falhou** quando o teste executado contrariar um critério, inclusive se a ação sensível for liberada após renovação silenciosa. Registre como **bloqueado** quando faltar ambiente, política, condição de teste ou evidência para comprovar o resultado. Em ambos os casos, encaminhe à TI os IDs e as evidências, registre a decisão pendente e repita os testes afetados após o ajuste. A aprovação fica pendente até a execução conclusiva.

## Decisões do roteiro

1. Começar sem sessões web do portal e do provedor, com a sessão Windows do domínio ativa, permite verificar a entrada automática. Manter a sessão web do provedor ativa em T03a e T03b permite detectar renovação silenciosa nas ações sensíveis.
2. Dar permissões equivalentes a A e B permite atribuir a recusa no teste de troca de conta à divergência de identidade.
3. Conferir a transferência e a decisão do servidor em todas as rotas comprova que a autorização vale na API, nas URLs diretas e no pacote que contém o instalador.
