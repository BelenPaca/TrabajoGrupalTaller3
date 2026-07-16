<template>
  <div class="app-layout">
    <!-- Mobile overlay -->
    <div class="sidebar-overlay" :class="{ show: sidebarOpen }" @click="sidebarOpen = false"></div>

    <!-- ══════════ SIDEBAR ══════════ -->
    <aside class="sidebar" :class="{ open: sidebarOpen }">
      <div class="sidebar-header">
        <div class="logo">
          <div class="logo-icon">🎓</div>
          <div>
            <h1>SabIA Asistente</h1>
            <p>Tu asistente inteligente</p>
          </div>
        </div>
      </div>

      <button class="new-chat-btn" @click="newConversation" id="btn-new-conversation">
        <span>＋</span> Nueva Conversación
      </button>

      <div class="conversations-section">
        <h3>Conversaciones</h3>
        <div v-if="conversations.length === 0" class="empty-conversations">
          No hay conversaciones aún
        </div>
        <div v-for="conv in conversations" :key="conv.id"
             class="conversation-item"
             :class="{ active: conv.id === activeConversationId }"
             @click="selectConversation(conv.id)"
             :id="'conv-' + conv.id">
          <span class="conv-icon">💬</span>
          <div class="conv-info">
            <span class="conv-title">{{ conv.title || 'Nueva conversación' }}</span>
            <span class="conv-date">{{ formatDate(conv.createdAt) }}</span>
          </div>
          <button class="delete-btn" @click.stop="deleteConversation(conv.id)" title="Eliminar conversación">
            🗑️
          </button>
        </div>
      </div>

      <div class="sidebar-footer">
        <div class="config-section">
          <h3>Configuración</h3>
          <div class="config-item" @click="showModelInfo = true" style="cursor: pointer;">
            <div class="ci-icon">🤖</div>
            <div>
              <strong>Modelo Actual</strong>
              <span>openai/gpt-oss-120b</span>
            </div>
          </div>
          <div class="config-item" @click="showAbout = true" style="cursor: pointer;">
            <div class="ci-icon">ℹ️</div>
            <div>
              <strong>Acerca de</strong>
              <span>Información del sistema</span>
            </div>
          </div>
          <div class="config-item" @click="toggleTheme" style="cursor: pointer;">
            <div class="ci-icon">{{ isDarkMode ? '🎨' : '☀️' }}</div>
            <div>
              <strong>Tema</strong>
              <span>{{ isDarkMode ? 'Modo oscuro' : 'Modo claro' }}</span>
            </div>
          </div>
        </div>
        <div class="user-section">
          <div class="user-avatar">U</div>
          <div>
            <strong>Usuario</strong>
            <span>usuario@email.com</span>
          </div>
        </div>
      </div>
    </aside>

    <!-- ══════════ MAIN CONTENT ══════════ -->
    <main class="main-content">
      <!-- Header -->
      <header class="main-header">
        <button class="menu-btn" @click="sidebarOpen = !sidebarOpen" id="btn-menu">☰</button>
        <div class="model-badge">
          <span class="badge-dot"></span>
          Modelo: openai/gpt-oss-120b
        </div>
        <div class="header-actions">
          <button class="settings-btn" title="Configuración">⚙️</button>
        </div>
      </header>

      <!-- Chat Area -->
      <div class="chat-area" ref="chatArea">
        <!-- Welcome Screen -->
        <div v-if="currentMessages.length === 0 && !isStreaming" class="welcome">
          <h2>SabIA Asistente Virtual de Computacion de la UCE</h2>
          <p class="welcome-text">Un proyecto de la Carrera de Computación (FICA - UCE). Estoy aquí para resolver tus dudas sobre la normativa de titulación y los proyectos integradores de la UCE. ¡Pregúntame!</p>

          <div class="suggestion-cards">
            <div v-for="card in filteredSuggestionCards" :key="card.title"
                 class="suggestion-card"
                 @click="sendSuggestion(card.suggestion)">
              <div class="card-icon" :class="card.colorClass">{{ card.icon }}</div>
              <strong :style="{ color: card.color }">{{ card.title }}</strong>
              <p>{{ card.description }}</p>
            </div>
          </div>
        </div>

        <!-- Messages List -->
        <div v-if="currentMessages.length > 0 || isStreaming" class="chat-messages">
          <div v-for="(msg, idx) in currentMessages" :key="idx"
               class="message" :class="msg.role">
            <div v-if="msg.role === 'assistant'" class="bot-avatar">🤖</div>
            <div class="message-bubble">
              <div class="message-content" v-html="formatMessage(msg.content)"></div>
              <span class="message-time">{{ formatTime(msg.timestamp) }}</span>
            </div>
          </div>

          <!-- Streaming message -->
          <div v-if="isStreaming" class="message assistant">
            <div class="bot-avatar">🤖</div>
            <div class="message-bubble">
              <div v-if="streamingContent" class="message-content">
                <span v-html="formatMessage(streamingContent)"></span>
                <span class="streaming-cursor"></span>
              </div>
              <div v-else class="typing-indicator">
                <span class="typing-dot"></span>
                <span class="typing-dot"></span>
                <span class="typing-dot"></span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Input Area -->
      <div class="input-area">
        <p class="disclaimer">Los LLM pueden cometer errores. Verifica la información importante.</p>
        <div class="input-container">
          <textarea
              v-model="inputMessage"
              placeholder="Escribe tu consulta aquí..."
              @keydown.enter.exact.prevent="sendMessage"
              :disabled="isStreaming"
              rows="1"
              @input="autoResize"
              ref="inputRef"
              id="chat-input"
          ></textarea>
          <button class="send-btn"
                  @click="sendMessage"
                  :disabled="!inputMessage.trim() || isStreaming"
                  id="btn-send">
            ✈️ Enviar
          </button>
        </div>
      </div>
    </main>

    <!-- Modal "Acerca de" -->
    <div v-if="showAbout" class="modal-overlay" @click="showAbout = false">
      <div class="modal-content" @click.stop>
        <button class="modal-close" @click="showAbout = false">✕</button>
        <h2>Acerca del Sistema</h2>
        <p>Esta plataforma inteligente de asistencia normativa fue desarrollada para facilitar a los estudiantes la consulta ágil y precisa de documentos institucionales, como el <strong>Instructivo General de Titulación de Grado</strong>. El sistema permite realizar preguntas en lenguaje natural y obtener respuestas precisas basadas estrictamente en la normativa vigente de la universidad.</p>

        <h3>⚙️ Arquitectura y Tecnología</h3>
        <p>El proyecto implementa una arquitectura avanzada de <strong>Generación Aumentada por Recuperación (RAG)</strong>, diseñada para ofrecer un alto rendimiento y precisión:</p>
        <ul>
          <li><strong>Frontend:</strong> Interfaz de usuario dinámica y reactiva construida con <strong>Vue.js</strong>.</li>
          <li><strong>Motor de IA (LLM):</strong> Integración con la nube de <strong>Groq</strong> utilizando el modelo <code>openai/gpt-oss-120b</code> para el procesamiento y generación de respuestas.</li>
          <li><strong>Procesamiento de Texto:</strong> Vectorización de la documentación mediante el modelo <code>text-embedding-004</code>.</li>
          <li><strong>Bases de Datos:</strong>
            <ul>
              <li><strong>Qdrant:</strong> Motor de base de datos vectorial encargado de almacenar los documentos indexados y ejecutar las búsquedas semánticas.</li>
              <li><strong>PostgreSQL:</strong> Sistema relacional utilizado para persistir los identificadores y gestionar la visualización del historial de conversaciones en la interfaz.</li>
            </ul>
          </li>
          <li><strong>Infraestructura:</strong> Orquestación y despliegue local de los servicios de bases de datos mediante <strong>Docker Compose</strong>.</li>
        </ul>

        <h3>👨‍💻 Equipo de Desarrollo</h3>
        <p>Este sistema fue diseñado y construido con mucha dedicación como proyecto integrador para la materia de <strong>Taller 3</strong>, perteneciente a la <strong>Carrera de Ingeniería en Ciencias de la Computación</strong> de la Facultad de Ingeniería y Ciencias Aplicadas (FICA - UCE).</p>
        <p><strong>Integrantes:</strong></p>
        <ul>
          <li>Andres Cueva</li>
          <li>Alexis Hurtado</li>
          <li>Belén Paca</li>
        </ul>
      </div>
    </div>

    <!-- Modal "Modelo Actual" -->
    <div v-if="showModelInfo" class="modal-overlay" @click="showModelInfo = false">
      <div class="modal-content" @click.stop>
        <button class="modal-close" @click="showModelInfo = false">✕</button>
        <h2>🤖 Modelo LLM en Uso</h2>
        <p><strong>Modelo:</strong> <code>openai/gpt-oss-120b</code></p>
        <p>Este modelo de lenguaje de gran escala proporciona capacidades de comprensión de lenguaje natural avanzadas, asegurando que las consultas sobre normativa universitaria sean resueltas de manera clara, precisa y directamente basándose en el contexto institucional proporcionado mediante RAG.</p>
      </div>
    </div>

  </div>
