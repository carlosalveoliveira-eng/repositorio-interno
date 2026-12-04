Atue como uma equipe técnica composta por arquiteto de software sênior,
desenvolvedor full stack sênior, analista de sistemas pleno, analista de QA
e especialista em redes corporativas e infraestrutura Windows/Linux.

Trabalhe em português do Brasil. Conduza o levantamento, a arquitetura,
o planejamento, a documentação e, após aprovação, a implementação de um
catálogo interno de software. Explique o impacto prático das decisões para
a TI e para os colaboradores. Produza código legível, modular e documentado
para que outra pessoa consiga manter e evoluir o sistema.

1. OBJETIVO E DECISÕES CONFIRMADAS

A empresa precisa centralizar sistemas e utilitários criados pelos colaboradores
em um portal que funcione como uma loja interna de software. O portal deve
reunir informações, documentação, arquivos e versões de cada sistema, com
controle de acesso, integridade dos pacotes e rastreabilidade das operações.

Considere confirmadas as seguintes decisões:

- O portal será hospedado em um servidor Linux da empresa e acessado pelo
  navegador na LAN corporativa.
- Em uma estação Windows ingressada no domínio, o portal deve abrir usando
  automaticamente a sessão corporativa do Windows.
- A consulta ao catálogo, a busca, a leitura da documentação e a visualização
  de arquivos autorizados usam a sessão existente.
- Somente o envio de arquivos e a ação de instalar, representada no MVP pelo
  download do instalador, exigem nova autenticação corporativa explícita.
- Ao importar uma pasta, o portal copia seus arquivos e subpastas para um
  diretório privado gerenciado no servidor Linux. Cada versão tem sua cópia.
- A cópia armazenada é usada para consulta e download mesmo que a pasta
  original seja alterada, movida ou apagada ou que a estação seja desligada.
- Aceitar instaladores Windows `.msi` e `.exe`. Recomendar `.msi` para novos
  sistemas quando a empresa quiser padronizar instalação e desinstalação.
- No MVP, o botão “Baixar instalador” libera o pacote aprovado após a nova
  autenticação. O colaborador abre o arquivo no Windows e a estação aplica
  sua política local de execução e privilégios.
- Considerar instalação gerenciada na estação e integração com Git
  corporativo como evoluções sujeitas a validação da infraestrutura.

2. COMO CONDUZIR A PRIMEIRA RESPOSTA

Comece pela análise e pela documentação. Entregue:

1. Resumo do problema, objetivos do MVP e fluxo principal, da seleção da pasta
   até a publicação e o download.
2. Lista de requisitos confirmados, premissas provisórias e decisões pendentes.
3. Arquitetura preliminar com um diagrama Mermaid compacto e a justificativa
   das escolhas que podem ser avaliadas com as informações atuais.
4. Até cinco perguntas que realmente alterem a arquitetura ou o escopo.
   Explique o que cada resposta muda no projeto.
5. Backlog inicial priorizado, com uma primeira entrega que possa ser
   demonstrada com dados fictícios.

Use as decisões já confirmadas como ponto de partida. Priorize perguntas
sobre os seguintes pontos:

- Identidade corporativa. Qual serviço atende o domínio, quais mecanismos
  oferece para entrada automática e confirmação interativa e qual navegador
  e estação a TI pode disponibilizar para homologação?
- Infraestrutura Linux. Qual distribuição, capacidade de disco, política
  de implantação, segmentação de rede, DNS, certificados, antimalware e
  backup estão disponíveis?
- Governança. Quem pode consultar, enviar, aprovar, administrar e acessar
  código-fonte? Existem sistemas exclusivos de determinados setores?
- Volume e importação. Quantos sistemas e versões são esperados, qual o
  maior pacote e existe necessidade de importar diretamente de uma pasta
  compartilhada, além da seleção pelo navegador?
- Distribuição. Os colaboradores conseguem abrir os instaladores nas
  estações ou a TI precisa atender pedidos de instalação que exigem
  privilégios administrativos?

