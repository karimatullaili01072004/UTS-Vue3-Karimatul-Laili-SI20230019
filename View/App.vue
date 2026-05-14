<template>
  <!-- Tailwind CDN -->
  <component :is="'script'" src="https://cdn.tailwindcss.com"></component>

  <div class="w-screen min-h-screen bg-slate-100 overflow-x-auto font-sans text-slate-900">

    <!-- TOAST -->
    <Transition name="toast">
      <div
        v-if="toast.show"
        class="fixed top-5 right-5 z-[999] bg-indigo-600 text-white px-6 py-4 rounded-2xl shadow-2xl flex items-center gap-4"
      >
        <div class="text-3xl">📚</div>
        <div>
          <p class="font-black uppercase">StudyFlow</p>
          <p class="text-sm">{{ toast.message }}</p>
        </div>
      </div>
    </Transition>

    <!-- LANDING PAGE -->
    <div v-if="page === 'landing'" class="w-full min-h-screen flex flex-col">

      <!-- NAVBAR -->
      <nav class="w-full bg-white border-b border-slate-200 px-8 py-5 flex items-center justify-between sticky top-0 z-50">
        <div class="flex items-center gap-3">
          <div class="w-12 h-12 rounded-2xl bg-indigo-600 flex items-center justify-center text-white font-black text-2xl">
            S
          </div>

          <div>
            <h1 class="text-2xl font-black tracking-tight">
              StudyFlow
            </h1>
            <p class="text-xs text-slate-400 font-bold uppercase">
              Smart Productivity Platform
            </p>
          </div>
        </div>

        <div class="flex gap-8 font-bold text-sm uppercase">
          <button @click="landingTab = 'home'" class="hover:text-indigo-600">
            Home
          </button>

          <button @click="landingTab = 'features'" class="hover:text-indigo-600">
            Features
          </button>

          <button @click="landingTab = 'contact'" class="hover:text-indigo-600">
            Contact
          </button>
        </div>

        <button
          @click="page = 'login'"
          class="px-6 py-3 bg-indigo-600 text-white rounded-xl font-bold hover:bg-indigo-700 transition"
        >
          LOGIN ADMIN
        </button>
      </nav>

      <!-- HOME -->
      <section
        v-if="landingTab === 'home'"
        class="flex-1 w-full flex flex-col justify-center items-center text-center px-10 py-20 bg-gradient-to-br from-white to-indigo-50"
      >
        <h1 class="text-[7vw] font-black leading-none mb-8 uppercase">
          StudyFlow
        </h1>

        <p class="max-w-5xl text-xl text-slate-600 leading-relaxed">
          Aplikasi manajemen tugas modern dengan fitur timer pomodoro,
          prioritas otomatis, statistik mingguan, dan penyimpanan permanen
          menggunakan localStorage.
        </p>

        <div class="mt-10 flex gap-6">
          <button
            @click="page = 'login'"
            class="px-10 py-5 bg-indigo-600 text-white rounded-2xl font-bold hover:scale-105 transition"
          >
            Mulai Sekarang
          </button>

          <button
            @click="landingTab = 'features'"
            class="px-10 py-5 border-2 border-slate-900 rounded-2xl font-bold hover:bg-slate-900 hover:text-white transition"
          >
            Lihat Fitur
          </button>
        </div>
      </section>

      <!-- FEATURES -->
      <section
        v-if="landingTab === 'features'"
        class="w-full grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-8 p-10"
      >
        <div
          v-for="(f, i) in features"
          :key="i"
          class="bg-white p-8 rounded-3xl shadow-xl border border-slate-200 hover:-translate-y-2 transition"
        >
          <div class="text-6xl mb-6">{{ f.icon }}</div>

          <h2 class="text-2xl font-black mb-4">
            {{ f.title }}
          </h2>

          <p class="text-slate-500 leading-relaxed">
            {{ f.desc }}
          </p>
        </div>
      </section>

      <!-- CONTACT -->
      <section
        v-if="landingTab === 'contact'"
        class="w-full p-8 grid grid-cols-1 xl:grid-cols-2 gap-8"
      >
        <div class="bg-white rounded-3xl p-10 shadow-xl">
          <h2 class="text-5xl font-black mb-8">
            Hubungi Kami
          </h2>

          <div class="space-y-8">
            <div>
              <p class="font-black text-indigo-600 uppercase text-sm">
                Email
              </p>
              <p class="text-xl font-bold">
                support@studyflow.app
              </p>
            </div>

            <div>
              <p class="font-black text-indigo-600 uppercase text-sm">
                Hotline
              </p>
              <p class="text-xl font-bold">
                +62 812 0000 1111
              </p>
            </div>

            <div>
              <p class="font-black text-indigo-600 uppercase text-sm">
                Lokasi
              </p>
              <p class="text-xl font-bold">
                Jakarta, Indonesia
              </p>
            </div>
          </div>
        </div>

        <div class="bg-white rounded-3xl overflow-hidden shadow-xl min-h-[500px]">
          <iframe
            width="100%"
            height="100%"
            style="border:0"
            loading="lazy"
            allowfullscreen
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d126920.2417203114!2d106.816666!3d-6.229728"
          ></iframe>
        </div>
      </section>

    </div>

    <!-- LOGIN -->
    <div
      v-else-if="page === 'login'"
      class="min-h-screen w-full flex items-center justify-center p-8 bg-slate-900"
    >
      <div class="w-full max-w-2xl bg-white rounded-[3rem] p-12 shadow-2xl">

        <div class="text-center mb-10">
          <div class="w-24 h-24 bg-indigo-600 rounded-3xl mx-auto flex items-center justify-center text-white text-4xl font-black mb-6">
            S
          </div>

          <h2 class="text-5xl font-black">
            LOGIN ADMIN
          </h2>
        </div>

        <form @submit.prevent="handleLogin" class="space-y-6">

          <input
            v-model="auth.email"
            type="email"
            placeholder="Email"
            class="w-full p-5 rounded-2xl bg-slate-100 outline-none focus:ring-4 focus:ring-indigo-200"
          >

          <input
            v-model="auth.password"
            type="password"
            placeholder="Password"
            class="w-full p-5 rounded-2xl bg-slate-100 outline-none focus:ring-4 focus:ring-indigo-200"
          >

          <button
            class="w-full py-5 rounded-2xl bg-indigo-600 text-white font-black hover:bg-indigo-700 transition"
          >
            MASUK
          </button>

        </form>
      </div>
    </div>

    <!-- DASHBOARD -->
    <div
      v-else-if="page === 'dashboard'"
      class="w-full min-h-screen flex"
    >

      <!-- SIDEBAR -->
      <aside class="w-[320px] bg-slate-950 text-white p-8 shrink-0">

        <div class="mb-12">
          <h1 class="text-4xl font-black">
            StudyFlow
          </h1>

          <p class="text-slate-500 text-sm uppercase mt-2">
            Productivity Dashboard
          </p>
        </div>

        <div class="space-y-3">

          <button
            v-for="(m, key) in menus"
            :key="key"
            @click="activeTab = key"
            :class="activeTab === key ? 'bg-indigo-600' : 'bg-slate-900 hover:bg-slate-800'"
            class="w-full text-left px-5 py-4 rounded-2xl font-bold transition"
          >
            {{ m }}
          </button>

        </div>

        <button
          @click="logout"
          class="w-full mt-12 bg-rose-500 text-white py-4 rounded-2xl font-bold hover:bg-rose-600"
        >
          LOGOUT
        </button>

      </aside>

      <!-- MAIN -->
      <main class="flex-1 overflow-auto p-8 min-w-[1200px]">

        <!-- HEADER -->
        <div class="bg-white rounded-3xl p-8 shadow-lg mb-8 flex items-center justify-between">

          <div>
            <h2 class="text-4xl font-black uppercase">
              {{ activeTab }}
            </h2>

            <p class="text-slate-400 font-bold uppercase text-sm mt-1">
              StudyFlow Dashboard System
            </p>
          </div>

          <div class="flex gap-6 items-center">

            <div class="bg-indigo-50 px-6 py-4 rounded-2xl">
              <p class="text-xs uppercase font-black text-indigo-500">
                Pomodoro
              </p>

              <p class="text-3xl font-black text-indigo-600">
                {{ pomodoro }}
              </p>
            </div>

            <div class="text-right">
              <p class="font-black text-xl">
                Admin
              </p>

              <p class="text-sm text-emerald-500 font-bold uppercase">
                Active
              </p>
            </div>

          </div>

        </div>

        <!-- DASHBOARD -->
        <div v-if="activeTab === 'dashboard'" class="space-y-8">

          <div class="grid grid-cols-4 gap-6">

            <div class="bg-indigo-600 text-white rounded-3xl p-8 shadow-xl">
              <p class="uppercase text-sm font-bold opacity-70">
                Total Tugas
              </p>

              <h2 class="text-6xl font-black mt-4">
                {{ tasks.length }}
              </h2>
            </div>

            <div class="bg-emerald-500 text-white rounded-3xl p-8 shadow-xl">
              <p class="uppercase text-sm font-bold opacity-70">
                Selesai
              </p>

              <h2 class="text-6xl font-black mt-4">
                {{ completedTasks }}
              </h2>
            </div>

            <div class="bg-amber-400 text-white rounded-3xl p-8 shadow-xl">
              <p class="uppercase text-sm font-bold opacity-70">
                Prioritas Tinggi
              </p>

              <h2 class="text-6xl font-black mt-4">
                {{ highPriority }}
              </h2>
            </div>

            <div class="bg-slate-900 text-white rounded-3xl p-8 shadow-xl">
              <p class="uppercase text-sm font-bold opacity-70">
                Statistik Mingguan
              </p>

              <h2 class="text-6xl font-black mt-4">
                87%
              </h2>
            </div>

          </div>

          <div class="bg-white rounded-3xl p-8 shadow-lg">

            <h3 class="text-3xl font-black mb-6">
              Aktivitas Mingguan
            </h3>

            <div class="flex items-end h-72 gap-4">
              <div
                v-for="h in [20,50,70,40,90,65,80]"
                :key="h"
                :style="{ height: h + '%' }"
                class="flex-1 bg-indigo-600 rounded-t-3xl"
              ></div>
            </div>

          </div>

        </div>

        <!-- TUGAS -->
        <div v-if="activeTab === 'tugas'" class="space-y-8">

          <div class="bg-white rounded-3xl p-8 shadow-lg flex items-center justify-between">

            <h2 class="text-3xl font-black">
              Daftar Tugas
            </h2>

            <button
              @click="openTaskModal"
              class="px-6 py-4 bg-indigo-600 text-white rounded-2xl font-bold"
            >
              + Tambah Tugas
            </button>

          </div>

          <div class="bg-white rounded-3xl shadow-lg overflow-x-auto">

            <table class="w-full min-w-[1400px]">

              <thead class="bg-slate-950 text-white">
                <tr>
                  <th class="p-5">Judul</th>
                  <th class="p-5">Prioritas</th>
                  <th class="p-5">Status</th>
                  <th class="p-5">Deadline</th>
                  <th class="p-5">Deskripsi</th>
                  <th class="p-5">Aksi</th>
                </tr>
              </thead>

              <tbody>

                <tr
                  v-for="(t, i) in tasks"
                  :key="i"
                  class="border-b hover:bg-slate-50"
                >
                  <td class="p-5 font-black">
                    {{ t.title }}
                  </td>

                  <td class="p-5">
                    <span class="px-4 py-2 rounded-xl bg-amber-100 text-amber-600 font-bold">
                      {{ t.priority }}
                    </span>
                  </td>

                  <td class="p-5">
                    <span class="px-4 py-2 rounded-xl bg-emerald-100 text-emerald-600 font-bold">
                      {{ t.status }}
                    </span>
                  </td>

                  <td class="p-5">
                    {{ t.deadline }}
                  </td>

                  <td class="p-5">
                    {{ t.desc }}
                  </td>

                  <td class="p-5 flex gap-3">

                    <button
                      @click="editTask(i)"
                      class="px-4 py-2 rounded-xl bg-blue-100 text-blue-600 font-bold"
                    >
                      Edit
                    </button>

                    <button
                      @click="deleteTask(i)"
                      class="px-4 py-2 rounded-xl bg-rose-100 text-rose-600 font-bold"
                    >
                      Hapus
                    </button>

                  </td>

                </tr>

              </tbody>

            </table>

          </div>

        </div>

        <!-- TIMER -->
        <div v-if="activeTab === 'timer'" class="bg-white rounded-3xl p-16 shadow-lg text-center">

          <h2 class="text-6xl font-black mb-8">
            Pomodoro Timer
          </h2>

          <div class="text-[120px] font-black text-indigo-600 mb-10">
            {{ pomodoro }}
          </div>

          <div class="flex justify-center gap-6">

            <button
              @click="startPomodoro"
              class="px-10 py-5 bg-indigo-600 text-white rounded-2xl font-bold"
            >
              START
            </button>

            <button
              @click="resetPomodoro"
              class="px-10 py-5 bg-slate-900 text-white rounded-2xl font-bold"
            >
              RESET
            </button>

          </div>

        </div>

        <!-- SETTINGS -->
        <div v-if="activeTab === 'settings'" class="space-y-8">

          <div class="bg-white rounded-3xl p-8 shadow-lg">

            <h2 class="text-3xl font-black mb-8">
              Settings
            </h2>

            <div class="space-y-6">

              <button
                @click="resetData"
                class="w-full py-5 bg-rose-500 text-white rounded-2xl font-bold"
              >
                Reset Semua Data
              </button>

              <button
                @click="backupData"
                class="w-full py-5 bg-emerald-500 text-white rounded-2xl font-bold"
              >
                Backup Data JSON
              </button>

              <div class="grid grid-cols-2 gap-6">

                <input
                  v-model="newPassword"
                  type="password"
                  placeholder="Password Baru"
                  class="p-5 rounded-2xl bg-slate-100 outline-none"
                >

                <button
                  @click="changePassword"
                  class="bg-indigo-600 text-white rounded-2xl font-bold"
                >
                  Ubah Password
                </button>

              </div>

            </div>

          </div>

        </div>

      </main>

      <!-- MODAL TUGAS -->
      <div
        v-if="taskModal.show"
        class="fixed inset-0 bg-black/70 z-[999] flex items-center justify-center p-10"
      >

        <div class="bg-white w-full max-w-5xl rounded-[3rem] p-10">

          <h2 class="text-5xl font-black mb-10">
            {{ taskModal.edit ? 'Edit Tugas' : 'Tambah Tugas' }}
          </h2>

          <div class="grid grid-cols-2 gap-6">

            <input
              v-model="taskForm.title"
              placeholder="Judul Tugas"
              class="p-5 bg-slate-100 rounded-2xl outline-none"
            >

            <select
              v-model="taskForm.priority"
              class="p-5 bg-slate-100 rounded-2xl outline-none"
            >
              <option>Rendah</option>
              <option>Sedang</option>
              <option>Tinggi</option>
            </select>

            <select
              v-model="taskForm.status"
              class="p-5 bg-slate-100 rounded-2xl outline-none"
            >
              <option>Belum Selesai</option>
              <option>Selesai</option>
            </select>

            <input
              v-model="taskForm.deadline"
              type="date"
              class="p-5 bg-slate-100 rounded-2xl outline-none"
            >

            <textarea
              v-model="taskForm.desc"
              class="col-span-2 p-5 bg-slate-100 rounded-2xl outline-none min-h-[180px]"
              placeholder="Deskripsi tugas"
            ></textarea>

          </div>

          <div class="flex gap-6 mt-10">

            <button
              @click="taskModal.show = false"
              class="flex-1 py-5 rounded-2xl bg-slate-200 font-bold"
            >
              Batal
            </button>

            <button
              @click="saveTask"
              class="flex-1 py-5 rounded-2xl bg-indigo-600 text-white font-bold"
            >
              Simpan
            </button>

          </div>

        </div>

      </div>

    </div>

  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'

