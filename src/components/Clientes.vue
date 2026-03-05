<script setup lang="ts">
import { ref, computed } from 'vue'
import MenuLateral from './MenuLateral.vue'
import ModalCliente from './ModalCliente.vue'
import type { Cliente } from './ModalCliente.vue'

interface ClienteForm {
  nombre: string
  correo: string
  telefono: string
  password: string
}

// ── State ──────────────────────────────────────────────────────
const clientes = ref<Cliente[]>([
  { id: 1, nombre: 'María López García',    correo: 'maria@gmail.com', telefono: '8711234567', createdAt: '2024-01-15' },
  { id: 2, nombre: 'Juan Pérez Martínez',   correo: 'juan@gmail.com',  telefono: '8717654321', createdAt: '2024-02-10' },
  { id: 3, nombre: 'Ana Rodríguez Sánchez', correo: 'ana@gmail.com',   telefono: '8719876543', createdAt: '2024-01-20' },
])

const busqueda         = ref<string>('')
const showModal        = ref<boolean>(false)
const modalAction      = ref<'crear' | 'editar'>('crear')
const showDeleteModal  = ref<boolean>(false)
const clienteAEliminar = ref<Cliente | null>(null)
const selectedCliente  = ref<Cliente | null>(null)

// ── Computed ───────────────────────────────────────────────────
const clientesFiltrados = computed<Cliente[]>(() => {
  if (!busqueda.value) return clientes.value
  const t = busqueda.value.toLowerCase()
  return clientes.value.filter((c: Cliente) =>
    c.nombre.toLowerCase().includes(t) ||
    c.correo.toLowerCase().includes(t) ||
    c.telefono.includes(t)
  )
})

// ── Methods ────────────────────────────────────────────────────
function openCrear(): void {
  modalAction.value = 'crear'
  selectedCliente.value = null
  showModal.value = true
}

function openEditar(c: Cliente): void {
  modalAction.value = 'editar'
  selectedCliente.value = { ...c }
  showModal.value = true
}

function onGuardar(form: ClienteForm): void {
  if (modalAction.value === 'crear') {
    // El '!' al final asegura que el split no devolverá undefined
    const fechaActual = new Date().toISOString().split('T')[0]!;

    clientes.value.push({
      id: Date.now(),
      nombre: form.nombre,
      correo: form.correo,
      telefono: form.telefono,
      createdAt: fechaActual
    });
  } else {
    const idx = clientes.value.findIndex((c: Cliente) => c.id === selectedCliente.value?.id);
    
    if (idx !== -1) {
      // Usamos '!' para decirle que el elemento en ese índice EXISTE
      const clienteOriginal = clientes.value[idx]!;

      const clienteActualizado: Cliente = {
        id: clienteOriginal.id,
        createdAt: clienteOriginal.createdAt,
        nombre: form.nombre,
        correo: form.correo,
        telefono: form.telefono,
      };
      
      clientes.value[idx] = clienteActualizado;
    }
  }
  showModal.value = false;
}

function pedirEliminar(c: Cliente): void {
  clienteAEliminar.value = c
  showDeleteModal.value = true
}

function onEliminar(): void {
  if (clienteAEliminar.value) {
    clientes.value = clientes.value.filter((c: Cliente) => c.id !== clienteAEliminar.value!.id)
  }
  showDeleteModal.value = false
  clienteAEliminar.value = null
}

function fmtDate(d: string): string {
  return new Date(d).toLocaleDateString('es-MX', { year: 'numeric', month: 'short', day: '2-digit' })
}
</script>