</template>

<script>
import { ref, computed, onMounted, nextTick } from 'vue';

export default {
  name: 'App',
  setup() {
    // ══════════ STATE ══════════
    const conversations = ref([]);
    const activeConversationId = ref(null);
    const localMessages = ref({}); // { conversationId: [messages] }
    const inputMessage = ref('');
    const isStreaming = ref(false);
    const streamingContent = ref('');
    const sidebarOpen = ref(false);
    const chatArea = ref(null);
    const inputRef = ref(null);

    const showAbout = ref(false);
    const showModelInfo = ref(false);
    const isDarkMode = ref(true);

    // Ajustado según requerimientos del usuario:
    // - Abajo de hola usuario debe ir:
    //   1. Consulta normativa
    //   2. Resumen texto (que diga "Resumen la normativa")
    //   3. Obtener ideas (eliminando Generar código)
    const suggestionCards = [
      {
        icon: '📋', title: 'Consulta normativa',
        description: 'Obtén información clara sobre el instructivo de titulación.',
        color: '#14b8a6', colorClass: 'teal',
        suggestion: '¿Cuáles son los requisitos para titulación en la UCE?'
      },
      {
        icon: '📄', title: 'Resumen texto',
        description: 'Resumen la normativa universitaria de titulación.',
        color: '#3b82f6', colorClass: 'blue',
        suggestion: 'Resumen la normativa universitaria de titulación'
      },
      {
        icon: '💡', title: 'Obtener ideas',
        description: 'Explora opciones y alternativas de titulación.',
        color: '#f97316', colorClass: 'orange',
        suggestion: '¿Qué modalidades de titulación existen?'
      }
    ];

    // ══════════ COMPUTED ══════════
    const currentMessages = computed(() => {
      if (!activeConversationId.value) return [];
      return localMessages.value[activeConversationId.value] || [];
    });

    const filteredSuggestionCards = computed(() => suggestionCards);

    // ══════════ LIFECYCLE ══════════
    onMounted(async () => {
      await loadConversations();
      if (window.innerWidth > 768) {
        sidebarOpen.value = true;
      }
    });

    // ══════════ METHODS ══════════
    async function loadConversations() {
      try {
        const res = await fetch('/api/conversations');
        if (res.ok) {
          conversations.value = await res.json();
        }
      } catch (e) {
        console.error('Error cargando conversaciones:', e);
      }
    }

    function newConversation() {
      const id = crypto.randomUUID();
      activeConversationId.value = id;
      localMessages.value[id] = [];
      streamingContent.value = '';
      if (window.innerWidth <= 768) sidebarOpen.value = false;
      nextTick(() => inputRef.value?.focus());
    }

    async function selectConversation(id) {
      activeConversationId.value = id;
      streamingContent.value = '';

      if (!localMessages.value[id] || localMessages.value[id].length === 0) {
        try {
          const res = await fetch(`/api/conversations/${id}/messages`);
          if (res.ok) {
            localMessages.value[id] = await res.json();
          }
        } catch (e) {
          console.error('Error cargando mensajes:', e);
          localMessages.value[id] = [];
        }
      }

      if (window.innerWidth <= 768) sidebarOpen.value = false;
      await nextTick();
      scrollToBottom();
    }

    async function deleteConversation(id) {
      if (!confirm('¿Eliminar esta conversación?')) return;

      try {
        await fetch(`/api/conversations/${id}`, { method: 'DELETE' });
        conversations.value = conversations.value.filter(c => c.id !== id);
        delete localMessages.value[id];

        if (activeConversationId.value === id) {
          activeConversationId.value = null;
        }
      } catch (e) {
        console.error('Error eliminando conversación:', e);
      }
    }

    async function sendMessage() {
      const text = inputMessage.value.trim();
      if (!text || isStreaming.value) return;

      if (!activeConversationId.value) {
        newConversation();
      }

      const convId = activeConversationId.value;

      if (!localMessages.value[convId]) {
        localMessages.value[convId] = [];
      }

      const userMsg = {
        role: 'user',
        content: text,
        timestamp: new Date().toISOString()
      };
      localMessages.value[convId].push(userMsg);
      inputMessage.value = '';
      isStreaming.value = true;
      streamingContent.value = '';

      if (inputRef.value) inputRef.value.style.height = 'auto';

      await nextTick();
      scrollToBottom();

      try {
        const response = await fetch('/api/chat', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            message: text,
            conversationId: convId
          })
        });

        if (!response.ok) {
          throw new Error(`HTTP ${response.status}`);
        }

        const reader = response.body.getReader();
        const decoder = new TextDecoder();
        let buffer = '';
        let currentEvent = '';

        while (true) {
          const { done, value } = await reader.read();
          if (done) break;

          buffer += decoder.decode(value, { stream: true });
          const lines = buffer.split('\n');
          buffer = lines.pop() || '';

          for (const line of lines) {
            const trimmed = line.trim();
            if (trimmed === '') continue;

            if (trimmed.startsWith('event:')) {
              currentEvent = trimmed.slice(6).trim();
            } else if (trimmed.startsWith('data:')) {
              const data = trimmed.slice(5).trim();
              if (currentEvent === 'token') {
                try {
                  const binaryString = atob(data);
                  const bytes = new Uint8Array(binaryString.length);
                  for (let i = 0; i < binaryString.length; i++) {
                    bytes[i] = binaryString.charCodeAt(i);
                  }
                  const decodedText = new TextDecoder('utf-8').decode(bytes);
                  streamingContent.value += decodedText;
                  await nextTick();
                  scrollToBottom();
                } catch (decodeError) {
                  console.warn('Error decodificando token:', decodeError);
                }
              } else if (currentEvent === 'error') {
                console.error('Error del servidor:', data);
              }
            }
          }
        }

        if (streamingContent.value) {
          localMessages.value[convId].push({
            role: 'assistant',
            content: streamingContent.value,
            timestamp: new Date().toISOString()
          });
        }

      } catch (e) {
        console.error('Error enviando mensaje:', e);
        localMessages.value[convId].push({
          role: 'assistant',
          content: '❌ Error al comunicarse con el servidor. Intenta de nuevo.',
          timestamp: new Date().toISOString()
        });
      } finally {
        streamingContent.value = '';
        isStreaming.value = false;
        await loadConversations();
        await nextTick();
        scrollToBottom();
      }
    }

    function sendSuggestion(text) {
      inputMessage.value = text;
      sendMessage();
    }

    function scrollToBottom() {
      if (chatArea.value) {
        chatArea.value.scrollTop = chatArea.value.scrollHeight;
      }
    }

    function autoResize(event) {
      const el = event.target;
      el.style.height = 'auto';
      el.style.height = Math.min(el.scrollHeight, 120) + 'px';
    }

    function toggleTheme() {
      isDarkMode.value = !isDarkMode.value;
      if (isDarkMode.value) {
        document.documentElement.classList.remove('light-theme');
      } else {
        document.documentElement.classList.add('light-theme');
      }
    }

    // ══════════ FORMATTING ══════════
    function formatDate(dateStr) {
      if (!dateStr) return '';
      try {
        const date = new Date(dateStr);
        const now = new Date();
        const diffMs = now - date;
        const diffDays = Math.floor(diffMs / 86400000);

        if (diffDays === 0) {
          return date.toLocaleTimeString('es', { hour: '2-digit', minute: '2-digit' });
        } else if (diffDays === 1) {
          return 'Ayer';
        } else if (diffDays < 7) {
          return `${diffDays} días`;
        } else {
          return date.toLocaleDateString('es', { day: 'numeric', month: 'short' });
        }
      } catch {
        return '';
      }
    }

    function formatTime(dateStr) {
      if (!dateStr) return '';
      try {
        return new Date(dateStr).toLocaleTimeString('es', { hour: '2-digit', minute: '2-digit' });
      } catch {
        return '';
      }
    }

    function formatMessage(content) {
      if (!content) return '';

      let html = content
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;');

      html = html.replace(/^### (.+)$/gm, '<strong style="font-size:14px;color:#14b8a6;">$1</strong>');
      html = html.replace(/^## (.+)$/gm, '<strong style="font-size:15px;color:#14b8a6;">$1</strong>');
      html = html.replace(/^# (.+)$/gm, '<strong style="font-size:16px;color:#14b8a6;">$1</strong>');

      html = html.replace(/\*\*\*(.*?)\*\*\*/g, '<strong><em>$1</em></strong>');
      html = html.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
      html = html.replace(/\*(.*?)\*/g, '<em>$1</em>');

      html = html.replace(/`(.*?)`/g, '<code>$1</code>');

      html = html.replace(/^[\-\*] (.+)$/gm, '<li>$1</li>');
      html = html.replace(/^\d+\.\s(.+)$/gm, '<li>$1</li>');
      html = html.replace(/((?:<li>[\s\S]*?<\/li>\s*)+)/g, '<ul>$1</ul>');
      html = html.replace(/\n/g, '<br>');
      html = html.replace(/<br><ul>/g, '<ul>');
      html = html.replace(/<\/ul><br>/g, '</ul>');
      html = html.replace(/<br><li>/g, '<li>');

      return html;
    }

    return {
      conversations, activeConversationId, currentMessages,
      inputMessage, isStreaming, streamingContent,
      sidebarOpen, chatArea, inputRef, filteredSuggestionCards,
      showAbout, showModelInfo, isDarkMode,
      newConversation, selectConversation, deleteConversation,
      sendMessage, sendSuggestion, autoResize, toggleTheme,
      formatDate, formatTime, formatMessage
    };
  }
};
</script>

<style scoped>
/* ═══════════════════════════════════════════════════
   DESIGN SYSTEM - Local Styles for the App Layout
   ═══════════════════════════════════════════════════ */
.app-layout {
  display: flex;
  height: 100vh;
  width: 100vw;
  overflow: hidden;
  position: relative;
  background: var(--bg-main);
  color: var(--text-primary);
}

/* ═══════════════════════════════════════════════════
   SIDEBAR
   ═══════════════════════════════════════════════════ */
.sidebar {
  width: var(--sidebar-width);
  min-width: var(--sidebar-width);
  background: var(--bg-sidebar);
  display: flex;
  flex-direction: column;
  border-right: 1px solid var(--border-subtle);
  transition: transform var(--transition-slow);
  z-index: 30;
}

.sidebar-header {
  padding: 20px 16px 12px;
  border-bottom: 1px solid var(--border-subtle);
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-icon {
  width: 42px;
  height: 42px;
  background: linear-gradient(135deg, var(--accent-teal), var(--accent-blue));
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  flex-shrink: 0;
}

.logo h1 {
  font-size: 18px;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--text-primary);
}

.logo p {
  font-size: 12px;
  color: var(--text-secondary);
  margin-top: 1px;
}

.new-chat-btn {
  margin: 16px;
  padding: 12px 16px;
  background: linear-gradient(135deg, #3b82f6, #ec4899);
  color: white;
  border-radius: var(--radius-md);
  font-weight: 600;
  font-size: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: all var(--transition-fast);
  box-shadow: 0 2px 12px rgba(236, 72, 153, 0.3);
}

.new-chat-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 20px rgba(236, 72, 153, 0.4);
}

.new-chat-btn:active {
  transform: translateY(0);
}

.conversations-section {
  flex: 1;
  overflow-y: auto;
  padding: 8px;
}

.conversations-section h3 {
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text-muted);
  padding: 8px 12px 6px;
}