const LS_TASKS = 'studyflow_tasks'
const LS_PASS = 'studyflow_password'

const page = ref('landing')
const landingTab = ref('home')
const activeTab = ref('dashboard')

const toast = reactive({
  show: false,
  message: ''
})

const features = [
  {
    icon: '📋',
    title: 'Task Manager',
    desc: 'Tambah, edit, dan hapus daftar tugas dengan mudah.'
  },
  {
    icon: '⏰',
    title: 'Pomodoro Timer',
    desc: 'Fokus belajar dengan timer otomatis.'
  },
  {
    icon: '📊',
    title: 'Weekly Statistics',
    desc: 'Lihat statistik produktivitas mingguan.'
  },
  {
    icon: '💾',
    title: 'Permanent Storage',
    desc: 'Data tersimpan permanen menggunakan localStorage.'
  }
]

const menus = {
  dashboard: '🏠 Dashboard',
  tugas: '📋 Daftar Tugas',
  timer: '⏰ Pomodoro',
  settings: '⚙️ Settings'
}

const auth = reactive({
  email: 'admin@gmail.com',
  password: '12345'
})

const savedPassword = ref(localStorage.getItem(LS_PASS) || '12345')

const tasks = ref(
  JSON.parse(localStorage.getItem(LS_TASKS)) || []
)

