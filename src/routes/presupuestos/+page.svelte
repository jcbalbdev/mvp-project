<script lang="ts">
  import { Plus, MoreVertical, X, Search } from "lucide-svelte";
  import SideBar from "$lib/components/SideBar/SideBar.svelte";
  import BottomNav from "$lib/components/SideBar/BottomNav.svelte";

  let showModal = false;

  let budgets = [
    {
      tipo: "Fijo",
      icon: "💸",
      categoria: "Entretenimiento",
      gastado: 300,
      limite: 1000,
    },
    {
      tipo: "Variable",
      icon: "🍔",
      categoria: "Comida",
      gastado: 500,
      limite: 800,
    },
  ];

  const currency = "PEN";
</script>

<!-- LAYOUT -->
<div class="bg-[#13161c] min-h-screen flex">
  <SideBar />

  <main
    class="panel-main flex-1 overflow-y-auto px-4 pt-3 md:px-10 md:pt-4 space-y-6 transition-all duration-300 pb-24 md:pb-10"
  >
    <!-- HEADER -->
    <header class="border-b border-gray-500 pb-3 w-full">
      <h1 class="text-2xl font-bold text-slate-100">Presupuestos</h1>
      <p class="text-sm text-gray-400 mt-1">
        Controla tus gastos con presupuestos inteligentes
      </p>
    </header>

    <!-- SEARCH + BUTTON -->
    <div class="flex flex-wrap items-center justify-between gap-3 mt-4">
      <div class="relative w-full sm:max-w-xs">
        <Search size={16} class="absolute left-3 top-2.5 text-gray-400" />
        <input
          placeholder="Buscar presupuestos..."
          class="w-full bg-[#13161c] border border-gray-500 rounded-lg pl-9 pr-3 py-2 text-sm
                 text-slate-100 placeholder-gray-500 focus:outline-none focus:ring-[#0ae98a] focus:border-[#0ae98a]"
        />
      </div>

      <button
        on:click={() => (showModal = true)}
        class="flex items-center gap-2 bg-[#0ae98a] hover:bg-[#09d67f] text-[#13161c] px-4 py-2 rounded-lg text-sm font-semibold"
      >
        <Plus size={16} /> Nuevo presupuesto
      </button>
    </div>

    <!-- EMPTY STATE -->
    {#if budgets.length === 0}
      <div
        class="flex flex-col items-center justify-center text-center py-20 bg-[#13161c] rounded-xl border border-dashed border-gray-500"
      >
        <h3 class="text-lg font-semibold text-slate-100">
          Aún no tienes presupuestos configurados
        </h3>
        <p class="text-sm text-gray-400 max-w-xs">
          Crea uno para empezar a controlar tus gastos.
        </p>
        <button
          class="mt-4 bg-[#0ae98a] hover:bg-[#09d67f] text-[#13161c]
                 px-4 py-2 rounded-lg text-sm font-semibold flex items-center gap-2"
        >
          <Plus size={16} /> Crear primer presupuesto
        </button>
      </div>
    {:else}
      <!-- BUDGETS LIST -->
      <section class="grid md:grid-cols-2 xl:grid-cols-3 gap-6">
        {#each budgets as b}
          <div
            class="bg-[#13161c] border border-gray-500 rounded-xl p-5 shadow-none transition hover:bg-[#1a1d24] relative"
          >
            <button
              class="absolute top-2 right-2 text-gray-400 hover:text-slate-100"
            >
              <MoreVertical size={16} />
            </button>

            <div class="flex items-center justify-between mb-4">
              <span
                class={`px-2 py-1 text-xs font-semibold rounded-full 
                  ${
                    b.tipo === "Fijo"
                      ? "bg-blue-900 text-blue-200"
                      : "bg-yellow-900 text-yellow-200"
                  }`}
              >
                {b.tipo}
              </span>
              <div class="text-2xl">{b.icon}</div>
            </div>

            <h3 class="text-lg font-semibold text-slate-100">
              {b.categoria}
            </h3>

            <!-- Progress Circle -->
            <div class="relative w-24 h-24 mx-auto my-4">
              <svg class="w-full h-full transform -rotate-90">
                <circle
                  cx="48"
                  cy="48"
                  r="40"
                  stroke="#2a2d33"
                  stroke-width="10"
                  fill="transparent"
                />
                <circle
                  cx="48"
                  cy="48"
                  r="40"
                  stroke={b.gastado / b.limite > 0.8 ? "#ef4444" : "#0ae98a"}
                  stroke-width="10"
                  fill="transparent"
                  stroke-dasharray="251"
                  stroke-dashoffset={(1 - b.gastado / b.limite) * 251}
                  stroke-linecap="round"
                />
              </svg>

              <div
                class="absolute inset-0 flex items-center justify-center
                          text-slate-100 text-sm font-semibold"
              >
                {Math.round((b.gastado / b.limite) * 100)}%
              </div>
            </div>

            <p class="text-sm text-gray-400 text-center">
              {currency}
              {b.gastado.toFixed(2)} gastado de {currency}
              {b.limite.toFixed(2)}
            </p>

            <p class="text-xs text-gray-500 text-center mt-1">
              Límite mensual: {currency}
              {b.limite.toFixed(2)}
            </p>

            <div class="mt-4 flex items-center justify-center gap-3">
              <button
                class="text-sm text-[#0ae98a] hover:text-[#09d67f] font-medium"
                >📈 Ver evolución</button
              >
              <button
                class="text-sm text-gray-400 hover:text-gray-300 font-medium"
                >🔁 Ver movimientos</button
              >
            </div>
          </div>
        {/each}
      </section>
    {/if}

    <!-- MODAL -->
    {#if showModal}
      <div
        class="fixed inset-0 bg-black/40 backdrop-blur-sm flex items-center justify-center z-50"
      >
        <div
          class="bg-[#13161c] w-full max-w-lg rounded-xl p-6 md:p-8 border border-gray-500 shadow-none"
        >
          <!-- Header -->
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-xl font-bold text-slate-100">
                Crear nuevo presupuesto
              </h2>
              <p class="text-sm text-gray-400">
                Define un límite para controlar tus gastos
              </p>
            </div>
            <button
              class="text-gray-400 hover:text-slate-100"
              on:click={() => (showModal = false)}
            >
              <X size={20} />
            </button>
          </div>

          <!-- Form -->
          <div class="space-y-4">
            <!-- Categoria -->
            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Categoría</label
              >
              <select
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100
                       rounded-lg px-3 py-2 text-sm"
              >
                <option selected disabled>Selecciona una categoría</option>
                <option>Comida</option>
                <option>Transporte</option>
                <option>Entretenimiento</option>
              </select>
            </div>

            <!-- Tipo -->
            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Tipo</label
              >
              <select
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100
                       rounded-lg px-3 py-2 text-sm"
              >
                <option>Fijo</option>
                <option>Variable</option>
              </select>
            </div>

            <!-- Límite -->
            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Límite</label
              >
              <div class="flex gap-2">
                <input
                  type="number"
                  placeholder="0.00"
                  class="flex-1 bg-[#13161c] border border-gray-500 text-slate-100
                         placeholder-gray-500 rounded-lg px-3 py-2 text-sm"
                />
                <select
                  class="bg-[#13161c] border border-gray-500 text-slate-100
                         rounded-lg px-3 py-2 text-sm"
                >
                  <option>PEN</option>
                  <option>USD</option>
                </select>
              </div>
            </div>

            <p class="text-xs text-gray-500">
              Define un monto máximo por categoría.
            </p>

            <!-- Buttons -->
            <div class="flex justify-end gap-2 pt-4">
              <button
                class="px-4 py-2 text-sm rounded-lg border border-gray-500 text-gray-400 hover:bg-[#1a1d24]"
                on:click={() => (showModal = false)}
              >
                Cancelar
              </button>

              <button
                class="px-4 py-2 text-sm bg-[#0ae98a] text-[#13161c] rounded-lg hover:bg-[#09d67f]"
                on:click={() => (showModal = false)}
              >
                Crear
              </button>
            </div>
          </div>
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
