<template>
  <div class="container">
    <h1>Catálogo de Equipamentos</h1>

    <!-- Formulário -->
    <div class="input-row">
      <input v-model="newEquipamento.nome" placeholder="Nome" required />
      <input v-model="newEquipamento.categoria" placeholder="Categoria" required />
      <input v-model="newEquipamento.patrimonio" placeholder="Patrimônio" required />
      <select v-model="newEquipamento.status" required>
        <option value="disponível">Disponível</option>
        <option value="emprestado">Emprestado</option>
      </select>
      <button @click="editingId === null ? addEquipamento() : saveEdit()">
        {{ editingId === null ? 'Adicionar' : 'Salvar' }}
      </button>
    </div>

    <!-- Filtros -->
    <div class="input-row">
      <input v-model="filtroCategoria" placeholder="Filtrar por categoria" />
      <select v-model="filtroStatus">
        <option value="">Todos</option>
        <option value="disponível">Disponível</option>
        <option value="emprestado">Emprestado</option>
      </select>
    </div>

    <!-- Lista de equipamentos -->
    <p v-if="equipamentos.length === 0">Nenhum equipamento cadastrado.</p>
    <ul v-else class="list">
      <li v-for="e in equipamentosFiltrados" :key="e.id" class="item">
        <span :class="e.status">
          {{ e.id }} - {{ e.nome }} - {{ e.categoria }} - {{ e.patrimonio }} - {{ e.status }}
        </span>
        <button class="small" @click="editEquipamento(e)">Editar</button>
        <button class="small danger" @click="removeEquipamento(e)">Remover</button>
      </li>
    </ul>

    <!-- Contadores -->
    <div class="summary">
      Total: {{ total }} | Disponíveis: {{ totalDisponiveis }} | Emprestados: {{ totalEmprestados }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// Lista de equipamentos
const equipamentos = ref([])

// Formulário
const newEquipamento = ref({
  id: '',
  nome: '',
  categoria: '',
  patrimonio: '',
  status: ''
})

// ID para edição
const editingId = ref(null)
let nextId = 1

// Filtros
const filtroCategoria = ref('')
const filtroStatus = ref('')

// Persistência
const save = () => localStorage.setItem('equipamentos', JSON.stringify(equipamentos.value))
const load = () => {
  const raw = localStorage.getItem('equipamentos')
  if (raw) {
    try {
      const arr = JSON.parse(raw)
      equipamentos.value = Array.isArray(arr) ? arr : []
      const maxId = equipamentos.value.reduce((m, e) => Math.max(m, e.id || 0), 0)
      nextId = maxId + 1
    } catch { equipamentos.value = [] }
  }
}
onMounted(load)

// CRUD
const addEquipamento = () => {
  const { nome, categoria, patrimonio, status } = newEquipamento.value
  if (!nome || !categoria || !patrimonio || !status) return

  equipamentos.value.push({
    ...newEquipamento.value,
    id: nextId++
  })

  newEquipamento.value = { id: '', nome: '', categoria: '', patrimonio: '', status: '' }
  save()
}

const editEquipamento = (e) => {
  editingId.value = e.id
  newEquipamento.value = { ...e }
}

const saveEdit = () => {
  const index = equipamentos.value.findIndex(e => e.id === editingId.value)
  if (index !== -1) {
    equipamentos.value[index] = { ...newEquipamento.value, id: editingId.value }
    editingId.value = null
    newEquipamento.value = { id: '', nome: '', categoria: '', patrimonio: '', status: '' }
    save()
  }
}

const removeEquipamento = (e) => {
  if (window.confirm('Deseja realmente remover este equipamento?')) {
    equipamentos.value = equipamentos.value.filter(eq => eq.id !== e.id)
    save()
  }
}

// Computeds
const total = computed(() => equipamentos.value.length)
const totalDisponiveis = computed(() => equipamentos.value.filter(e => e.status === 'disponível').length)
const totalEmprestados = computed(() => equipamentos.value.filter(e => e.status === 'emprestado').length)

const equipamentosFiltrados = computed(() => {
  return equipamentos.value.filter(e =>
    (filtroCategoria.value === '' || e.categoria.toLowerCase().includes(filtroCategoria.value.toLowerCase())) &&
    (filtroStatus.value === '' || e.status === filtroStatus.value)
  )
})
</script>

<style scoped>
.container { max-width: 700px; margin: 0 auto; padding: 16px; }
.input-row { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
input, select, button { padding: 6px; }
.small { font-size: 0.85rem; }
.danger { background-color: #f44336; color: white; border: none; }
.list { list-style: none; padding: 0; }
.item { display: flex; align-items: center; gap: 8px; margin-bottom: 6px; }
.disponível { color: green; font-weight: bold; }
.emprestado { color: red; font-weight: bold; }
.summary { 
  margin-top: 16px; 
  font-weight: 600; 
  background: #f5f5f5; 
  padding: 10px 14px; 
  border-radius: 6px; 
  text-align: right; 
  color: #333; 
  box-shadow: 0 1px 3px rgba(0,0,0,0.04);
}
</style>