const taskModal = reactive({
  show: false,
  edit: false,
  idx: null
})

const taskForm = reactive({
  title: '',
  priority: 'Sedang',
  status: 'Belum Selesai',
  deadline: '',
  desc: ''
})

const newPassword = ref('')

const completedTasks = computed(() =>
  tasks.value.filter(t => t.status === 'Selesai').length
)

const highPriority = computed(() =>
  tasks.value.filter(t => t.priority === 'Tinggi').length
)

const showToast = (msg) => {
  toast.message = msg
  toast.show = true

  setTimeout(() => {
    toast.show = false
  }, 3000)
}

const sync = () => {
  localStorage.setItem(
    LS_TASKS,
    JSON.stringify(tasks.value)
  )
}

const handleLogin = () => {
  if (
    auth.email === 'admin@gmail.com' &&
    auth.password === savedPassword.value
  ) {
    page.value = 'dashboard'
    showToast('Login berhasil.')
  } else {
    alert('Email atau password salah.')
  }
}

const logout = () => {
  page.value = 'login'
}

const openTaskModal = () => {
  taskModal.show = true
  taskModal.edit = false

  Object.assign(taskForm, {
    title: '',
    priority: 'Sedang',
    status: 'Belum Selesai',
    deadline: '',
    desc: ''
  })
}

