<template>
  <div class="app">

    <div class="header">
      <h1>Minhas Tarefas</h1>
      <p class="resumo">
        {{ concluidas }} de {{ tarefas.length }} concluída{{ concluidas !== 1 ? 's' : '' }}
      </p>
    </div>

    <div class="progresso-barra" v-if="tarefas.length > 0">
      <div class="progresso-fill" :style="{ width: percentual + '%' }" />
    </div>

    <form class="nova-tarefa" @submit.prevent="adicionarTarefa">
      <input
        v-model="novaTarefa"
        placeholder="Adicionar nova tarefa..."
        maxlength="80"
        autocomplete="off"
      />
      <select v-model="prioridade">
        <option value="baixa">Baixa</option>
        <option value="media">Média</option>
        <option value="alta">Alta</option>
      </select>
      <button type="submit" :disabled="!novaTarefa.trim()">
        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
          <line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/>
        </svg>
      </button>
    </form>

    <div class="filtros">
      <button
        v-for="f in filtros"
        :key="f.valor"
        class="filtro"
        :class="{ ativo: filtroAtivo === f.valor }"
        @click="filtroAtivo = f.valor"
      >
        {{ f.label }}
        <span class="badge">{{ contarFiltro(f.valor) }}</span>
      </button>
    </div>

    <transition-group name="lista" tag="div" class="lista">
      <ItemTarefa
        v-for="tarefa in tarefasFiltradas"
        :key="tarefa.id"
        :tarefa="tarefa"
        @toggle="toggleTarefa"
        @remover="removerTarefa"
      />
    </transition-group>

    <div v-if="tarefasFiltradas.length === 0" class="vazio">
      <span>{{ mensagemVazio }}</span>
    </div>

    <button
      v-if="concluidas > 0"
      class="btn-limpar"
      @click="limparConcluidas"
    >
      Limpar concluídas ({{ concluidas }})
    </button>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import ItemTarefa from './ItemTarefa.vue'

const novaTarefa = ref('')
const prioridade = ref('media')
const filtroAtivo = ref('todas')
const tarefas = ref([
  { id: 1, texto: 'Estudar Vue.js', prioridade: 'alta', concluida: false },
  { id: 2, texto: 'Fazer atividade de Fullstack', prioridade: 'alta', concluida: true },
  { id: 3, texto: 'Revisar Git e controle de versões', prioridade: 'media', concluida: true },
])

const filtros = [
  { valor: 'todas', label: 'Todas' },
  { valor: 'pendentes', label: 'Pendentes' },
  { valor: 'concluidas', label: 'Concluídas' },
]

const concluidas = computed(() => tarefas.value.filter(t => t.concluida).length)
const percentual = computed(() => tarefas.value.length === 0 ? 0 : Math.round((concluidas.value / tarefas.value.length) * 100))

const tarefasFiltradas = computed(() => {
  if (filtroAtivo.value === 'pendentes') return tarefas.value.filter(t => !t.concluida)
  if (filtroAtivo.value === 'concluidas') return tarefas.value.filter(t => t.concluida)
  return tarefas.value
})

const mensagemVazio = computed(() => {
  if (filtroAtivo.value === 'pendentes') return 'Nenhuma tarefa pendente 🎉'
  if (filtroAtivo.value === 'concluidas') return 'Nenhuma tarefa concluída ainda'
  return 'Nenhuma tarefa. Adicione uma acima!'
})

function contarFiltro(valor) {
  if (valor === 'pendentes') return tarefas.value.filter(t => !t.concluida).length
  if (valor === 'concluidas') return concluidas.value
  return tarefas.value.length
}

function adicionarTarefa() {
  if (!novaTarefa.value.trim()) return
  tarefas.value.unshift({
    id: Date.now(),
    texto: novaTarefa.value.trim(),
    prioridade: prioridade.value,
    concluida: false
  })
  novaTarefa.value = ''
}

function toggleTarefa(id) {
  const t = tarefas.value.find(t => t.id === id)
  if (t) t.concluida = !t.concluida
}

function removerTarefa(id) {
  tarefas.value = tarefas.value.filter(t => t.id !== id)
}

function limparConcluidas() {
  tarefas.value = tarefas.value.filter(t => !t.concluida)
}
</script>

<style scoped>
.app {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 32px 28px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
}

.header h1 {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 4px;
}

.resumo {
  font-size: 0.85rem;
  color: var(--text-sub);
}

.progresso-barra {
  height: 4px;
  background: var(--surface-2);
  border-radius: 99px;
  overflow: hidden;
}

.progresso-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--accent), var(--success));
  border-radius: 99px;
  transition: width 0.4s ease;
}

.nova-tarefa {
  display: flex;
  gap: 8px;
}

.nova-tarefa input {
  flex: 1;
  padding: 10px 14px;
  background: var(--surface-2);
  border: 1.5px solid var(--border);
  border-radius: var(--radius-sm);
  color: var(--text);
  font-family: inherit;
  font-size: 0.9rem;
  outline: none;
  transition: border-color 0.2s;
}

.nova-tarefa input:focus {
  border-color: var(--accent);
}

.nova-tarefa input::placeholder {
  color: var(--text-sub);
}

.nova-tarefa select {
  padding: 10px 10px;
  background: var(--surface-2);
  border: 1.5px solid var(--border);
  border-radius: var(--radius-sm);
  color: var(--text-sub);
  font-family: inherit;
  font-size: 0.82rem;
  outline: none;
  cursor: pointer;
}

.nova-tarefa button {
  width: 40px;
  height: 40px;
  background: var(--accent);
  border: none;
  border-radius: var(--radius-sm);
  color: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: opacity 0.2s;
}

.nova-tarefa button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.nova-tarefa button:hover:not(:disabled) {
  opacity: 0.85;
}

.filtros {
  display: flex;
  gap: 6px;
}

.filtro {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  background: none;
  border: 1.5px solid var(--border);
  border-radius: 99px;
  color: var(--text-sub);
  font-family: inherit;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.2s;
}

.filtro:hover {
  border-color: var(--accent);
  color: var(--text);
}

.filtro.ativo {
  background: var(--accent-light);
  border-color: var(--accent);
  color: var(--accent);
}

.badge {
  background: var(--surface-2);
  border-radius: 99px;
  padding: 1px 6px;
  font-size: 0.72rem;
  font-weight: 600;
}

.lista {
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-height: 40px;
}

.vazio {
  text-align: center;
  padding: 24px;
  color: var(--text-sub);
  font-size: 0.88rem;
}

.btn-limpar {
  background: none;
  border: 1.5px solid var(--border);
  border-radius: var(--radius-sm);
  color: var(--text-sub);
  font-family: inherit;
  font-size: 0.82rem;
  padding: 8px 14px;
  cursor: pointer;
  transition: all 0.2s;
  align-self: flex-start;
}

.btn-limpar:hover {
  border-color: var(--error);
  color: var(--error);
}

.lista-enter-active,
.lista-leave-active {
  transition: all 0.25s ease;
}

.lista-enter-from {
  opacity: 0;
  transform: translateY(-8px);
}

.lista-leave-to {
  opacity: 0;
  transform: translateX(20px);
}

@media (max-width: 480px) {
  .app { padding: 24px 16px; }

  .nova-tarefa select {
    display: none;
  }
}
</style>
