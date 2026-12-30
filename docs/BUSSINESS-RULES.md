RN01:
Um agente deve estar vinculado a um provedor
habilitado antes de executar tarefas.

RN02:
Uma execução deve pertencer a uma tarefa.

RN03:
Uma tarefa pode possuir múltiplas execuções.

RN04:
Uma tarefa não pode ser iniciada enquanto
suas dependências obrigatórias não forem concluídas.

RN05:
Uma execução concluída não pode voltar
para o estado RUNNING.

RN06:
Cada execução que possa ler ou alterar um repositório deve possuir um workspace autorizado; execução sem workspace só é permitida para operação explicitamente sem filesystem.

RN07:
Uma execução de escrita possui workspace exclusivo, branch/commit base registrados e ownership validado pelo runtime.

RN08:
Uma operação/capability não suportada pelo provider selecionado deve ser recusada explicitamente; não pode ser simulada.

RN09:
Retry cria uma nova Execution ligada à anterior. Uma Execution terminal não volta a executar.

RN10:
Eventos persistidos usam sequence monotônico atribuído pelo Control Plane; eventos de provider não são fonte de cursor de replay.

RN11:
Dependências de Task são um DAG validado; tarefa dependente não pode ser despachada antes de dependências obrigatórias concluídas.

RN12:
Segredos são resolvidos no worker autorizado e nunca persistidos em snapshots, eventos, respostas ou logs.

Fonte canônica de estados, contratos e exceções: `docs/03-domain/DOMAIN-MODEL.md` e `docs/04-contracts/`.