const saveTask = () => {
  if (taskModal.edit) {
    tasks.value[taskModal.idx] = { ...taskForm }
  } else {
    tasks.value.push({ ...taskForm })
  }

  sync()

  taskModal.show = false

  showToast('Tugas berhasil disimpan.')
}

const editTask = (i) => {
  taskModal.show = true
  taskModal.edit = true
  taskModal.idx = i

  Object.assign(taskForm, tasks.value[i])
}

const deleteTask = (i) => {
  if (confirm('Hapus tugas ini?')) {
    tasks.value.splice(i, 1)
    sync()

    showToast('Tugas dihapus.')
  }
}

const resetData = () => {
  if (confirm('Reset semua data?')) {
    tasks.value = []
    sync()

    showToast('Data berhasil direset.')
  }
}

const backupData = () => {
  const data = JSON.stringify(tasks.value, null, 2)

  const blob = new Blob([data], {
    type: 'application/json'
  })

  const url = URL.createObjectURL(blob)

  const a = document.createElement('a')

  a.href = url
  a.download = 'studyflow-backup.json'
  a.click()

  URL.revokeObjectURL(url)
}

const changePassword = () => {
  if (!newPassword.value) {
    return alert('Masukkan password baru.')
  }

  savedPassword.value = newPassword.value

  localStorage.setItem(
    LS_PASS,
    newPassword.value
  )

  newPassword.value = ''

  showToast('Password berhasil diubah.')
}

