<script lang="ts">
  import {
    Plus,
    Edit,
    Trash2,
    X,
    ChevronLeft,
    ChevronRight,
  } from "lucide-svelte";
  import SideBar from "$lib/components/SideBar/SideBar.svelte";
  import BottomNav from "$lib/components/SideBar/BottomNav.svelte";

  // Estado del modal
  let showModal = false;
  let currentStep = 1;

  // Datos de resumen
  const summary = [
    { title: "Total", count: 1, desc: "Transacciones registradas" },
    { title: "Activas", count: 1, desc: "Ejecutándose normalmente" },
    { title: "Pausadas", count: 0, desc: "Detenidas temporalmente" },
    { title: "Finalizadas", count: 0, desc: "Sin próximas ejecuciones" },
  ];

  // Datos de ejemplo
  const transactions = [
    {
      descripcion: "Netflix",
      tipo: "Gasto",
      categoria: "🎮 Entretenimiento",
      monto: "PEN 21.00",
      frecuencia: "Quincenal",
      proxima: "14/11/2025",
      ejecutada: "0 veces",
      estado: "Activa",
    },
  ];
</script>

<!-- LAYOUT GENERAL -->
<div class="flex min-h-screen bg-[#13161c]">
  <SideBar />

  <!-- ============================================= -->
  <!-- MAIN (auto-alineado según colapso del sidebar) -->
  <!-- ============================================= -->
  <main
    class="panel-main flex-1 overflow-y-auto px-4 pt-3 md:px-10 md:pt-4 space-y-6 transition-all duration-300 pb-24 md:pb-10"
  >
    <!-- PAGE HEADER -->
    <header
      class="w-full flex items-center justify-between mb-2 md:mb-3 border-b border-gray-500 pb-3"
    >
      <div>
        <h1 class="text-xl md:text-2xl font-bold text-slate-100 tracking-tight">
          Transacciones Recurrentes
        </h1>
        <p class="text-sm text-gray-400">
          Gestiona tus pagos y transacciones automáticas
        </p>
      </div>

      <button
        class="flex items-center gap-2 bg-[#0ae98a] hover:bg-[#08c97a] text-[#13161c] px-4 py-2 rounded-lg text-sm font-semibold"
        on:click={() => (showModal = true)}
      >
        <Plus size={16} /> Nueva Recurrente
      </button>
    </header>

    <!-- SUMMARY OVERVIEW -->
    <section class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4">
      {#each summary as s}
        <div
          class="bg-[#13161c] rounded-xl shadow-sm border border-gray-500 p-5 space-y-2 hover:shadow-md transition"
        >
          <h3 class="text-slate-100 font-semibold">{s.title}</h3>
          <p class="text-3xl font-bold text-[#0ae98a]">{s.count}</p>
          <p class="text-sm text-gray-400">{s.desc}</p>
        </div>
      {/each}
    </section>

    <!-- TABLE -->
    <section class="bg-[#13161c] rounded-xl border border-gray-500">
      <table class="min-w-full text-sm text-slate-100">
        <thead
          class="bg-[#13161c] border-b border-gray-500 text-slate-100 font-semibold"
        >
          <tr>
            <th class="text-left px-4 py-3">Descripción</th>
            <th class="text-left px-4 py-3">Tipo</th>
            <th class="text-left px-4 py-3">Categoría</th>
            <th class="text-left px-4 py-3">Monto</th>
            <th class="text-left px-4 py-3">Frecuencia</th>
            <th class="text-left px-4 py-3">Próxima Ejecución</th>
            <th class="text-left px-4 py-3">Ejecutada</th>
            <th class="text-left px-4 py-3">Estado</th>
            <th class="text-center px-4 py-3">Acciones</th>
          </tr>
        </thead>
        <tbody>
          {#each transactions as t}
            <tr class="border-b border-gray-500 transition">
              <td class="px-4 py-3">{t.descripcion}</td>
              <td class="px-4 py-3">{t.tipo}</td>
              <td class="px-4 py-3">{t.categoria}</td>
              <td class="px-4 py-3 font-medium">{t.monto}</td>
              <td class="px-4 py-3">{t.frecuencia}</td>
              <td class="px-4 py-3">{t.proxima}</td>
              <td class="px-4 py-3">{t.ejecutada}</td>
              <td class="px-4 py-3">
                <span
                  class="inline-flex items-center gap-1 text-[#0ae98a] font-medium"
                >
                  {t.estado}
                </span>
              </td>
              <td class="px-4 py-3 flex justify-center gap-3">
                <button class="text-[#0ae98a] hover:text-[#0ae98a]">
                  <Edit size={16} />
                </button>
                <button class="text-[#0ae98a] hover:text-[#0ae98a]">
                  <Trash2 size={16} />
                </button>
              </td>
            </tr>
          {/each}
        </tbody>
      </table>

      <!-- Table Footer -->
      <div
        class="flex flex-wrap items-center justify-between px-4 py-3 text-sm text-slate-100 border-t border-gray-500 bg-[#13161c] rounded-b-xl"
      >
        <p>1 transacción</p>
        <div class="flex items-center gap-2">
          <button
            class="flex items-center gap-1 px-3 py-1 rounded-md border text-slate-100 hover:bg-[#0ae98a] hover:text-[#13161c] hover:border-[#0ae98a]"
          >
            <ChevronLeft size={14} /> Anterior
          </button>
          <span class="text-gray-400">Página 1 de 1</span>
          <button
            class="flex items-center gap-1 px-3 py-1 rounded-md border text-slate-100 hover:bg-[#0ae98a] hover:text-[#13161c] hover:border-[#0ae98a]"
          >
            <ChevronLeft size={14} /> Siguiente
          </button>
        </div>
      </div>
    </section>

    <!-- MODAL NUEVA RECURRENTE -->
    {#if showModal}
      <div
        class="fixed inset-0 bg-[#13161c]/10 backdrop-blur-sm flex items-center justify-center z-50"
      >
        <div
          class="bg-[#13161c] border border-gray-500 w-full max-w-lg rounded-xl p-6 md:p-8 relative"
        >
          <!-- Header -->
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-xl font-bold text-slate-100">
                Nueva Transacción Recurrente
              </h2>
              <p class="text-sm text-gray-400">Paso {currentStep} de 3</p>
            </div>
            <button
              on:click={() => (showModal = false)}
              class="text-slate-100 hover:text-[#0ae98a]"
            >
              <X size={20} />
            </button>
          </div>

          <!-- Stepper -->
          {#if currentStep === 1}
            <div class="space-y-4 bg-[#13161c]">
              <select
                class="w-full border rounded-lg px-3 py-2 text-sm text-slate-100"
              >
                <option selected disabled>Selecciona cuenta (opcional)</option>
              </select>
              <select
                class="w-full border rounded-lg px-3 py-2 text-sm text-slate-100"
              >
                <option selected disabled>Tipo (Gasto / Ingreso)</option>
              </select>
              <input
                type="text"
                placeholder="Descripción"
                class="w-full border rounded-lg px-3 py-2 text-sm text-slate-100"
              />
              <div class="flex gap-2">
                <input
                  type="number"
                  placeholder="Monto"
                  class="flex-1 border rounded-lg px-3 py-2 text-sm text-slate-100"
                />
                <select
                  class="border rounded-lg px-3 py-2 text-sm text-slate-100"
                >
                  <option>PEN</option>
                  <option>USD</option>
                </select>
              </div>
              <select
                class="w-full border rounded-lg px-3 py-2 text-sm text-slate-100"
              >
                <option selected disabled>Categoría</option>
              </select>

              <div class="flex justify-end gap-2 pt-4">
                <button
                  class="px-4 py-2 text-slate-100 text-sm rounded-lg border hover:bg-[#0ae98a] hover:border-[#0ae98a] hover:text-[#13161c]"
                  on:click={() => (showModal = false)}
                >
                  Cancelar
                </button>
                <button
                  class="px-4 py-2 text-sm bg-[#0ae98a] text-[#13161c] rounded-lg hover:bg-[#0ae98a]"
                  on:click={() => (currentStep = 2)}
                >
                  Siguiente
                </button>
              </div>
            </div>
          {:else if currentStep === 2}
            <div class="space-y-4">
              <select
                class="w-full border rounded-lg px-3 py-2 text-slate-100 text-sm"
              >
                <option>Frecuencia (Mensual / Quincenal ...)</option>
              </select>
              <select
                class="w-full border rounded-lg px-3 py-2 text-sm text-slate-100"
              >
                <option>Día del mes (Primer día / Último día)</option>
              </select>
              <input
                type="date"
                class="w-full border rounded-lg px-3 py-2 text-sm text-slate-100"
              />

              <div class="flex justify-end gap-2 pt-4">
                <button
                  class="px-4 py-2 text-slate-100 text-sm rounded-lg border hover:bg-[#0ae98a]hover:border-[#0ae98a] hover:text-[#13161c]"
                  on:click={() => (showModal = false)}
                >
                  Cancelar
                </button>
                <button
                  class="px-4 py-2 text-slate-100 text-sm rounded-lg border hover:bg-[#0ae98a]hover:border-[#0ae98a] hover:text-[#13161c]"
                  on:click={() => (currentStep = 1)}
                >
                  Anterior
                </button>
                <button
                  class="px-4 py-2 text-sm bg-[#0ae98a] text-[#13161c] rounded-lg hover:bg-[#0ae98a]"
                  on:click={() => (currentStep = 3)}
                >
                  Siguiente
                </button>
              </div>
            </div>
          {:else if currentStep === 3}
            <div class="space-y-4">
              <select
                class="w-full border rounded-lg px-3 py-2 text-sm text-slate-100"
              >
                <option
                  >Condición (Nunca / Después de X pagos / Fecha específica)</option
                >
              </select>

              <div class="flex justify-end gap-2 pt-4">
                <button
                  class="px-4 py-2 text-slate-100 text-sm rounded-lg border hover:bg-[#0ae98a]hover:border-[#0ae98a] hover:text-[#13161c]"
                  on:click={() => (showModal = false)}
                >
                  Cancelar
                </button>
                <button
                  class="px-4 py-2 text-slate-100 text-sm rounded-lg border hover:bg-[#0ae98a]hover:border-[#0ae98a] hover:text-[#13161c]"
                  on:click={() => (currentStep = 2)}
                >
                  Anterior
                </button>
                <button
                  class="px-4 py-2 text-sm bg-[#0ae98a] text-[#13161c] rounded-lg hover:bg-[#0ae98a]"
                  on:click={() => (showModal = false)}
                >
                  Crear
                </button>
              </div>
            </div>
          {/if}
        </div>
      </div>
    {/if}
  </main>
  <BottomNav />
</div>

<style>
  /* Cuando el sidebar está expandido (w-72) */
  :global(.w-64) + .panel-main {
    margin-left: 18rem !important;
  }

  /* Cuando está colapsado (w-16) */
  :global(.w-16) + .panel-main {
    margin-left: 5rem !important;
  }
</style>