.conversation-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: all var(--transition-fast);
  margin-bottom: 2px;
  position: relative;
}

.conversation-item:hover {
  background: var(--bg-sidebar-hover);
}

.conversation-item.active {
  background: var(--bg-sidebar-active);
}

.conv-icon {
  font-size: 16px;
  flex-shrink: 0;
  opacity: 0.7;
}

.conv-info {
  flex: 1;
  min-width: 0;
}

.conv-title {
  display: block;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-primary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.conv-date {
  display: block;
  font-size: 11px;
  color: var(--text-muted);
  margin-top: 1px;
}

.delete-btn {
  opacity: 0;
  padding: 4px;
  border-radius: 4px;
  font-size: 14px;
  transition: all var(--transition-fast);
  flex-shrink: 0;
}

.conversation-item:hover .delete-btn {
  opacity: 0.6;
}

.delete-btn:hover {
  opacity: 1 !important;
  background: rgba(239, 68, 68, 0.2);
  color: var(--accent-red);
}

.sidebar-footer {
  border-top: 1px solid var(--border-subtle);
  padding: 12px;
}

.config-section h3 {
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.config-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 10px;
  border-radius: var(--radius-sm);
  transition: background var(--transition-fast);
}

.config-item:hover {
  background: var(--bg-sidebar-hover);
}

.config-item .ci-icon {
  width: 32px;
  height: 32px;
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  flex-shrink: 0;
  background: rgba(255,255,255,0.06);
}

.config-item strong {
  display: block;
  font-size: 13px;
  font-weight: 500;
}

.config-item span {
  display: block;
  font-size: 11px;
  color: var(--text-secondary);
}

.user-section {
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px solid var(--border-subtle);
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 10px;
  border-radius: var(--radius-sm);
}

.user-avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent-purple), var(--accent-blue));
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 14px;
  color: white;
  flex-shrink: 0;
}

