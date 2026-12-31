# Kanvox

Sistema web de gerenciamento de projetos com transcrição de áudio para relatórios (Whisper).
Trabalho de Graduação — Fatec Ourinhos, ADS. O documento completo do projeto está em [docs/PROJETO_KANVOX.md](docs/PROJETO_KANVOX.md).

**Versão da defesa:** tag `v1.0-defesa` (dezembro/2026).

## O que o Kanvox faz

- **Contas e perfis:** cadastro e login com JWT, recuperação de senha por e-mail, edição de perfil (nome e senha) e senha forte no cadastro. Os e-mails são normalizados (minúsculas), então `Maria@x.com` e `maria@x.com` são a mesma conta.
- **Projetos com papéis por projeto:** Gestor, Membro e Observador. O convite fica **pendente** até o convidado aceitar ou recusar.
- **Quadro Kanban:** colunas A Fazer, Em Andamento, Bloqueado, Em Revisão e Concluído, com arrastar e soltar, prioridade (baixa, média, alta), **vários responsáveis por tarefa**, **dependência entre tarefas** (sem ciclos), filtro do quadro e indicadores de tarefas bloqueadas e atrasadas.
- **Devolutiva na tarefa:** comentários, anexos (até 10 MB) e **histórico de atividade** gerado automaticamente.
- **Linha do tempo:** tarefas abertas agrupadas por prazo (atrasadas, hoje, esta semana, mais adiante, sem prazo).
- **Notificações:** sino na tela, com rotina automática que avisa sobre prazos vencidos.
- **Relatórios narrados por voz:** o Gestor grava o áudio, o **Whisper local** transcreve, ele revisa o texto e salva. O relatório pode ser exportado em **PDF**.

## Estrutura do repositório

| Pasta | O que tem |
|---|---|
| `src/main/java/br/edu/fatec/kanvox/` | Backend (Spring Boot): `controlador`, `servico`, `repositorio`, `modelo`, `config` |
| `src/main/resources/static/` | Frontend em HTML/CSS/JS puro |
| `src/test/` | Testes JUnit (71 testes) |
| `transcritor/` | Servidor Python com o Whisper local — ver [transcritor/README.md](transcritor/README.md) |
| `deploy/`, `deploy.ps1`, `deploy-notebook.ps1` | Arquivos e scripts de implantação |
| `docs/` | Documento do projeto e estudo de migração para servidor único |
| `Diagramas/` | Diagramas UML, ER e de fluxo (arquivos `.png` e fontes `.asta`) |
| `PrintsTelas/` | Capturas das telas do sistema |
| `Templetes-Documentações/` | Templates do TG e os slides da defesa |

## Requisitos para rodar

