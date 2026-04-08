
# 🗓️ Agente de IA para Agendamentos — Gerenciador de Google Calendar por Mensagem

Agente de IA criado com **n8n** que recebe mensagens multimídia via Telegram (texto, áudio e imagem) e gerencia completamente uma agenda no **Google Calendar** através de conversa natural.

---

## 📌 Visão Geral

Este projeto automatiza o gerenciamento de agendamentos usando um **Agente de IA** conectado ao Google Calendar. O usuário pode enviar qualquer tipo de mensagem — texto, voz ou imagem — e o agente entende a intenção e executa a ação correta no calendário automaticamente.

Sem gerenciamento manual de agenda. Só conversar com o bot.



## 🔁 Como Funciona

### Recepção de Mensagens
- Recebe mensagens via **Telegram** (texto, áudio ou imagem)
- Roteia cada tipo de mídia com um **nó Switch**
- **Áudio** → transcrito com **Whisper (OpenAI)**
- **Imagem** → analisada com **OpenAI Vision**
- Todos os inputs são normalizados em texto antes de chegar ao Agente de IA

### Agente de IA
O núcleo do sistema é um **Agente de IA com memória** (Simple Memory) conectado a **5 ferramentas do Google Calendar**:

| Ferramenta | O que faz |

| verificar_disponibilidade | Verifica se um horário está disponível |
| criar_agendamento | Cria um novo evento no calendário |
| consultar_agendamentos | Lista os agendamentos existentes |
| excluir_agendamento | Exclui um evento agendado |
| editar_agendamento | Atualiza um evento existente |

### Visualização do Fluxo




## 🔗 Fluxo Completo


Usuário envia mensagem no Telegram (texto, áudio ou imagem)
        ↓
Mensagem é roteada pelo tipo de mídia (Switch)
        ↓
Áudio é transcrito / Imagem é analisada (OpenAI)
        ↓
Mensagem é normalizada e adicionada ao buffer de conversa
        ↓
Agente de IA interpreta a intenção
        ↓
Agente chama a ferramenta correta do Google Calendar
        ↓
Resposta é enviada de volta ao usuário via Telegram


---

## 🛠 Tecnologias Utilizadas

| Ferramenta | Uso |
|------------|-----|
| n8n | Automação dos fluxos |
| Telegram API | Canal de comunicação com o usuário |
| OpenAI (GPT-4 + Whisper) | Agente de IA, análise de imagem, transcrição de áudio |
| Google Calendar API | Gerenciamento completo da agenda |
| Simple Memory | Contexto e memória da conversa |

---

## 💡 Destaques do Projeto

- ✅ Aceita mensagens de texto, áudio e imagem
- ✅ Controle completo do Google Calendar (criar, consultar, editar, excluir)
- ✅ IA com memória persistente para conversas naturais de múltiplos turnos
- ✅ Verifica disponibilidade antes de agendar
- ✅ Zero gerenciamento manual de agenda após a configuração

## 📲 Outros Canais Suportados

Embora esta implementação use o **Telegram**, a mesma automação pode ser facilmente adaptada para **WhatsApp** ou **Instagram Direct** — basta trocar os nós de mensagem. O agente de IA e todas as ferramentas do calendário permanecem exatamente os mesmos.

---

## 👩‍💻 Autor

Desenvolvido por **Jessé Honório Carvalho** — Apaixonada por automação e Inteligência Artificial.

Me encontre no [LinkedIn](https://www.linkedin.com/in/jessé-honório-carvalho-3125892b5/) | [GitHub](https://github.com/Jh5611)
