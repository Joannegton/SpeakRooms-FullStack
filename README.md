# SpeakRooms – Plataforma Colaborativa de Conversação em Inglês

## Visão Geral

**SpeakRooms** é uma plataforma inovadora de prática e aprendizado de inglês que conecta pessoas para conversações em tempo real, em **salas temáticas** baseadas em interesses e níveis de fluência. Diferente dos métodos tradicionais, o SpeakRooms promove o aprendizado colaborativo entre pares, incentivando a fluência através de interações naturais e significativas.

## Missão

Democratizar o aprendizado de inglês por meio de conversações reais, oferecendo um ambiente acessível, seguro e interativo onde aprendizes de diferentes níveis possam praticar, evoluir e se conectar com pessoas do mundo todo.

## Principais Funcionalidades

### 🏷️ Salas de Conversação Temáticas
- Escolha entre diversas salas organizadas por tema e nível de fluência (iniciante, intermediário, avançado).
- Possibilidade de criar ou agendar salas públicas ou privadas.
- Participação por voz, vídeo ou chat textual.

### 🤝 Compatibilidade entre Pares
- Match inteligente com base em nível de inglês, interesses e objetivos.
- Perfis personalizados com bio, habilidades e metas.
- Sugestões automáticas de salas e parceiros ideais.

### 📅 Sessões Interativas
- Agendamento de encontros com lembretes automáticos.
- Integração com videoconferência e ferramentas de suporte à conversa.
- Temas sugeridos, perguntas disparadoras e recursos durante as sessões.

### 📚 Biblioteca Colaborativa
- Compartilhamento e organização de materiais entre usuários.
- Upload/download de PDFs, vídeos, áudios e links úteis.
- Sistema de avaliação, curadoria comunitária e recomendações automáticas.

### 📊 Acompanhamento de Progresso
- Dashboard com histórico de sessões, tempo falado e áreas mais praticadas.
- Sistema de gamificação com conquistas, desafios e recompensas.
- Feedback pós-sessão para autoavaliação e evolução contínua.

### 💬 Comunicação Integrada
- Chat em tempo real com tradução opcional e correção de frases.
- Fóruns por temas e comunidades de interesse.
- Notificações de novos eventos, convites e mensagens importantes.

## Tecnologias Utilizadas

- **Frontend:** React, Vite, TypeScript, Tailwind CSS, Atomic Design
- **Backend:** NestJS, TypeScript, Domain-Driven Design (DDD), TypeOrm.
- **Banco de Dados:** PostgreSQL e MongoDB, conforme necessidade
- **Comunicação em Tempo Real:** WebSockets
- **Infraestrutura:** Docker, CI/CD, autenticação segura com OAuth/JWT

## Diferenciais

- **Aprendizado Natural e Contextualizado:** Prática do inglês em contextos reais de uso.
- **Encontros entre Pares:** Aprendizado entre pessoas com interesses e objetivos semelhantes.
- **Organização por Salas e Tópicos:** Estrutura que favorece fluência e confiança.
- **Experiência Personalizada:** Sugestões adaptadas ao perfil do usuário.
- **Acessibilidade e Inclusão:** Suporte multilíngue e recursos acessíveis para todos.

## Benefícios para os Usuários

- Desenvolva a fluência através da prática regular e real.
- Construa confiança ao falar em inglês com outras pessoas como você.
- Conheça novas culturas e amplie sua rede de contatos.
- Estude de forma flexível, no seu tempo e do seu jeito.
- Economize com uma solução acessível, eficaz e moderna.

## Público-Alvo

- Estudantes de inglês (níveis A1 ao C2)
- Profissionais que precisam aprimorar a comunicação internacional
- Preparação para exames de proficiência
- Entusiastas de idiomas e intercambistas
- Educadores que desejam criar espaços colaborativos

## Como rodar

Requisitos: Docker e Docker Compose.

```bash
git clone https://github.com/Joannegton/SpeakRooms-FullStack.git
cd SpeakRooms-FullStack
docker compose up --build
```

O repositório é um monorepo com `frontend/` (React + Vite + TypeScript) e `backend/` (NestJS + TypeScript + DDD). Veja `DEVELOPMENT.md` para o fluxo de desenvolvimento.

## Estado Atual do Projeto

O **SpeakRooms** está em fase inicial de desenvolvimento. As primeiras tarefas envolvem a configuração do frontend com React + Vite + TypeScript + Tailwind + Material UI (seguindo o Design Atômico), e do backend com NestJS + TypeScript + DDD.

## Contribuições

Contribuições são muito bem-vindas! Seja você desenvolvedor, designer, educador ou entusiasta de idiomas, há espaço para colaborar. Consulte nosso guia de contribuição e entre em contato!

## Visão de Futuro

- Lançamento de aplicativo mobile (iOS/Android)
- Integração com inteligência artificial para análise de fala e correções
- Expansão para novos idiomas além do inglês
- Parcerias com instituições educacionais e certificações integradas
- Tradução simultânea e assistente conversacional em tempo real

---

**SpeakRooms: fale mais, aprenda melhor, conecte-se com o mundo.**