<template>
  <div style="position:fixed;inset:0;display:flex;font-family:'Jost',sans-serif;background:#F0E8DC;overflow:hidden;">

    <!-- BG floral sutil -->
    <div style="position:absolute;inset:0;pointer-events:none;overflow:hidden;">
      <svg xmlns="http://www.w3.org/2000/svg" style="position:absolute;inset:0;width:100%;height:100%" viewBox="0 0 1440 900" preserveAspectRatio="xMidYMid slice">
        <ellipse cx="1380" cy="820" rx="50" ry="120" fill="#C4A882" opacity="0.11" transform="rotate(15,1380,820)"/>
        <ellipse cx="1360" cy="40"  rx="35" ry="85"  fill="#D47878" opacity="0.10" transform="rotate(40,1360,40)"/>
        <ellipse cx="40"   cy="880" rx="45" ry="110" fill="#D4A8B0" opacity="0.12" transform="rotate(-30,40,880)"/>
      </svg>
    </div>

    <!-- ── Sidebar ── -->
    <MenuLateral active-route="clientes" />

    <!-- ── Main ── -->
    <main style="flex:1;display:flex;flex-direction:column;padding:28px 32px;min-width:0;position:relative;z-index:5;overflow:hidden;">

      <!-- Topbar -->
      <header style="display:flex;align-items:center;gap:12px;margin-bottom:24px;flex-wrap:wrap;">
        <div>
          <h2 style="font-family:'Cormorant Garamond',Georgia,serif;font-size:30px;font-weight:700;color:#7A4E38;margin:0;line-height:1.1">Gestión de Clientes</h2>
          <p style="font-size:12px;color:#A896A0;margin:3px 0 0">{{ clientes.length }} clientes registrados</p>
        </div>

        <!-- Divider floral -->
        <div style="display:flex;align-items:center;gap:8px;margin:0 8px;">
          <div style="height:1px;width:32px;background:linear-gradient(to right,transparent,#D4A8B0)"></div>
          <svg width="22" height="22" viewBox="0 0 32 32" xmlns="http://www.w3.org/2000/svg">
            <ellipse cx="16" cy="9" rx="3" ry="7" fill="#D4A8B0" transform="rotate(0,16,16)"/>
            <ellipse cx="16" cy="9" rx="3" ry="7" fill="#C4A882" transform="rotate(60,16,16)"/>
            <ellipse cx="16" cy="9" rx="3" ry="7" fill="#D47878" transform="rotate(120,16,16)"/>
            <ellipse cx="16" cy="9" rx="3" ry="7" fill="#C4A882" transform="rotate(180,16,16)"/>
            <ellipse cx="16" cy="9" rx="3" ry="7" fill="#D4A8B0" transform="rotate(240,16,16)"/>
            <ellipse cx="16" cy="9" rx="3" ry="7" fill="#D47878" transform="rotate(300,16,16)"/>
            <circle cx="16" cy="16" r="4" fill="#8B6B3D"/>
            <circle cx="16" cy="16" r="2" fill="#F5EDE0"/>
          </svg>
          <div style="height:1px;width:32px;background:linear-gradient(to left,transparent,#D4A8B0)"></div>
        </div>

        <!-- Search + Nuevo -->
        <div style="display:flex;align-items:center;gap:10px;margin-left:auto;">
          <div style="display:flex;align-items:center;gap:8px;background:white;border:1.5px solid rgba(212,168,176,0.4);border-radius:50px;padding:8px 16px;box-shadow:0 2px 8px rgba(122,78,56,0.06);">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#C4A882" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            <input v-model="busqueda" type="text" placeholder="Buscar cliente..."
              style="border:none;outline:none;background:transparent;font-size:13px;color:#7A4E38;font-family:'Jost',sans-serif;width:170px;" />
          </div>
          <button @click="openCrear"
            style="display:flex;align-items:center;gap:7px;padding:10px 22px;border:none;border-radius:50px;cursor:pointer;font-size:12px;font-weight:600;letter-spacing:0.05em;color:white;font-family:'Jost',sans-serif;background:linear-gradient(135deg,#D4A8B0 0%,#C4A882 50%,#7A4E38 100%);box-shadow:0 6px 18px rgba(122,78,56,0.25);white-space:nowrap;">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
            Nuevo Cliente
          </button>
        </div>
      </header>

      <!-- Tabla -->
      <div style="flex:1;background:white;border-radius:20px;box-shadow:0 8px 40px rgba(122,78,56,0.1);overflow:auto;">

        <!-- Empty state -->
        <div v-if="clientesFiltrados.length === 0" style="display:flex;flex-direction:column;align-items:center;justify-content:center;padding:80px 20px;color:#A896A0;">
          <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="#D4A8B0" stroke-width="1.2" style="margin-bottom:12px"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/></svg>
          <p style="font-size:14px;">No se encontraron clientes</p>
        </div>

        <table v-else style="width:100%;border-collapse:collapse;font-size:13px;">
          <colgroup>
            <col style="width:30%" />
            <col style="width:25%" />
            <col style="width:17%" />
            <col style="width:17%" />
            <col style="width:11%" />
          </colgroup>
          <thead>
            <tr style="background:linear-gradient(135deg,#D4A8B0 0%,#C4A882 55%,#9A7A5A 100%);">
              <th style="padding:14px 20px;text-align:left;color:white;font-size:10px;font-weight:600;letter-spacing:0.12em;text-transform:uppercase;">Cliente</th>
              <th style="padding:14px 20px;text-align:left;color:white;font-size:10px;font-weight:600;letter-spacing:0.12em;text-transform:uppercase;">Correo Electrónico</th>
              <th style="padding:14px 20px;text-align:left;color:white;font-size:10px;font-weight:600;letter-spacing:0.12em;text-transform:uppercase;">Teléfono</th>
              <th style="padding:14px 20px;text-align:left;color:white;font-size:10px;font-weight:600;letter-spacing:0.12em;text-transform:uppercase;">Fecha Registro</th>
              <th style="padding:14px 20px;text-align:center;color:white;font-size:10px;font-weight:600;letter-spacing:0.12em;text-transform:uppercase;">Acciones</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="c in clientesFiltrados" :key="c.id"
              style="border-bottom:1px solid rgba(212,168,176,0.15);transition:background .15s;"
              @mouseenter="($event.currentTarget as HTMLElement).style.background='rgba(240,232,220,0.4)'"
              @mouseleave="($event.currentTarget as HTMLElement).style.background='transparent'">

              <!-- Cliente -->
              <td style="padding:16px 20px;vertical-align:middle;">
                <div style="display:flex;align-items:center;gap:12px;">
                  <div style="width:36px;height:36px;min-width:36px;border-radius:50%;background:linear-gradient(135deg,#D4A8B0,#C4A882);display:flex;align-items:center;justify-content:center;color:white;font-weight:700;font-size:14px;">
                    {{ c.nombre.charAt(0) }}
                  </div>
                  <span style="font-weight:600;color:#7A4E38;font-size:13px;">{{ c.nombre }}</span>
                </div>
              </td>

              <!-- Correo -->
              <td style="padding:16px 20px;vertical-align:middle;color:#5a4040;font-size:13px;">{{ c.correo }}</td>

              <!-- Teléfono -->
              <td style="padding:16px 20px;vertical-align:middle;color:#5a4040;font-size:13px;">{{ c.telefono }}</td>

              <!-- Fecha -->
              <td style="padding:16px 20px;vertical-align:middle;color:#A896A0;font-size:13px;">{{ fmtDate(c.createdAt) }}</td>

              <!-- Acciones -->
              <td style="padding:16px 20px;vertical-align:middle;">
                <div style="display:flex;align-items:center;justify-content:center;gap:8px;">

                  <!-- Botón Editar (lápiz) -->
                  <button @click="openEditar(c)" title="Editar"
                    style="width:34px;height:34px;border-radius:8px;border:none;background:#EDE0D4;display:flex;align-items:center;justify-content:center;cursor:pointer;transition:background .2s;"
                    @mouseenter="($event.currentTarget as HTMLElement).style.background='#C4A882'"
                    @mouseleave="($event.currentTarget as HTMLElement).style.background='#EDE0D4'">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#7A4E38" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/>
                      <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/>
                    </svg>
                  </button>

                  <!-- Botón Eliminar (bote) -->
                  <button @click="pedirEliminar(c)" title="Eliminar"
                    style="width:34px;height:34px;border-radius:8px;border:none;background:#F5DADA;display:flex;align-items:center;justify-content:center;cursor:pointer;transition:background .2s;"
                    @mouseenter="($event.currentTarget as HTMLElement).style.background='#E09090'"
                    @mouseleave="($event.currentTarget as HTMLElement).style.background='#F5DADA'">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#C03030" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <polyline points="3 6 5 6 21 6"/>
                      <path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/>
                      <path d="M10 11v6"/>
                      <path d="M14 11v6"/>
                      <path d="M9 6V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2"/>
                    </svg>
                  </button>

                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </main>

    <!-- ── Modales ── -->
    <ModalCliente
      :show="showModal"
      :action="modalAction"
      :cliente="selectedCliente"
      :show-delete="showDeleteModal"
      :cliente-a-eliminar="clienteAEliminar"
      @close="showModal = false"
      @close-delete="showDeleteModal = false"
      @guardar="onGuardar"
      @eliminar="onEliminar"
    />

  </div>
</template>