.user-section strong {
  display: block;
  font-size: 13px;
  font-weight: 500;
}

.user-section span {
  display: block;
  font-size: 11px;
  color: var(--text-secondary);
}

/* ═══════════════════════════════════════════════════
   MAIN CONTENT
   ═══════════════════════════════════════════════════ */
.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
  background: var(--bg-main);
  height: 100%;
}

/* Header */
.main-header {
  height: var(--header-height);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  border-bottom: 1px solid var(--border-subtle);
  flex-shrink: 0;
}

.menu-btn {
  display: none;
  width: 40px;
  height: 40px;
  border-radius: var(--radius-sm);
  align-items: center;
  justify-content: center;
  font-size: 20px;
  transition: background var(--transition-fast);
}

.menu-btn:hover {
  background: var(--bg-card-hover);
}

.model-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background: rgba(16, 185, 129, 0.12);
  border: 1px solid rgba(16, 185, 129, 0.25);
  border-radius: 999px;
  font-size: 13px;
  font-weight: 500;
  color: var(--accent-emerald);
}

.model-badge .badge-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--accent-emerald);
  animation: pulse-dot 2s ease-in-out infinite;
}

@keyframes pulse-dot {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

.settings-btn {
  width: 40px;
  height: 40px;
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  color: var(--text-secondary);
  transition: all var(--transition-fast);
}

.settings-btn:hover {
  background: var(--bg-card-hover);
  color: var(--text-primary);
}

/* ═══════════════════════════════════════════════════
   CHAT AREA
   ═══════════════════════════════════════════════════ */
.chat-area {
  flex: 1;
  overflow-y: auto;
  padding: 24px 20px;
  display: flex;
  flex-direction: column;
}

.chat-messages {
  max-width: 800px;
  width: 100%;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

/* Welcome Screen */
.welcome {
  max-width: 800px;
  width: 100%;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  flex: 1;
  padding: 40px 20px;
}

.welcome h2 {
  font-size: 28px;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 12px;
  background: linear-gradient(to right, #3b82f6, #8b5cf6, #ec4899);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-align: center;
  line-height: 1.2;
}

.welcome-text {
  font-size: 16px;
  color: var(--text-secondary);
  margin-bottom: 36px;
  text-align: center;
  max-width: 600px;
  line-height: 1.5;
}

.suggestion-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  width: 100%;
}

.suggestion-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-md);
  padding: 20px 16px;
  cursor: pointer;
  transition: all var(--transition-normal);
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.suggestion-card:hover {
  background: var(--bg-card-hover);
  border-color: rgba(255,255,255,0.15);
  transform: translateY(-2px);
  box-shadow: var(--shadow-card);
}

.card-icon {
  width: 40px;
  height: 40px;
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
}

.card-icon.teal { background: rgba(20, 184, 166, 0.15); }
.card-icon.blue { background: rgba(59, 130, 246, 0.15); }
.card-icon.orange { background: rgba(249, 115, 22, 0.15); }

.suggestion-card strong {
  font-size: 14px;
  font-weight: 600;
}

.suggestion-card p {
  font-size: 12px;
  color: var(--text-secondary);
  line-height: 1.5;
}

/* ═══════════════════════════════════════════════════
   MESSAGES
   ═══════════════════════════════════════════════════ */
.message {
  display: flex;
  gap: 12px;
  animation: msg-in 0.3s ease-out;
  margin-bottom: 12px;
}

@keyframes msg-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

.message.user {
  justify-content: flex-end;
}

.message.assistant {
  justify-content: flex-start;
}

.bot-avatar {
  width: 36px;
  height: 36px;
  border-radius: var(--radius-sm);
  background: linear-gradient(135deg, var(--accent-teal), var(--accent-blue));
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  flex-shrink: 0;
  margin-top: 4px;
}

.message-bubble {
  max-width: 75%;
  min-width: 60px;
}

.message.user .message-bubble {
  background: linear-gradient(135deg, #2a2d4a, #1e2040);
  border: 1px solid rgba(165, 180, 252, 0.15);
  border-radius: var(--radius-lg) var(--radius-lg) 4px var(--radius-lg);
  padding: 14px 18px;
}

.message.assistant .message-bubble {
  background: var(--bg-surface);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-lg) var(--radius-lg) var(--radius-lg) 4px;
  padding: 14px 18px;
}

.message-content {
  font-size: 14px;
  line-height: 1.7;
  word-wrap: break-word;
  white-space: pre-wrap;
}

.message-content :deep(strong) { color: var(--accent-teal); font-weight: 600; }
.message-content :deep(em) { color: var(--text-accent); }
.message-content :deep(code) {
  background: rgba(255,255,255,0.08);
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 13px;
  font-family: 'Fira Code', 'Cascadia Code', monospace;
}
.message-content :deep(ul), .message-content :deep(ol) {
  margin: 8px 0;
  padding-left: 20px;
}
.message-content :deep(li) {
  margin: 4px 0;
  list-style-type: disc;
}

.message-time {
  display: block;
  font-size: 11px;
  color: var(--text-muted);
  margin-top: 6px;
  text-align: right;
}

.message.user .message-time {
  text-align: right;
}

.message.assistant .message-time {
  text-align: left;
}

/* Typing indicator */
.typing-indicator {
  display: flex;
  gap: 5px;
  padding: 4px 0;
}

.typing-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--text-secondary);
  animation: typing-bounce 1.4s infinite ease-in-out;
}

