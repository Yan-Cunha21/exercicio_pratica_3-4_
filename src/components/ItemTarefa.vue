<template>
  <div class="item" :class="{ concluida: tarefa.concluida }">
    <button class="check" @click="$emit('toggle', tarefa.id)" :aria-label="tarefa.concluida ? 'Desmarcar' : 'Concluir'">
      <svg v-if="tarefa.concluida" xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
        <polyline points="20 6 9 17 4 12"/>
      </svg>
    </button>

    <span class="texto">{{ tarefa.texto }}</span>

    <span class="tag" :class="tarefa.prioridade">{{ tarefa.prioridade }}</span>

    <button class="remover" @click="$emit('remover', tarefa.id)" aria-label="Remover tarefa">
      <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
      </svg>
    </button>
  </div>
</template>

<script setup>
defineProps({ tarefa: Object })
defineEmits(['toggle', 'remover'])
</script>

<style scoped>
.item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  transition: opacity 0.2s, border-color 0.2s;
}

.item.concluida {
  opacity: 0.5;
}

.item.concluida .texto {
  text-decoration: line-through;
  color: var(--text-sub);
}

.check {
  width: 22px;
  height: 22px;
  flex-shrink: 0;
  border-radius: 50%;
  border: 2px solid var(--border);
  background: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  color: white;
}

.item.concluida .check {
  background: var(--success);
  border-color: var(--success);
}

.check:hover {
  border-color: var(--accent);
}

.texto {
  flex: 1;
  font-size: 0.92rem;
  line-height: 1.4;
}

.tag {
  font-size: 0.7rem;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 99px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  flex-shrink: 0;
}

.tag.alta { background: rgba(248, 113, 113, 0.15); color: #f87171; }
.tag.media { background: rgba(251, 191, 36, 0.15); color: #fbbf24; }
.tag.baixa { background: rgba(74, 222, 128, 0.15); color: #4ade80; }

.remover {
  background: none;
  border: none;
  color: var(--text-sub);
  cursor: pointer;
  display: flex;
  align-items: center;
  padding: 4px;
  border-radius: 4px;
  transition: color 0.2s;
  flex-shrink: 0;
}

.remover:hover { color: var(--error); }
</style>
