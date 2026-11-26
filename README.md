# DarUmHelp

Plataforma web que conecta **alunos** a **professores particulares**: o aluno encontra professores verificados por disciplina, lê as avaliações, agenda a aula com a duração que precisa, paga (pagamento simulado), conversa com o professor por chat em tempo real e assiste à aula por videochamada. O professor gerencia disciplinas, janelas de disponibilidade, perfil, carteira e saques.

Projeto da disciplina **Soluções Computacionais** (turma GPE02M80093).
**Integrantes:** Bárbara Eloi, Brenda Brigida, Arthur Henry, Davi Silva e Gabriela Melo.

## Tecnologias

- **Back-end:** Python 3.12, Django 5.0, Django REST Framework, Django Channels + Daphne (WebSocket/ASGI)
- **Banco de dados:** MySQL 8.0
- **Front-end:** HTML5, JavaScript, Tailwind CSS e ícones Lucide
- **Tempo real:** chat por WebSocket e videochamada WebRTC
- **Infraestrutura:** Docker e Docker Compose

## Estrutura

```
DarUmHelp-api/     back-end Django
  darumhelp/       configurações, rotas HTTP e WebSocket, entrega do front-end
  contas/          cadastro, login, perfis, favoritos, cartões, troca de e-mail
  professores/     busca, disciplinas, disponibilidade, currículo (triagem automática), carteira e saques
  agendamento/     aulas, pagamento, cancelamento e reembolso, avaliações, chat, denúncias, moderação
  realtime/        consumers WebSocket (chat e sinalização da videochamada)
DarUmHelp-web/     front-end (index.html e script.js)
diagramas-png/     diagramas UML e de banco de dados (fontes em diagramas-png/fontes)
banco-de-dados/    estrutura do banco MySQL (tabelas e relacionamentos) em darumhelp.sql
```

A documentação completa do projeto (requisitos, arquitetura, diagramas, banco de dados, testes e considerações finais) está em [`Roteiro_Projeto_Desenvolvimento_Solucao_Computacional_Final.docx.pdf`](Roteiro_Projeto_Desenvolvimento_Solucao_Computacional_Final.docx.pdf).

## Como executar

Pré-requisito: Git e Docker com Docker Compose.

```bash
git clone https://github.com/babilods/DarUmHelp.git
cd DarUmHelp/DarUmHelp-api
cp .env.example .env          # ajuste as senhas se quiser
docker compose up -d --build  # sobe o MySQL e a aplicação (as migrations rodam sozinhas)
docker compose exec api python manage.py createsuperuser   # usuário do painel /admin/
docker compose exec api python manage.py seed_dados        # (opcional) dados de exemplo
```

Acesse **http://localhost:8000** (site) e **http://localhost:8000/admin/** (painel administrativo).

## Acesso pela internet (demonstração)

Para a apresentação, o site rodando no computador do grupo foi exposto na internet com o **Tailscale Funnel** (gratuito), em um endereço HTTPS fixo: **https://darumhelp.taild1ac55.ts.net**. O HTTPS é necessário para o navegador liberar câmera e microfone na videochamada.

```bash
tailscale funnel --bg 8000     # publica a porta 8000 (continua ativo após reiniciar)
tailscale funnel status        # mostra o endereço público
```

O domínio público precisa estar no `.env`:

```
ALLOWED_HOSTS=localhost,127.0.0.1,darumhelp.taild1ac55.ts.net
CSRF_TRUSTED_ORIGINS=http://localhost:8000,https://darumhelp.taild1ac55.ts.net
```

Depois de alterar o `.env`, recrie o container com `docker compose up -d api`. O site só fica no ar enquanto o computador estiver ligado. No Windows, um script na pasta de inicialização liga o WSL ao entrar no sistema, e o Docker sobe o MySQL e a aplicação sozinho.

## Banco de dados

O arquivo [`banco-de-dados/darumhelp.sql`](banco-de-dados/darumhelp.sql) traz a **estrutura** do banco MySQL, gerada com `mysqldump --no-data`: as 22 tabelas, com colunas, tipos, chaves primárias, chaves estrangeiras (relacionamentos) e índices. Não contém dados de usuários.

Essa mesma estrutura é criada automaticamente pelas migrations do Django ao subir o projeto com Docker. O arquivo serve para consultar o modelo do banco ou recriá-lo direto no MySQL (por exemplo, pelo MySQL Workbench, em *Server → Data Import*).

## Testes

```bash
cd DarUmHelp-api
docker compose exec -e DATABASE_USER=root -e DATABASE_PASSWORD=<senha root do .env> api python manage.py test
```

Os testes usam o usuário `root` do MySQL (a senha é a `DATABASE_ROOT_PASSWORD` do `.env`), porque o Django precisa criar um banco temporário `test_darumhelp`. O usuário normal da aplicação não tem essa permissão.

A suíte tem 107 testes automatizados (unidade, funcionais e integração com o MySQL e com os WebSockets), com cobertura de 89%.

## Observações

- Pagamentos, reembolsos e saques são **simulados** (não há gateway bancário real).
- Arquivos enviados pelos usuários (fotos, currículos e documentos) ficam em `DarUmHelp-api/media/`, que **não** é versionado por conter dados pessoais.
