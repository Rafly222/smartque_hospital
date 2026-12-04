<script setup>
import { ref, reactive, computed, onMounted, watch } from 'vue'

// --- 1. DATA STATE REAKTIF (Vue 3 Composition API) ---
const clinics = ['Semua Poli', 'Poli Kulit & Estetika', 'Poli Umum', 'Poli Gigi', 'Poli Anak']
const selectedClinic = ref('Semua Poli')
const searchQuery = ref('')
const isModalOpen = ref(false)
const activeAnnouncement = ref('')

// Default Dummy Data Antrean
const defaultData = [
  { id: 1, ticket: 'A-001', name: 'Siti Rahmawati', clinic: 'Poli Kulit & Estetika', priority: 'Reguler', status: 'consulting', time: '08:30', room: 'Ruang 1 (dr. Amanda)' },
  { id: 2, ticket: 'B-002', name: 'Ahmad Fauzi', clinic: 'Poli Umum', priority: 'Prioritas (Lansia)', status: 'waiting', time: '08:45', room: 'Ruang 2 (dr. Budi)' },
  { id: 3, ticket: 'A-003', name: 'Dewi Lestari', clinic: 'Poli Kulit & Estetika', priority: 'Reguler', status: 'waiting', time: '09:00', room: 'Ruang 1 (dr. Amanda)' },
  { id: 4, ticket: 'C-001', name: 'Rayyan Pratama', clinic: 'Poli Anak', priority: 'Reguler', status: 'done', time: '08:15', room: 'Ruang 3 (dr. Citra)' }
]

const queues = ref([])

// Form Pasien Baru
const form = reactive({
  name: '',
  clinic: 'Poli Kulit & Estetika',
  priority: 'Reguler',
  phone: ''
})

// --- 2. LIFECYCLE & PERSISTENSI (LocalStorage) ---
onMounted(() => {
  const saved = localStorage.getItem('smart_queue_data')
  if (saved) {
    try {
      queues.value = JSON.parse(saved)
    } catch {
      queues.value = defaultData
    }
  } else {
    queues.value = defaultData
  }
})

watch(queues, (newVal) => {
  localStorage.setItem('smart_queue_data', JSON.stringify(newVal))
}, { deep: true })

// --- 3. COMPUTED PROPERTIES (Filter & Statistik Otomatis) ---
const filteredQueues = computed(() => {
  return queues.value.filter(item => {
    const matchClinic = selectedClinic.value === 'Semua Poli' || item.clinic === selectedClinic.value
    const matchSearch = item.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
                        item.ticket.toLowerCase().includes(searchQuery.value.toLowerCase())
    return matchClinic && matchSearch
  })
})

const waitingList = computed(() => filteredQueues.value.filter(q => q.status === 'waiting' || q.status === 'calling'))
const consultingList = computed(() => filteredQueues.value.filter(q => q.status === 'consulting'))
const doneList = computed(() => filteredQueues.value.filter(q => q.status === 'done'))

const stats = computed(() => ({
  total: queues.value.length,
  waiting: queues.value.filter(q => q.status === 'waiting' || q.status === 'calling').length,
  consulting: queues.value.filter(q => q.status === 'consulting').length,
  done: queues.value.filter(q => q.status === 'done').length
}))

// --- 4. METHODS / ACTIONS ---
function generateTicketNumber(clinicName) {
  const prefix = clinicName.includes('Kulit') ? 'A' :
                 clinicName.includes('Umum') ? 'B' :
                 clinicName.includes('Gigi') ? 'G' : 'C'
  const count = queues.value.filter(q => q.ticket.startsWith(prefix)).length + 1
  return `${prefix}-${String(count).padStart(3, '0')}`
}