/* POMODORO */
const pomodoro = ref('25:00')

let timer = null
let seconds = 1500

const startPomodoro = () => {
  clearInterval(timer)

  timer = setInterval(() => {
    seconds--

    const m = Math.floor(seconds / 60)
    const s = seconds % 60

    pomodoro.value =
      `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`

    if (seconds <= 0) {
      clearInterval(timer)

      alert('Waktu pomodoro selesai.')
    }
  }, 1000)
}

const resetPomodoro = () => {
  clearInterval(timer)

  seconds = 1500

  pomodoro.value = '25:00'
}

onMounted(() => {
  showToast('Selamat datang di StudyFlow.')
})
</script>

<style>
html,
body,
#app {
  margin: 0;
  padding: 0;
  width: 100%;
  min-height: 100%;
  overflow-x: auto;
}

* {
  box-sizing: border-box;
}

.animate-fadeIn {
  animation: fadeIn .6s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(25px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.toast-enter-active,
.toast-leave-active {
  transition: all .4s;
}

.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translateX(100px);
}

::-webkit-scrollbar {
  width: 10px;
  height: 10px;
}

::-webkit-scrollbar-thumb {
  background: #6366f1;
  border-radius: 20px;
}

::-webkit-scrollbar-track {
  background: #e2e8f0;
}
</style>