- **[Java 21 (JDK)](https://adoptium.net/)** — confira com `java -version`; precisa ser o JDK (não só o JRE), porque o Maven compila o projeto. O Maven em si já vem embutido pelo wrapper `mvnw`, não precisa instalar separado.
- **[PostgreSQL](https://www.postgresql.org/download/)** local (o projeto foi feito e testado na versão 18) — ver seção [Banco de dados](#banco-de-dados) abaixo.
- **[Git](https://git-scm.com/downloads)** para clonar o repositório.
- **[Python 3.10+](https://www.python.org/downloads/)** — só para a transcrição de áudio dos relatórios, que roda localmente com o Whisper (ver [transcritor/README.md](transcritor/README.md)). Sem ele o resto do sistema funciona normalmente.
- **[VS Code](https://code.visualstudio.com/)** (opcional, mas é o editor usado no projeto) — ver seção [Configurar o VS Code](#configurar-o-vs-code) abaixo.
- **(Opcional) SMTP para recuperação de senha** — sem isso, o "Esqueceu sua senha?" ainda funciona (gera o token normalmente), só não envia o e-mail de verdade; o erro fica só no log (degradação graciosa). Para enviar de verdade, gere uma ["senha de app"](https://myaccount.google.com/apppasswords) no Gmail (não a senha normal da conta) e defina como mostrado abaixo.

## Banco de dados

1. Instale o PostgreSQL (link acima) — no instalador do Windows, o pgAdmin já vem junto. Anote a senha que você definir para o superusuário `postgres` durante a instalação.
2. Confira se o serviço está rodando: abra `services.msc` (Win+R → digite `services.msc`) e procure por algo como **`postgresql-x64-18`** — o status precisa estar "Em execução". Se não estiver, clique com o botão direito → Iniciar.
3. Crie o usuário e o banco **dedicados ao projeto** (feito uma única vez) — abra o pgAdmin, conecte no servidor local como `postgres`, clique com o botão direito no banco `postgres` → **Query Tool**, e rode:

   ```sql
   CREATE USER kanvox WITH PASSWORD 'kanvox';
   CREATE DATABASE kanvox OWNER kanvox;
   ```

   (o mesmo funciona pelo `psql` no terminal, se preferir linha de comando em vez do pgAdmin)

4. Pronto — a aplicação se conecta por padrão com `kanvox` / `kanvox` (usuário e banco dedicados, nenhuma senha pessoal do PostgreSQL fica no código). As tabelas são criadas sozinhas na primeira vez que a aplicação sobe (`spring.jpa.hibernate.ddl-auto=update`), não precisa rodar nenhum script de schema.

## Configurar o VS Code

O projeto já traz um `.vscode/extensions.json` — ao abrir a pasta pela primeira vez, o VS Code mostra um aviso "This workspace has extension recommendations" com um botão **Install All**. Se não aparecer, instale manualmente pela aba Extensions (`Ctrl+Shift+X`), buscando por:

| Extensão | ID | Para quê |
|---|---|---|
| Extension Pack for Java | `vscjava.vscode-java-pack` | Suporte a Java: autocompletar, navegação, debugger e o runner de testes (JUnit) |
| Spring Boot Extension Pack | `vmware.vscode-boot-dev-pack` | Autocompletar de `application.properties`, navegação nos endpoints REST e o painel **Spring Boot Dashboard** |

Ou pelo terminal, de uma vez:

```
code --install-extension vscjava.vscode-java-pack
code --install-extension vmware.vscode-boot-dev-pack
```

Depois de instaladas, o VS Code leva um tempinho **indexando o projeto** (barra de progresso no canto inferior direito) antes de os comandos abaixo aparecerem — é normal na primeira vez.

**Rodar a aplicação pelo VS Code** (sem digitar nada no terminal): abra `src/main/java/br/edu/fatec/kanvox/KanvoxAplicacao.java` e clique em **Run** (aparece flutuando acima de `public static void main`) — ou abra o painel **Spring Boot Dashboard** na barra lateral esquerda e clique no ▶ ao lado de `kanvox`. Pra debugar (com breakpoints), use **Debug** no mesmo lugar em vez de Run, ou `F5`.

**Rodar os testes pelo VS Code**: abra a aba **Testing** (ícone de frasco na barra lateral esquerda) e clique em **Run Tests** no topo pra rodar tudo — ou clique no ▶ verde que aparece do lado de cada `@Test`/classe, direto no editor, pra rodar só um teste.

Essas duas opções fazem exatamente o mesmo que os comandos de terminal (`mvnw spring-boot:run` e `mvnw test`) mostrados mais abaixo — use o que for mais confortável.

### Credenciais (arquivo `.env`)

Nenhuma credencial fica no código (RNF-02) — todas vêm de variáveis de ambiente, lidas de um arquivo `.env` na raiz do projeto (o próprio `KanvoxAplicacao` carrega ele automaticamente ao iniciar). Esse arquivo **nunca é commitado** (está no `.gitignore`).

Copie o modelo e preencha com os seus valores:

```
copy .env.example .env
```

| Variável | Obrigatória? | Descrição |
|---|---|---|
| `BANCO_URL`, `BANCO_USUARIO`, `BANCO_SENHA` | Não | Só se usar um banco diferente do padrão `kanvox`/`kanvox` |
| `CHAVE_JWT` | Não em dev, sim em produção | Chave de assinatura dos tokens JWT |
| `TRANSCRICAO_URL`, `TRANSCRICAO_MODELO`, `TRANSCRICAO_CHAVE_API` | Não | Só para usar a API da Groq no lugar do [transcritor local](transcritor/README.md) (que é o padrão e não precisa de nada aqui) |
| `SMTP_USUARIO`, `SMTP_SENHA` | Só para envio real de e-mail | Conta e senha de app do Gmail |
| `KANVOX_URL_BASE` | Não em dev, sim em produção | Endereço público usado no link de redefinição de senha (em produção, o domínio com `https://`) |
| `SERVER_PORT` | Não | Porta do servidor (padrão `8080`) |
| `SERVER_ADDRESS` | Não em dev, sim em produção | Em produção use `127.0.0.1`, deixando o Caddy como único ponto exposto |

## Como rodar a aplicação

Pelo terminal (na raiz do projeto) — ou use o botão **Run** do VS Code, explicado acima:

```
.\mvnw.cmd spring-boot:run
```

Abra **http://localhost:8080** no navegador (a porta padrão é 8080; para mudar, defina `SERVER_PORT` no `.env`) — a página inicial aparece, apresentando o sistema. O frontend é HTML/CSS/JS puro, servido pelo próprio Spring Boot a partir de `src/main/resources/static/` (sem build, sem npm — a única biblioteca é o SortableJS, um arquivo local em `js/sortable.min.js`).

**Telas:** página inicial (`index.html`) → login/cadastro (`login.html`) → lista de projetos (`projetos.html`) → página do projeto (`projeto.html`) com o quadro Kanban (drag-and-drop e filtro, atualizado por polling a cada 5s), membros, linha do tempo, notificações (sino) e relatórios com narração por voz (gravação pelo microfone → transcrição → revisão → salvar, com exportação em PDF). O diálogo **Meu perfil**, na barra lateral, permite trocar o nome e a senha, e há tema claro e escuro. Capturas de todas as telas estão em [`PrintsTelas/`](PrintsTelas/).

**Transcrição de áudio (opcional):** para usar a narração dos relatórios, suba também o transcritor local (na pasta `transcritor/`, porta 8001) seguindo o [transcritor/README.md](transcritor/README.md).

## Como colocar em produção (VPS + HTTPS)

Guia completo passo a passo — criação da VPS gratuita na Oracle Cloud, DNS, systemd e Caddy (HTTPS automático) — em [`deploy/GUIA_DEPLOY.md`](deploy/GUIA_DEPLOY.md). Para atualizar um servidor já configurado, `deploy.ps1` gera o JAR e o envia à VPS de produção, e `deploy-notebook.ps1` faz o mesmo para o ambiente de teste (servidor único, ver [`docs/MIGRACAO_SERVIDOR_UNICO.md`](docs/MIGRACAO_SERVIDOR_UNICO.md)).

## Como rodar os testes

Pelo terminal — ou use a aba **Testing** do VS Code, explicada acima:

```
.\mvnw.cmd test
```

São 71 testes, e usam o banco em memória H2 — **não precisam de PostgreSQL instalado**.

**Nota sobre mudanças em enums:** o `ddl-auto=update` do Hibernate cria colunas novas automaticamente, mas **não atualiza** a restrição `CHECK` de uma coluna quando um enum Java ganha um valor novo (ex.: ao adicionar `EM_REVISAO` em `StatusTarefa`). Se isso acontecer com um banco que já existe, o sintoma é um erro 500 do tipo `violates check constraint`. Solução: `ALTER TABLE <tabela> DROP CONSTRAINT <tabela>_<coluna>_check;` no psql/pgAdmin — o Hibernate recria a constraint certa na próxima inicialização.

## Endpoints implementados

### Autenticação

| Método | Rota | Descrição |
|---|---|---|
| POST | `/api/autenticacao/cadastro` | Público. Cria conta — corpo: `{ "nome", "email", "senha" }`. A senha precisa ser forte: 8+ caracteres e 3 dos 4 tipos (minúscula, maiúscula, número, símbolo) |
| POST | `/api/autenticacao/login` | Público. Login — corpo: `{ "email", "senha" }`; devolve `{ "token" }` |
| POST | `/api/autenticacao/esqueci-senha` | Público. Corpo: `{ "email" }`. Sempre responde com a mesma mensagem genérica (evita revelar quais e-mails estão cadastrados) |
| POST | `/api/autenticacao/redefinir-senha` | Público. Corpo: `{ "token", "novaSenha" }`. Token vem do link recebido por e-mail, válido por 1h e utilizável uma única vez |
| GET | `/api/autenticacao/token-recuperacao/{token}` | Público. Devolve `{ "email" }` da conta associada a um token válido — usado pela tela de redefinição para mostrar de qual conta a senha está sendo trocada |
| GET | `/api/autenticacao/eu` | Exige token. Devolve os dados do usuário logado |
| PUT | `/api/autenticacao/perfil` | Exige token. Edita o nome — corpo: `{ "nome" }` |
| PUT | `/api/autenticacao/senha` | Exige token. Troca a senha — corpo: `{ "senhaAtual", "novaSenha" }` (a nova senha também precisa ser forte) |

### Projetos e membros (exigem `Authorization: Bearer <token>`)

| Método | Rota | Descrição |
|---|---|---|
| POST | `/api/projetos` | Cria projeto — corpo: `{ "nome", "descricao" }`; quem cria vira Gestor |
| GET | `/api/projetos` | Lista os projetos em que o usuário logado participa |
| GET | `/api/projetos/{id}` | Visão geral: dados, membros, progresso, tarefas em aberto |
| PUT | `/api/projetos/{id}` | Edita nome/descrição (somente Gestor) |
| PUT | `/api/projetos/{id}/encerrar` | Encerra o projeto (somente Gestor) |
| GET | `/api/projetos/{id}/membros` | Lista os membros ativos e os convites pendentes |
| POST | `/api/projetos/{id}/membros` | Convida usuário já cadastrado — corpo: `{ "email", "papel": "MEMBRO" ou "OBSERVADOR" }` (somente Gestor). O convite nasce **pendente**: só dá acesso depois que o convidado aceita |
| DELETE | `/api/projetos/{id}/membros/{usuarioId}` | Remove membro ou cancela convite pendente (somente Gestor) |
| POST | `/api/projetos/{id}/sair` | O usuário logado sai do projeto (Gestor não pode sair) |

### Convites recebidos (exigem `Authorization: Bearer <token>`)

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/convites` | Lista os convites pendentes do usuário logado |
| POST | `/api/convites/{id}/aceitar` | Aceita o convite — o usuário passa a participar do projeto |
| POST | `/api/convites/{id}/recusar` | Recusa o convite |

### Quadro Kanban (exigem `Authorization: Bearer <token>`)

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/projetos/{id}/tarefas` | Lista as tarefas do projeto (endpoint do polling do quadro) |
| POST | `/api/projetos/{id}/tarefas` | Cria tarefa (somente Gestor) — corpo: `{ "titulo", "descricao", "prazo": "2026-08-01", "prioridade": "BAIXA"\|"MEDIA"\|"ALTA", "responsaveis": [{ "id": 2 }], "dependencias": [{ "id": 5 }] }` (prazo, prioridade, responsáveis e dependências opcionais) |
| PUT | `/api/tarefas/{id}` | Edita título, descrição, prazo, prioridade, responsáveis e dependências (**somente Gestor** — o Membro não edita dados, nem das próprias tarefas). Dependências precisam ser do mesmo projeto e não podem formar ciclo |
| PUT | `/api/tarefas/{id}/status` | Move de coluna — corpo: `{ "status": "A_FAZER" \| "EM_ANDAMENTO" \| "BLOQUEADO" \| "EM_REVISAO" \| "CONCLUIDO" }`. Concluir ou reabrir uma tarefa é exclusivo do Gestor — o Membro entrega movendo para "Em Revisão". Uma tarefa só sai de "A Fazer" quando todas as suas dependências estiverem concluídas |
| DELETE | `/api/tarefas/{id}` | Exclui tarefa (somente Gestor) |
| GET | `/api/tarefas/{id}/historico` | Histórico de atividade da tarefa (criação, edições e mudanças de coluna). Só leitura: os registros são gerados automaticamente |

**Permissões no Kanban:** somente o Gestor cria, edita o conteúdo e exclui tarefas, e só ele conclui ou reabre; Membro **apenas movimenta** (arrasta) as tarefas em que é um dos responsáveis entre as colunas — não edita título/descrição/prazo/prioridade/responsáveis, mesmo das próprias tarefas; Observador só visualiza. Projeto encerrado fica somente leitura.

### Comentários e anexos na tarefa — a devolutiva (exigem `Authorization: Bearer <token>`)

| Método | Rota | Descrição |
|---|---|---|
| GET / POST | `/api/tarefas/{id}/comentarios` | Lista ou escreve um comentário — corpo: `{ "texto" }` (Gestor e Membro; Observador só lê) |
| DELETE | `/api/comentarios/{id}` | Exclui um comentário (autor ou Gestor) |
| GET / POST | `/api/tarefas/{id}/anexos` | Lista ou envia um anexo (`multipart/form-data`, campo `arquivo`, limite 10MB) — Gestor em qualquer tarefa, Membro só nas atribuídas a ele |
| GET | `/api/anexos/{id}/download` | Baixa o arquivo |
| DELETE | `/api/anexos/{id}` | Exclui um anexo (quem enviou ou Gestor) |

### Notificações (exigem `Authorization: Bearer <token>`)

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/notificacoes` | Lista as notificações do usuário logado (mais recentes primeiro) |
| PUT | `/api/notificacoes/{id}/lida` | Marca uma notificação como lida |
| PUT | `/api/notificacoes/lidas` | Marca todas como lidas |

**Quando as notificações são geradas:** tarefa atribuída a você por outra pessoa; tarefa do seu projeto marcada como Bloqueado ou movida para Em Revisão (avisa o Gestor); tarefa com prazo vencido (avisa o Gestor — rotina automática a cada 30 minutos); novo comentário numa tarefa (avisa o Gestor e o responsável, exceto quem comentou); convite recebido, e convite aceito/recusado (avisa o Gestor).

### Relatórios e transcrição de áudio (exigem `Authorization: Bearer <token>`, somente Gestor gera/transcreve)

| Método | Rota | Descrição |
|---|---|---|
| POST | `/api/projetos/{id}/transcricoes` | Envia um áudio (`multipart/form-data`, campo `audio`) e recebe `{ "texto": "..." }` para revisar |
| POST | `/api/projetos/{id}/relatorios` | Gera um relatório do estado atual do projeto — corpo opcional: `{ "transcricaoAudio": "texto já revisado" }` |
| GET | `/api/projetos/{id}/relatorios` | Lista os relatórios do projeto (qualquer membro pode ler) |
| GET | `/api/relatorios/{id}/pdf` | Baixa o relatório em PDF |

**Configuração necessária:** a transcrição roda **localmente**, sem API externa — suba o [transcritor](transcritor/README.md) (um servidor Python com o Whisper, na porta 8001) junto com o Kanvox. Sem ele rodando, a transcrição responde com um erro amigável — o resto do sistema continua funcionando normalmente (RNF-03).

**Fluxo com revisão humana (RF-05.5):** o Gestor grava o áudio → chama `/transcricoes` e recebe o texto → revisa/edita na tela → chama `/relatorios` enviando o texto já revisado. A transcrição nunca é salva automaticamente.