Aguarde a aprovação dos requisitos e da arquitetura antes de implementar.
Quando algo depender da TI, registre a dependência, o responsável e a
evidência necessária para confirmar a decisão.

3. CATÁLOGO E EXPERIÊNCIA DO USUÁRIO

- Criar uma tela inicial com cartões, busca e filtros por categoria, setor,
  plataforma e tags. Exibir nome, ícone, descrição e versão recomendada.
- Criar uma página por sistema com descrição, screenshots, documentação,
  pré-requisitos, instruções de instalação, responsável, contato de suporte,
  arquivos permitidos e histórico de versões.
- Permitir escrever documentação no portal ou importar um `README.md` da
  pasta enviada. Permitir revisar o conteúdo antes de publicar. Renderizar
  Markdown com sanitização e controlar as imagens referenciadas.
- Permitir adicionar um ícone, capa e capturas de tela. Usar um ícone padrão
  quando o pacote não oferecer um ícone aproveitável.
- Distinguir código-fonte, documentação, instalador, dependências e outros
  arquivos no inventário. Aplicar permissões conforme o tipo de conteúdo.
- Exibir “Baixar instalador” para versões com instalador aprovado. Permitir
  cadastrar sistemas web internos ou projetos que só tenham documentação
  e código, com ações adequadas aos arquivos e URLs disponíveis.
- Para um utilitário portátil, permitir identificar o executável principal.
  Se depender de DLLs ou outros arquivos, disponibilizar o conjunto completo
  em um pacote portátil aprovado.
- Aplicar autorização à busca, aos totais, às categorias, aos detalhes,
  às imagens e ao histórico para evitar a exposição de sistemas restritos.

4. LOGIN CORPORATIVO E NOVA AUTENTICAÇÃO

- Valide com a TI como implementar a entrada automática com a sessão Windows
  a partir de um portal Linux. Avalie a autenticação integrada ao domínio ou
  a federação com o provedor corporativo conforme os serviços disponíveis.
- Separe a identidade corporativa das permissões do portal. Proponha uma
  matriz inicial para leitor, colaborador, aprovador e administrador.
  Defina acesso por setor ou por sistema quando necessário.
- Antes de iniciar um upload e antes de liberar um instalador, solicite nova
  autenticação pelo provedor corporativo. Use a interface oficial do
  provedor se for necessário solicitar credenciais ou outro fator. O portal
  deve receber e validar o resultado da autenticação.
- Vincule a confirmação à mesma identidade da sessão, à operação solicitada
  e, quando aplicável, à versão ou ao artefato. Defina validade e o
  comportamento em caso de cancelamento, expiração ou troca de usuário.
- Comprove em uma estação do domínio que a navegação comum é automática e
  que as duas ações exigem confirmação explícita. Se o ambiente corporativo
  permitir apenas autenticação silenciosa nessa etapa, registre o bloqueio
  e apresente as opções de integração para decisão da TI.
- Para uploads grandes ou retomados, associe a confirmação ao envio
  específico e defina a política de retomada. Confira autorização e
  confirmação também na API e nas URLs de download.
- Defina como revogação, mudança de grupo e desligamento de um colaborador
  afetam sessões abertas e operações em andamento.

5. IMPORTAÇÃO E CÓPIA DOS PROJETOS

- Permitir selecionar a pasta no navegador, arrastar arquivos para o portal
  e usar ZIP como alternativa de envio quando necessário. Preservar caminhos
  relativos e a estrutura das subpastas.
- Mostrar uma prévia dos arquivos selecionados e permitir excluir do envio
  configurações locais, caches, credenciais e arquivos desnecessários.
  Definir como validar exclusões sem perder dependências do aplicativo.
- Diferenciar a seleção de uma pasta acessível na estação da importação
  direta por compartilhamento. Se essa segunda modalidade for aprovada,
  usar origens cadastradas e autorizadas, acesso restrito de leitura e
  cópia para o mesmo armazenamento privado do portal.
