VidaPet — Plataforma de Gestão de Seguro Pet

Webapp de backoffice para gestora de seguro de animais de estimação, integrando três visões em uma única plataforma: Seguradora, Clínicas Parceiras e Veterinários.

Demo

Abra o arquivo index.html diretamente no navegador — sem necessidade de servidor ou instalação.

Sobre o projeto

Projeto desenvolvido como protótipo funcional de uma plataforma SaaS para o setor de pet insurance. A ideia central é que todos os dados fluem entre as áreas: o que o veterinário registra na telemedicina impacta o score de saúde do pet, que por sua vez ajusta automaticamente o preço do plano calculado pela seguradora.

Funcionalidades
Área 1 — Gestão de Riscos (Seguradora)
Dashboard com KPIs executivos (loss ratio, sinistralidade, carteira)
4 gráficos interativos: distribuição de scores, sinistralidade por raça e região, evolução da carteira
Tabela de 120+ pets com filtros, busca e paginação
Algoritmo de precificação automático baseado em score de saúde e histórico de sinistros
Simulador de preço para novos pets (por raça, idade e score estimado)
Sistema de alertas automáticos (risco elevado, fraude, oportunidade de redução)
Exportação para CSV
Área 2 — Gestão de Clínicas Parceiras
Dashboard com faturamento, ticket médio e avaliação
Lista de pacientes com scores de saúde em tempo real
Prontuário digital (consultas, exames, vacinas, relatórios para seguradora)
Calendário de agendamentos visual
Tabela de reembolsos com status de aprovação
Área 3 — Gestão de Veterinários (Telemedicina)
Fila de atendimento em tempo real (chat e videochamada)
Simulação de chat funcional com respostas automáticas
Agenda semanal com horários disponíveis
Histórico de atendimentos e controle de ganhos
Solicitação de saque
Stack
HTML5 / CSS3 / JavaScript — sem frameworks, zero dependências de build
Chart.js — gráficos interativos (histograma, barras, linha, horizontal)
Google Fonts — tipografia (DM Sans + Sora)
Layout responsivo (sidebar colapsável em mobile)
Algoritmo de precificação
Score de saúde	Sinistros (12m)	Ajuste de preço
≥ 85	0	−30%
70–84	≤ 1	0% (manter)
50–69	≥ 2	+30%
< 50	≥ 3	+80%

O score é calculado a partir de dados da coleira IoT do pet, fotos enviadas pelo tutor e relatórios das clínicas parceiras.

Como rodar
bash
# Clone o repositório
git clone https://github.com/seu-usuario/vidapet.git

# Abra o arquivo principal
open index.html   # macOS
start index.html  # Windows

Ou simplesmente faça download do index.html e abra no navegador.

Autor

Guilherme — estudante de Administração na FGV EAESP, com foco em mercado financeiro e tecnologia.