.typing-dot:nth-child(2) { animation-delay: 0.16s; }
.typing-dot:nth-child(3) { animation-delay: 0.32s; }

@keyframes typing-bounce {
  0%, 80%, 100% { opacity: 0.3; transform: scale(0.8); }
  40% { opacity: 1; transform: scale(1.1); }
}

/* Streaming cursor */
.streaming-cursor {
  display: inline-block;
  width: 2px;
  height: 16px;
  background: var(--accent-teal);
  margin-left: 2px;
  animation: blink-cursor 0.8s step-end infinite;
  vertical-align: text-bottom;
}

@keyframes blink-cursor {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}

/* Empty state */
.empty-conversations {
  text-align: center;
  padding: 20px;
  color: var(--text-muted);
  font-size: 13px;
}

/* ═══════════════════════════════════════════════════
   INPUT AREA
   ═══════════════════════════════════════════════════ */
.input-area {
  padding: 0 20px 20px;
  flex-shrink: 0;
}

.input-container {
  max-width: 800px;
  margin: 0 auto;
  display: flex;
  align-items: flex-end;
  gap: 12px;
  background: var(--bg-input);
  border: 1px solid var(--border-input);
  border-radius: var(--radius-lg);
  padding: 8px 8px 8px 18px;
  transition: all var(--transition-fast);
}