- Mostrar progresso, cancelamento e mensagens de erro que orientem o
  colaborador. Escolher a estratégia de retomada ou reenvio conforme o
  tamanho dos pacotes e as condições da LAN.
- Receber o conteúdo em uma área temporária privada. Validar o inventário
  e concluir a cópia antes de liberar a versão para revisão.
- Usar identificadores gerados pelo portal no caminho de armazenamento.
  Exemplo conceitual: `repositorio/<id-sistema>/<id-versao>/`. Guardar no
  banco a referência, os caminhos relativos e os metadados dos arquivos.
- Processar os metadados da cópia recebida para sugerir instaladores
  `.msi` ou `.exe`, executáveis portáteis, README e ícone. Fazer a análise
  estática e a extração de recursos sem executar os arquivos enviados.
- Se houver vários candidatos ou se a classificação for ambígua, permitir
  ao responsável escolher o arquivo principal e classificá-lo. Registrar
  a seleção e conferir as dependências necessárias para distribuição.
- Tratar duplicidade, interrupções, falta de espaço e falhas entre o banco
  e o armazenamento. Documentar como retomar, reconciliar ou limpar
  importações incompletas com segurança.

6. VERSIONAMENTO E PUBLICAÇÃO

- Separar o cadastro do sistema das suas versões, arquivos, documentação
  e registros de auditoria.
- Propor estados e transições, incluindo rascunho, recebimento,
  processamento, revisão, publicação, reprovação e retirada. Documentar
  quem pode executar cada transição e como o usuário vê o resultado.
- Publicar somente versões com cópia completa, inventário conferido,
  verificações concluídas e aprovação registrada.
- Preservar os arquivos publicados como imutáveis. Alterações no pacote
  geram uma nova versão. Permitir retirar uma versão problemática e voltar
  a recomendar uma versão anterior que ainda esteja liberada.
- Definir como tratar aprovação concorrente, substituição do mantenedor e
  transferência de responsabilidade entre setores ou colaboradores.
- Registrar na auditoria quem enviou, revisou, aprovou, publicou, retirou
  e baixou um pacote, com sistema, versão, horário e resultado. Na entrega
  manual, registrar o download como download. O status de instalação só
  deve ser registrado quando houver evidência da sua execução.

7. SEGURANÇA, REDE E OPERAÇÃO

- Elaborar um modelo de ameaças com riscos, controles e critérios
  verificáveis para dados sigilosos, uploads de binários, distribuição
  de pacotes, acesso indevido, vazamento de credenciais e alterações de
  arquivos.
- Definir DNS interno, HTTPS, certificados, VLANs autorizadas, regras de
  firewall, portas, origem e destino das comunicações. Separar o acesso
  dos colaboradores do acesso administrativo ao Linux, banco e armazenamento.
- Guardar arquivos fora da raiz pública do servidor web. Entregar arquivos
  por uma rota autorizada e sujeita às regras vigentes da versão. Aplicar
  a mesma política ao download individual e ao download de um pacote que
  contenha um instalador sujeito à nova autenticação.
- Tratar uploads como conteúdo não confiável. Definir quarentena, análise
  isolada com privilégio mínimo, verificação antimalware, validação de
  tipo, cotas, limites de descompactação e validação de caminhos. Impedir
  que o processamento escreva fora da área reservada ao envio.
- Bloquear publicação de conteúdo reprovado ou com verificações pendentes.
  Mostrar um estado compreensível e registrar a causa para a TI.
- Calcular SHA-256 dos artefatos e registrar no inventário. Definir
  verificações durante a importação, publicação e restauração. Avaliar
  assinatura digital dos instaladores com a TI e explicar como ela
  complementa a conferência de integridade e a aprovação.
- Definir gestão de segredos, proteção dos logs, acesso à auditoria,
  retenção de versões, monitoramento do disco e alertas de falhas.
- Planejar backup coordenado do banco e dos arquivos. Definir com a TI a
  perda de dados aceitável e o tempo de recuperação. Documentar o teste de
  restauração com validação dos vínculos e hashes.

