# Campus Connect — mapa de telas e arquitetura de UI

> Documento de referência para o frontend. As imagens enviadas são inspiração visual; a estrutura académica e as regras funcionais do Campus Connect têm prioridade.

## Direção visual

- Manter a sensação em camadas/“espessuras” da referência: navegação lateral, coluna contextual, conteúdo principal e painel de apoio quando fizer sentido.
- Interface social, visual e acolhedora: fotografias, avatares, cards com cantos arredondados, espaços generosos e interações claras.
- Feed com publicações reais de estudantes, incluindo imagens, vídeos, texto, documentos e eventos. Não usar cards estáticos que pareçam apenas um dashboard administrativo.
- A referência visual não obriga todas as páginas a ter o mesmo número de colunas. Cada página adapta a composição à sua tarefa.
- Mobile: sidebar transforma-se em navegação compacta; colunas secundárias passam para drawers, tabs ou secções abaixo do conteúdo.

## Estrutura global autenticada

1. **Sidebar global**: Início, Explorar, Mensagens, Comunidades, Mentores, Notificações, Definições e acesso ao Perfil.
2. **Header**: pesquisa global (estudantes, cursos e comunidades), ação de criar, notificações e menu do utilizador.
3. **Área de página**: conteúdo específico da rota.
4. **Painel contextual opcional**: recomendações, comunidades, eventos ou informações relacionadas. Não é obrigatório em todas as páginas.

## Mapa de páginas

### 1. Início / Feed — `/dashboard`
Página inicial após login.
- Stories/novidades de pessoas e comunidades seguidas; criar story quando a funcionalidade estiver disponível.
- Composer: texto, imagem, vídeo, documento ou evento.
- Feed de publicações com mídia grande e reproduzível; vídeo com controlos e imagem com visualização ampliada.
- Reações, comentários, partilha e guardar.
- Filtros: Para ti, Seguindo, Meu polo, Meu curso; filtro de tipo: Todos, Fotos, Vídeos, Materiais e Eventos.
- Painel contextual: mentores, comunidades e eventos recomendados.
- A seleção e ordenação do feed respeitam universidade/polo/curso e relações de seguimento.

### 2. Explorar — `/explorar`
- Pesquisa e filtros de estudantes, cursos, polos, universidades, comunidades e eventos.
- Separadores: Estudantes, Comunidades, Mentores e Eventos.
- Resultados com contexto académico e ações permitidas (seguir, ver perfil, pedir ligação ou entrar).
- Resultados de outras universidades não devem abrir automaticamente acesso a mensagens privadas; respeitar autorização/aceitação.

### 3. Mensagens — `/mensagens`
- Layout de mensageiro: lista de conversas + janela de conversa; pesquisa, estados de leitura e indicador online quando suportado.
- Conversas privadas e conversas de comunidades no mesmo centro de comunicação, visualmente diferenciadas.
- Composer de mensagem e suporte futuro para anexos.
- A criação/abertura de conversa privada respeita as regras de autorização entre estudantes.

### 4. Comunidades — `/comunidades`
- Separadores: Minhas comunidades, Descobrir e Convites/Pedidos.
- Cards com imagem/capa, descrição, membros e regra de entrada.
- Ação **Criar comunidade**.
- Formulário de criação: nome, descrição, capa, tema, universidade/polo/curso opcional, entrada livre ou mediante aprovação.
- Comunidades podem reunir estudantes de diferentes universidades conforme a política definida pelo criador.

### 5. Detalhe da comunidade — `/comunidades/<id>`
- Capa, nome, descrição, membros, regras e estado de participação.
- Tabs: Publicações, Chat, Membros, Ficheiros, Eventos e Sobre.
- Publicações com texto, imagem, vídeo e documentos.
- Moderadores/admins da comunidade gerem pedidos, regras e conteúdo.

### 6. Mentores — `/mentores`
- Lista e pesquisa de mentores aprovados; filtros por curso, polo e universidade.
- Perfil de mentor apresenta curso, ano, áreas de ajuda e disponibilidade.
- Candidatura “Quero ser mentor” separada da listagem pública.
- Elegibilidade e aprovação são verificadas no backend; a interface não permite autoatribuição livre do papel.
- Mentoria prioriza estudantes do 1.º e 2.º ano; elegibilidade definida pelas regras do projeto (estudantes de 2.º ano ou finalistas do mesmo curso).

### 7. Perfil — `/perfil/<id>`
- Capa, foto, nome, bio e contexto académico.
- Abas: Publicações, Sobre, Curso e Comunidades.
- Perfil próprio: editar dados; perfil de outro estudante: ações conforme relação/permissões.
- Não expor dados privados (email institucional, número de estudante, telefone) publicamente por padrão.

### 8. Notificações — `/notificacoes`
- Categorias: Todas, Menções, Atividade e Sistema.
- Likes, comentários, seguidores, convites/pedidos de comunidade, eventos e decisões de candidatura a mentor.
- Marcar como lida e abrir o destino da notificação.

### 9. Definições — `/definicoes`
- Conta, perfil, privacidade, notificações, segurança e sessão.
- Editar dados académicos com validação; alterações sensíveis podem exigir verificação.
- Preferências de visibilidade e pedidos de autorização.

## Páginas públicas e autenticação

- `/`: página pública/entrada.
- `/login`: iniciar sessão.
- `/signup`: cadastro académico.
- `/logout`: terminar sessão.
- Rotas privadas exigem sessão válida; páginas e ações também verificam permissões no servidor.

## Regras estruturais que a UI nunca deve contrariar

- Feed prioritário do contexto do estudante: universidade/polo/curso e pessoas/comunidades seguidas.
- Estudantes de outras universidades podem ser descobertos, mas seguir, conversar e ver conteúdo restrito depende das regras de autorização.
- Comunidades são o espaço principal para interação interuniversitária.
- Mentor é um estado aprovado e sujeito a elegibilidade, não um papel escolhido livremente no perfil.
- Os filtros e botões da interface não substituem validação e autorização no backend.
- Não preencher a plataforma com cursos, pessoas, mensagens ou publicações fictícias como se fossem dados reais.

## Componentes reutilizáveis

- `AppShell`, `Sidebar`, `Topbar`, `ContextPanel`
- `Avatar`, `UserIdentity`, `AcademicBadge`
- `StoryRail`, `StoryItem`
- `PostComposer`, `PostCard`, `ImagePost`, `VideoPost`, `DocumentPost`, `EventPost`
- `ReactionBar`, `CommentThread`
- `StudentCard`, `MentorCard`, `CommunityCard`, `EventCard`
- `ConversationList`, `ChatWindow`, `MessageBubble`
- `NotificationItem`, `SearchBox`, `FilterBar`, `EmptyState`

## Ordem de implementação sugerida

1. Criar shell partilhado (sidebar, header, área de conteúdo e responsividade).
2. Implementar Feed com cards de texto/imagem/vídeo e dados reais ou estados vazios honestos.
3. Implementar Explorar e Perfil.
4. Implementar Mensagens e Comunidades.
5. Implementar Mentores, Notificações e Definições.
6. Ligar cada ação ao backend, autenticação e autorização; validar todos os acessos no servidor.