.input-container:focus-within {
  border-color: rgba(165, 180, 252, 0.3);
  background: var(--bg-input-focus);
  box-shadow: 0 0 0 3px rgba(165, 180, 252, 0.08);
}

.input-container textarea {
  flex: 1;
  background: transparent;
  border: none;
  outline: none;
  color: var(--text-primary);
  font-size: 14px;
  line-height: 1.5;
  max-height: 120px;
  min-height: 24px;
  padding: 6px 0;
}

.input-container textarea::placeholder {
  color: var(--text-muted);
}

.send-btn {
  padding: 10px 20px;
  background: linear-gradient(135deg, #3b82f6, #ec4899);
  color: white;
  border-radius: var(--radius-md);
  font-weight: 600;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 6px;
  transition: all var(--transition-fast);
  white-space: nowrap;
  flex-shrink: 0;
}

.send-btn:hover:not(:disabled) {
  transform: translateY(-1px);
  box-shadow: 0 4px 16px rgba(59, 130, 246, 0.35);
}

.send-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.disclaimer {
  max-width: 800px;
  margin: 0 auto 10px;
  text-align: center;
  font-size: 11px;
  color: var(--text-muted);
}

/* ═══════════════════════════════════════════════════
   MOBILE OVERLAY
   ═══════════════════════════════════════════════════ */
.sidebar-overlay {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.5);
  backdrop-filter: blur(4px);
  z-index: 25;
  animation: fade-in 0.2s ease-out;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* ═══════════════════════════════════════════════════
   RESPONSIVE
   ═══════════════════════════════════════════════════ */
@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    top: 0;
    bottom: 0;
    left: 0;
    transform: translateX(-100%);
    box-shadow: var(--shadow-dropdown);
  }
  .sidebar.open {
    transform: translateX(0);
  }
  .sidebar-overlay.show {
    display: block;
  }
  .menu-btn {
    display: flex;
  }
  .suggestion-cards {
    grid-template-columns: 1fr;
  }
  .welcome h2 {
    font-size: 24px;
  }
  .message-bubble {
    max-width: 85%;
  }
}

/* Modals */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(4px);
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  animation: fade-in 0.2s ease-out;
}

.modal-content {
  background: var(--bg-surface);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-lg);
  padding: 32px;
  max-width: 600px;
  width: 100%;
  max-height: 85vh;
  overflow-y: auto;
  position: relative;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
  color: var(--text-primary);
}

.modal-close {
  position: absolute;
  top: 16px;
  right: 16px;
  background: transparent;
  border: none;
  font-size: 20px;
  color: var(--text-secondary);
  cursor: pointer;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.2s;
}

.modal-close:hover {
  background: var(--bg-card-hover);
  color: var(--text-primary);
}

.modal-content h2 {
  margin-top: 0;
  margin-bottom: 16px;
  font-size: 24px;
  color: var(--text-primary);
}

.modal-content h3 {
  margin-top: 24px;
  margin-bottom: 12px;
  font-size: 18px;
  color: var(--text-primary);
}

.modal-content p, .modal-content li {
  color: var(--text-secondary);
  line-height: 1.6;
  font-size: 14px;
  margin-bottom: 8px;
}

.modal-content ul {
  padding-left: 20px;
  margin-bottom: 16px;
}

</style>