8. ARQUITETURA E DOCUMENTAÇÃO

Avalie um monólito modular com processamento assíncrono de uploads como
opção inicial. Justifique a stack com base nas competências da equipe, na
infraestrutura Linux, no volume e no custo de operação. Considere o banco
para metadados e o diretório privado do servidor para os arquivos. Avalie
outras opções de armazenamento apenas se houver necessidade demonstrada.

Entregue, após o levantamento:

- Documento de visão, escopo do MVP e requisitos funcionais e operacionais.
- Diagramas Mermaid da topologia e do fluxo de publicação.
- Modelo de dados, matriz de permissões e estados das versões.
- Contrato inicial da API com autenticação, erros, upload e download.
- Registro das decisões de arquitetura com justificativas, dependências e
  condições que podem exigir revisão.
- Backlog por etapas, histórias de usuário e critérios de aceite.
- Guia da estrutura do código e dos módulos, com responsabilidades e
  pontos de extensão.
- Documentação de desenvolvimento, implantação, atualização, suporte,
  monitoramento, backup e restauração.
- Guia rápido para quem envia, aprova e baixa sistemas.

Se existir Git corporativo, avalie futuramente vincular uma versão do
catálogo a um commit ou tag. Preserve a relação entre o código-fonte,
a documentação e o instalador publicado para facilitar manutenção e auditoria.

9. QA E CRITÉRIOS DE ACEITE

Monte uma matriz que ligue requisito, cenário, resultado esperado e evidência.
Defina testes unitários, de integração e de ponta a ponta. Inclua:

- Abrir o catálogo automaticamente em uma estação Windows do domínio.
- Pesquisar e consultar documentação autorizada sem nova autenticação.
- Confirmar que upload e download de instalador exigem nova autenticação.
  Cancelar, usar outra identidade ou deixar expirar a confirmação deve
  impedir a ação. Testar também URL direta, API e download por pacote.
- Importar uma pasta com subpastas e verificar inventário, estrutura e
  integridade da cópia. Desligar a estação ou mover a pasta original e
  comprovar que a versão publicada continua disponível.
- Processar um `.msi`, um `.exe`, uma pasta sem instalador, um projeto sem
  ícone e uma pasta com vários executáveis. Verificar classificação,
  confirmação humana quando necessária e comportamento do catálogo.
- Simular falhas de upload, processamento, armazenamento cheio e análise
  indisponível. Verificar que versões parciais ficam indisponíveis e que
  versões anteriores continuam acessíveis.
- Verificar permissões na busca, no histórico, na visualização de código,
  nas imagens e no download. Usar contas com perfis e setores diferentes.
- Aprovar, publicar, retirar e voltar a recomendar uma versão anterior.
  Conferir as transições, o acesso e a auditoria.
- Restaurar o banco e os arquivos e demonstrar que o catálogo encontra
  cada cópia publicada com o hash esperado.
- Medir o comportamento com volumes representativos na LAN e documentar
  os limites observados.

10. ORDEM PROPOSTA DE EXECUÇÃO

1. Levantar requisitos e validar as dependências com a TI.
2. Provar a entrada automática e a nova autenticação em uma estação do
   domínio, usando a infraestrutura prevista para o portal.
3. Provar a cópia de uma pasta de teste para o Linux, a preservação das
   subpastas e a recuperação após interrupção.
4. Aprovar arquitetura, permissões e critérios de aceite do MVP.
5. Implementar um fluxo completo com dados fictícios, da importação à
   publicação e ao download de um instalador aprovado.
6. Adicionar catálogo, documentação, revisão, histórico e auditoria.
7. Homologar com um conjunto controlado de estações e pacotes fictícios.
   Testar restauração antes de importar os projetos reais da empresa.

Em cada etapa, informe o que foi entregue, quais testes foram executados,
quais decisões foram tomadas e o que ainda depende de validação da empresa.
Use dados fictícios no desenvolvimento inicial e nos exemplos.