function handleAddPatient() {
  if (!form.name.trim()) return

  const now = new Date()
  const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`
  const ticket = generateTicketNumber(form.clinic)
  const room = form.clinic.includes('Kulit') ? 'Ruang 1 (dr. Amanda)' :
               form.clinic.includes('Umum') ? 'Ruang 2 (dr. Budi)' :
               form.clinic.includes('Gigi') ? 'Ruang Gigi' : 'Ruang 3 (dr. Citra)'

  queues.value.push({
    id: Date.now(),
    ticket,
    name: form.name.trim(),
    clinic: form.clinic,
    priority: form.priority,
    status: 'waiting',
    time: timeStr,
    room
  })

  // Reset form & tutup modal
  form.name = ''
  form.phone = ''
  form.priority = 'Reguler'
  isModalOpen.value = false
}

// Fitur Suara Panggilan Real-Time (Text-to-Speech API)
function callPatient(item) {
  item.status = 'calling'
  const textAnnouncement = `Nomor antrean, ${item.ticket}. Atas nama ${item.name}. Silakan menuju ${item.room}`
  activeAnnouncement.value = `${item.ticket} - ${item.name} (${item.room})`

  if ('speechSynthesis' in window) {
    window.speechSynthesis.cancel() // Batalkan suara sebelumnya
    const utterance = new SpeechSynthesisUtterance(textAnnouncement)
    utterance.lang = 'id-ID'
    utterance.rate = 0.95
    window.speechSynthesis.speak(utterance)
  }

  setTimeout(() => {
    if (activeAnnouncement.value.includes(item.ticket)) {
      activeAnnouncement.value = ''
    }
  }, 8000)
}

function startConsultation(item) {
  item.status = 'consulting'
}

function finishConsultation(item) {
  item.status = 'done'
}

function deletePatient(id) {
  queues.value = queues.value.filter(q => q.id !== id)
}

function resetDemo() {
  queues.value = [...defaultData]
}
</script>

<template>
  <div class="min-h-screen bg-slate-50 flex flex-col">
    <!-- Top Navbar -->
    <header class="bg-indigo-700 text-white shadow-md">
      <div class="max-w-7xl mx-auto px-4 py-4 flex flex-col md:flex-row justify-between items-center gap-4">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-white/10 flex items-center justify-center text-xl">
            <i class="fa-solid fa-hospital-user text-indigo-200"></i>
          </div>
          <div>
            <h1 class="text-xl font-bold tracking-tight text-white">SmartQueue Clinic</h1>
            <p class="text-xs text-indigo-100 font-medium">Sistem Antrean & Manajemen Pasien Real-Time (Vue 3 Showcase)</p>
          </div>
        </div>

        <div class="flex items-center gap-3">
          <button 
            @click="isModalOpen = true"
            class="bg-emerald-500 hover:bg-emerald-600 text-white font-medium text-sm px-4 py-2 rounded-lg shadow-sm transition flex items-center gap-2"
          >
            <i class="fa-solid fa-user-plus"></i>
            Tambah Pasien
          </button>
          <button 
            @click="resetDemo" 
            title="Reset ke Data Awal"
            class="bg-indigo-800 hover:bg-indigo-900 text-xs px-3 py-2 rounded-lg transition text-indigo-200"
          >
            <i class="fa-solid fa-rotate-left mr-1"></i> Reset
          </button>
        </div>
      </div>
    </header>

    <!-- Banner Suara Panggilan Aktif -->
    <div v-if="activeAnnouncement" class="bg-amber-400 text-slate-900 px-4 py-2.5 shadow-inner">
      <div class="max-w-7xl mx-auto flex items-center justify-between font-semibold text-sm animate-pulse">
        <div class="flex items-center gap-2">
          <i class="fa-solid fa-volume-high text-lg"></i>
          <span>PANGGILAN AKTIF: {{ activeAnnouncement }}</span>
        </div>
        <span class="text-xs font-normal">Memanggil via Audio Browser ID-ID...</span>
      </div>
    </div>

    <!-- Main Content Container -->
    <main class="flex-1 max-w-7xl w-full mx-auto p-4 md:p-6 space-y-6">
      <!-- 1. METRICS DASHBOARD -->
      <section class="grid grid-cols-2 md:grid-cols-4 gap-4">
        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
          <div>
            <p class="text-xs font-medium text-slate-500">Total Pasien Hari Ini</p>
            <p class="text-2xl font-bold text-slate-800 mt-1">{{ stats.total }}</p>
          </div>
          <div class="w-10 h-10 rounded-lg bg-indigo-50 text-indigo-600 flex items-center justify-center text-lg">
            <i class="fa-solid fa-clipboard-user"></i>
          </div>
        </div>

        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
          <div>
            <p class="text-xs font-medium text-amber-600">Menunggu Antrean</p>
            <p class="text-2xl font-bold text-amber-700 mt-1">{{ stats.waiting }}</p>
          </div>
          <div class="w-10 h-10 rounded-lg bg-amber-50 text-amber-600 flex items-center justify-center text-lg">
            <i class="fa-solid fa-clock"></i>
          </div>
        </div>

        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
          <div>
            <p class="text-xs font-medium text-blue-600">Sedang Diperiksa</p>
            <p class="text-2xl font-bold text-blue-700 mt-1">{{ stats.consulting }}</p>
          </div>
          <div class="w-10 h-10 rounded-lg bg-blue-50 text-blue-600 flex items-center justify-center text-lg">
            <i class="fa-solid fa-stethoscope"></i>
          </div>
        </div>

        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
          <div>
            <p class="text-xs font-medium text-emerald-600">Selesai Berobat</p>
            <p class="text-2xl font-bold text-emerald-700 mt-1">{{ stats.done }}</p>
          </div>
          <div class="w-10 h-10 rounded-lg bg-emerald-50 text-emerald-600 flex items-center justify-center text-lg">
            <i class="fa-solid fa-circle-check"></i>
          </div>
        </div>
      </section>

      <!-- 2. FILTER & PENCARIAN -->
      <section class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm flex flex-col md:flex-row gap-4 justify-between items-center">
        <!-- Filter Tabs Poli -->
        <div class="flex flex-wrap gap-1.5 w-full md:w-auto">
          <button
            v-for="clinic in clinics"
            :key="clinic"
            @click="selectedClinic = clinic"
            :class="[
              'px-3 py-1.5 rounded-lg text-xs font-medium transition',
              selectedClinic === clinic
                ? 'bg-indigo-600 text-white shadow-sm'
                : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
            ]"
          >
            {{ clinic }}
          </button>
        </div>

        <!-- Search Input -->
        <div class="relative w-full md:w-72">
          <i class="fa-solid fa-magnifying-glass absolute left-3 top-2.5 text-slate-400 text-sm"></i>
          <input 
            v-model="searchQuery"
            type="text" 
            placeholder="Cari nama atau no. tiket..." 
            class="w-full pl-9 pr-4 py-1.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
          />
        </div>
      </section>

      <!-- 3. KANBAN QUEUE BOARD (3 KOLOM STATUS) -->
      <section class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- KOLOM 1: MENUNGGU -->
        <div class="bg-slate-100/70 rounded-2xl p-4 border border-slate-200 flex flex-col min-h-[480px]">
          <div class="flex items-center justify-between pb-3 border-b border-slate-200 mb-3">
            <h2 class="font-bold text-slate-700 flex items-center gap-2 text-sm">
              <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
              Menunggu Panggilan ({{ waitingList.length }})
            </h2>
          </div>

          <div class="space-y-3 flex-1 overflow-y-auto">
            <div 
              v-for="item in waitingList" 
              :key="item.id"
              class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition relative group"
            >
              <div class="flex justify-between items-start mb-2">
                <div>
                  <span class="text-xs font-mono font-bold bg-indigo-50 text-indigo-700 px-2 py-0.5 rounded border border-indigo-200">
                    {{ item.ticket }}
                  </span>
                  <span v-if="item.priority.includes('Prioritas')" class="ml-1 text-[10px] font-semibold bg-rose-50 text-rose-600 px-1.5 py-0.5 rounded">
                    Prioritas
                  </span>
                </div>
                <span class="text-[11px] text-slate-400 flex items-center gap-1">
                  <i class="fa-regular fa-clock"></i> {{ item.time }}
                </span>
              </div>

              <h3 class="font-bold text-slate-800 text-base">{{ item.name }}</h3>
              <p class="text-xs text-slate-500 mt-0.5 flex items-center gap-1">
                <i class="fa-solid fa-hospital text-slate-400"></i> {{ item.clinic }}
              </p>
              <p class="text-xs text-indigo-600 font-medium mt-1">
                {{ item.room }}
              </p>

              <!-- Tombol Aksi -->
              <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                <button 
                  @click="callPatient(item)"
                  class="flex-1 bg-amber-500 hover:bg-amber-600 text-white text-xs font-semibold py-1.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-1.5"
                >
                  <i class="fa-solid fa-bullhorn text-xs"></i> Panggil
                </button>
                <button 
                  @click="startConsultation(item)"
                  class="flex-1 bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold py-1.5 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-1.5"
                >
                  <i class="fa-solid fa-stethoscope text-xs"></i> Masuk Poli
                </button>
                <button 
                  @click="deletePatient(item.id)" 
                  class="text-slate-400 hover:text-rose-500 p-1.5 text-xs transition"
                  title="Batalkan Antrean"
                >
                  <i class="fa-solid fa-trash"></i>
                </button>
              </div>
            </div>

            <div v-if="waitingList.length === 0" class="text-center py-12 text-slate-400 text-xs">
              <i class="fa-solid fa-mug-hot text-2xl mb-2 text-slate-300 block"></i>
              Tidak ada antrean menunggu
            </div>
          </div>
        </div>

        <!-- KOLOM 2: SEDANG DIPERIKSA -->
        <div class="bg-slate-100/70 rounded-2xl p-4 border border-slate-200 flex flex-col min-h-[480px]">
          <div class="flex items-center justify-between pb-3 border-b border-slate-200 mb-3">
            <h2 class="font-bold text-slate-700 flex items-center gap-2 text-sm">
              <span class="w-2.5 h-2.5 rounded-full bg-blue-500 animate-ping"></span>
              Sedang Konsultasi ({{ consultingList.length }})
            </h2>
          </div>

          <div class="space-y-3 flex-1 overflow-y-auto">
            <div 
              v-for="item in consultingList" 
              :key="item.id"
              class="bg-white p-4 rounded-xl border-2 border-blue-400 shadow-md relative"
            >
              <div class="flex justify-between items-start mb-2">
                <span class="text-xs font-mono font-bold bg-blue-50 text-blue-700 px-2 py-0.5 rounded border border-blue-200">
                  {{ item.ticket }}
                </span>
                <span class="text-[10px] font-semibold bg-blue-100 text-blue-700 px-2 py-0.5 rounded-full animate-pulse">
                  Aktif di Ruangan
                </span>
              </div>

              <h3 class="font-bold text-slate-800 text-base">{{ item.name }}</h3>
              <p class="text-xs text-slate-500 mt-0.5">{{ item.clinic }}</p>
              <p class="text-xs font-semibold text-blue-700 mt-2 bg-blue-50/70 p-2 rounded-lg border border-blue-100">
                <i class="fa-solid fa-user-doctor mr-1"></i> {{ item.room }}
              </p>

              <div class="mt-4 pt-3 border-t border-slate-100 flex gap-2">
                <button 
                  @click="finishConsultation(item)"
                  class="w-full bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold py-2 px-3 rounded-lg shadow-sm transition flex items-center justify-center gap-1.5"
                >
                  <i class="fa-solid fa-check-double text-xs"></i> Selesai Pemeriksaan
                </button>
              </div>
            </div>

            <div v-if="consultingList.length === 0" class="text-center py-12 text-slate-400 text-xs">
              <i class="fa-solid fa-door-open text-2xl mb-2 text-slate-300 block"></i>
              Belum ada pasien di ruang periksa
            </div>
          </div>
        </div>

        <!-- KOLOM 3: SELESAI -->
        <div class="bg-slate-100/70 rounded-2xl p-4 border border-slate-200 flex flex-col min-h-[480px]">
          <div class="flex items-center justify-between pb-3 border-b border-slate-200 mb-3">
            <h2 class="font-bold text-slate-700 flex items-center gap-2 text-sm">
              <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
              Pemeriksaan Selesai ({{ doneList.length }})
            </h2>
          </div>

          <div class="space-y-3 flex-1 overflow-y-auto">
            <div 
              v-for="item in doneList" 
              :key="item.id"
              class="bg-white/80 p-3 rounded-xl border border-slate-200 shadow-sm opacity-90"
            >
              <div class="flex justify-between items-center mb-1">
                <span class="text-xs font-mono font-bold text-slate-600">{{ item.ticket }}</span>
                <span class="text-[10px] text-emerald-700 font-semibold bg-emerald-50 px-2 py-0.5 rounded">
                  <i class="fa-solid fa-check"></i> Selesai
                </span>
              </div>
              <h3 class="font-semibold text-slate-800 text-sm">{{ item.name }}</h3>
              <p class="text-[11px] text-slate-400">{{ item.clinic }} - {{ item.room }}</p>
            </div>

            <div v-if="doneList.length === 0" class="text-center py-12 text-slate-400 text-xs">
              Belum ada riwayat selesai
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- MODAL POPUP TAMBAH PASIEN -->
    <div v-if="isModalOpen" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 animate-in fade-in zoom-in duration-200">
        <div class="flex justify-between items-center pb-3 border-b border-slate-100">
          <h3 class="font-bold text-slate-800 text-base flex items-center gap-2">
            <i class="fa-solid fa-user-plus text-indigo-600"></i>
            Daftar Pasien Baru
          </h3>
          <button @click="isModalOpen = false" class="text-slate-400 hover:text-slate-600 text-sm">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>

        <form @submit.prevent="handleAddPatient" class="space-y-4 mt-4 text-sm">
          <div>
            <label class="block font-medium text-slate-700 text-xs mb-1">Nama Pasien</label>
            <input 
              v-model="form.name"
              type="text" 
              required
              placeholder="Contoh: Rina Anggraini" 
              class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>

          <div>
            <label class="block font-medium text-slate-700 text-xs mb-1">Poli Tujuan</label>
            <select 
              v-model="form.clinic"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:outline-none focus:ring-2 focus:ring-indigo-500"
            >
              <option value="Poli Kulit & Estetika">Poli Kulit & Estetika (MS Glow Clinic)</option>
              <option value="Poli Umum">Poli Umum</option>
              <option value="Poli Gigi">Poli Gigi</option>
              <option value="Poli Anak">Poli Anak</option>
            </select>
          </div>

          <div>
            <label class="block font-medium text-slate-700 text-xs mb-1">Kategori Pasien</label>
            <div class="grid grid-cols-2 gap-2">
              <label 
                :class="[
                  'border rounded-lg p-2 flex items-center justify-center gap-1.5 cursor-pointer text-xs font-medium transition',
                  form.priority === 'Reguler' ? 'bg-indigo-50 border-indigo-500 text-indigo-700' : 'border-slate-200 text-slate-600'
                ]"
              >
                <input type="radio" v-model="form.priority" value="Reguler" class="hidden" />
                <span>Reguler</span>
              </label>

              <label 
                :class="[
                  'border rounded-lg p-2 flex items-center justify-center gap-1.5 cursor-pointer text-xs font-medium transition',
                  form.priority === 'Prioritas (Lansia)' ? 'bg-rose-50 border-rose-500 text-rose-700' : 'border-slate-200 text-slate-600'
                ]"
              >
                <input type="radio" v-model="form.priority" value="Prioritas (Lansia)" class="hidden" />
                <span>Prioritas / Lansia</span>
              </label>
            </div>
          </div>

          <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
            <button 
              type="button" 
              @click="isModalOpen = false"
              class="px-4 py-2 rounded-lg text-slate-600 hover:bg-slate-100 text-xs font-medium transition"
            >
              Batal
            </button>
            <button 
              type="submit"
              class="px-5 py-2 rounded-lg bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold shadow-sm transition"
            >
              Simpan & Cetak Tiket
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
