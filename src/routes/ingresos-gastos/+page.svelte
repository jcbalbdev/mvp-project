<script lang="ts">
  import SideBar from "$lib/components/SideBar/SideBar.svelte";
  import {
    Plus,
    Filter,
    Settings,
    ChevronLeft,
    ChevronRight,
    Search,
    X,
    Calendar,
    Tags,
    DollarSign,
  } from "lucide-svelte";

  let showNewTransaction = false;
  let showManageCategories = false;

  const transactions = [
    {
      fecha: "01/11/2025",
      descripcion: "Netflix",
      monto: -21,
      categoria: "🎮 Entretenimiento",
      cuenta: "BCP",
      origen: "Manual",
    },
    {
      fecha: "03/11/2025",
      descripcion: "Salario",
      monto: 2500,
      categoria: "💼 Ingreso",
      cuenta: "BCP",
      origen: "Transferencia",
    },
  ];

  const currency = "PEN";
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
    <!-- HEADER -->
    <header
      class="w-full flex items-center justify-between mb-2 md:mb-3 border-b border-gray-500 pb-3"
    >
      <h1 class="text-2xl font-bold text-slate-100">Transacciones</h1>
      <!-- #10b981, #06b6d4 -->
      <button
        class="bg-[#0ae98a] hover:bg-linear-to-r hover:from-[#10b981] hover:to-[#06b6d4] text-[#13161c]
               text-sm font-semibold px-4 py-2 rounded-lg flex items-center gap-2 transition-colors duration-500 ease-in-out"
        on:click={() => (showNewTransaction = true)}
      >
        <Plus size={16} /> Nueva transacción
      </button>
    </header>

    <!-- FILTER ACTIONS -->
    <section
      class="flex flex-wrap items-center justify-between gap-4
             bg-[#13161c] border border-gray-500 rounded-xl p-4 shadow-none"
    >
      <p class="text-sm text-gray-400">
        Fecha está entre
        <span class="text-slate-100 font-medium">01/11/2025</span> →
        <span class="text-slate-100 font-medium">30/11/2025</span>
      </p>

      <div class="flex items-center gap-3">
        <button
          class="text-sm text-gray-400 border border-gray-500
                 rounded-lg px-3 py-1.5 hover:bg-[#1a1d24]"
        >
          Agregar filtro
        </button>

        <select
          class="text-sm bg-[#13161c] border border-gray-500
                 rounded-lg px-3 py-1.5 text-slate-100"
        >
          <option>PEN</option>
          <option>USD</option>
        </select>
      </div>
    </section>

    <!-- QUICK ACTIONS -->
    <div class="flex flex-wrap items-center gap-3">
      <button
        class="flex items-center gap-2 text-sm text-gray-400 border border-gray-500
               rounded-lg px-3 py-1.5 hover:bg-[#1a1d24]"
      >
        <Search size={14} class="text-gray-400" /> Buscar
      </button>

      <button
        class="flex items-center gap-2 text-sm text-gray-400 border border-gray-500
               rounded-lg px-3 py-1.5 hover:bg-[#1a1d24]"
      >
        <Filter size={14} class="text-gray-400" /> Filtros
      </button>

      <button
        class="flex items-center gap-2 text-sm text-gray-400 border border-gray-500
               rounded-lg px-3 py-1.5 hover:bg-[#1a1d24]"
      >
        <Settings size={14} class="text-gray-400" /> Configuración
      </button>
    </div>

    <!-- BALANCE OVERVIEW -->
    <section class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4">
      <div
        class="bg-[#13161c] border border-gray-500 rounded-xl p-5 text-center shadow-none"
      >
        <p class="text-sm text-gray-400">Balance total</p>
        <h3 class="text-2xl font-bold text-slate-100 mt-1">S/. 2,479.00</h3>
      </div>

      <div
        class="bg-[#13161c] border border-gray-500 rounded-xl p-5 text-center shadow-none"
      >
        <p class="text-sm text-gray-400">Gastos</p>
        <h3 class="text-2xl font-bold text-red-400 mt-1">-S/. 21.00</h3>
      </div>

      <div
        class="bg-[#13161c] border border-gray-500 rounded-xl p-5 text-center shadow-none"
      >
        <p class="text-sm text-gray-400">Ingresos</p>
        <h3 class="text-2xl font-bold text-[#0ae98a] mt-1">S/. 2,500.00</h3>
      </div>

      <div
        class="bg-[#13161c] border border-gray-500 rounded-xl p-5 text-center shadow-none"
      >
        <p class="text-sm text-gray-400">Categoría top</p>
        <h3 class="text-lg font-semibold text-slate-100 mt-1">
          🎮 Entretenimiento
        </h3>
      </div>
    </section>

    <!-- TRANSACTIONS TABLE -->
    <section
      class="bg-[#13161c] border border-gray-500 rounded-xl shadow-none mt-4"
    >
      <table class="min-w-full text-sm text-gray-400">
        <thead class="border-b border-gray-500 text-gray-400">
          <tr>
            <th class="text-left px-4 py-3">Fecha</th>
            <th class="text-left px-4 py-3">Descripción</th>
            <th class="text-left px-4 py-3">Monto</th>
            <th class="text-left px-4 py-3">Categoría</th>
            <th class="text-left px-4 py-3">Cuenta</th>
            <th class="text-left px-4 py-3">Origen</th>
          </tr>
        </thead>

        <tbody>
          {#each transactions as t}
            <tr class="border-b border-gray-500 hover:bg-[#1a1d24] transition">
              <td class="px-4 py-3 text-slate-100">{t.fecha}</td>
              <td class="px-4 py-3 text-gray-400">{t.descripcion}</td>

              <td
                class={`px-4 py-3 font-medium ${
                  t.monto < 0 ? "text-red-400" : "text-[#0ae98a]"
                }`}
              >
                {t.monto < 0 ? "-S/." : "+S/."}{Math.abs(t.monto).toFixed(2)}
              </td>

              <td class="px-4 py-3 text-gray-400">{t.categoria}</td>
              <td class="px-4 py-3 text-gray-400">{t.cuenta}</td>
              <td class="px-4 py-3 text-gray-400">{t.origen}</td>
            </tr>
          {/each}
        </tbody>
      </table>

      <!-- FOOTER -->
      <div
        class="flex flex-wrap items-center justify-between px-4 py-3 text-sm text-gray-400 border-t border-gray-500"
      >
        <p>2 transacciones</p>

        <div class="flex items-center gap-2">
          <button
            class="flex items-center gap-1 px-3 py-1 rounded-md
                   border border-gray-500 text-gray-400 hover:bg-[#1a1d24]"
          >
            <ChevronLeft size={14} /> Anterior
          </button>

          <span class="text-gray-500">Página 1 de 1</span>

          <button
            class="flex items-center gap-1 px-3 py-1 rounded-md
                   border border-gray-500 text-gray-400 hover:bg-[#1a1d24]"
          >
            Siguiente <ChevronRight size={14} />
          </button>
        </div>
      </div>
    </section>

    <!-- MODAL NUEVA TRANSACCIÓN -->
    {#if showNewTransaction}
      <div
        class="fixed inset-0 bg-black/40 backdrop-blur-sm flex items-center justify-center z-50"
      >
        <div
          class="bg-[#13161c] w-full max-w-lg border border-gray-500 rounded-xl p-6 md:p-8 shadow-none"
        >
          <!-- Header -->
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-xl font-bold text-slate-100">
                Nueva Transacción
              </h2>
              <p class="text-sm text-gray-400">
                Agrega una nueva transacción o inversión a tu cuenta.
              </p>
            </div>

            <button
              on:click={() => (showNewTransaction = false)}
              class="text-gray-400 hover:text-slate-100"
            >
              <X size={20} />
            </button>
          </div>

          <!-- Form -->
          <div class="space-y-4">
            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Fecha</label
              >
              <input
                type="date"
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100
                       rounded-lg px-3 py-2 text-sm placeholder-gray-500"
              />
            </div>

            <div>
              <label class="text-sm font-medium text-gray-400 mb-1 block"
                >Descripción</label
              >
              <input
                type="text"
                placeholder="Ej. Compra en supermercado"
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100
                       rounded-lg px-3 py-2 text-sm placeholder-gray-500"
              />
            </div>

            <div class="flex gap-2">
              <input
                type="number"
                placeholder="Monto"
                class="flex-1 bg-[#13161c] border border-gray-500 text-slate-100
                       rounded-lg px-3 py-2 text-sm placeholder-gray-500"
              />

              <select
                class="bg-[#13161c] border border-gray-500 text-slate-100
                       rounded-lg px-3 py-2 text-sm"
              >
                <option>PEN</option>
                <option>USD</option>
              </select>
            </div>

            <div class="flex gap-2">
              <select
                class="flex-1 bg-[#13161c] border border-gray-500 text-slate-100
                       rounded-lg px-3 py-2 text-sm"
              >
                <option disabled selected>Categoría</option>
                <option>Comida</option>
                <option>Transporte</option>
              </select>

              <input
                type="text"
                placeholder="Etiquetas"
                class="flex-1 bg-[#13161c] border border-gray-500 text-slate-100
                       rounded-lg px-3 py-2 text-sm placeholder-gray-500"
              />
            </div>

            <div class="flex items-center gap-2">
              <input type="checkbox" class="w-4 h-4 text-[#0ae98a]" />
              <label class="text-sm text-gray-400">Transacción recurrente</label
              >
            </div>

            <select
              class="w-full bg-[#13161c] border border-gray-500 text-slate-100
                     rounded-lg px-3 py-2 text-sm"
            >
              <option disabled selected>Cuenta</option>
              <option>BCP</option>
              <option>Yape</option>
            </select>

            <div class="flex justify-end gap-2 pt-4">
              <button
                class="px-4 py-2 text-sm rounded-lg border border-gray-500
                       text-gray-400 hover:bg-[#1a1d24]"
                on:click={() => (showNewTransaction = false)}
              >
                Cancelar
              </button>

              <button
                class="px-4 py-2 text-sm bg-[#0ae98a] text-[#13161c]
                       rounded-lg hover:bg-[#09d67f]"
                on:click={() => (showNewTransaction = false)}
              >
                Guardar
              </button>
            </div>
          </div>
        </div>
      </div>
    {/if}

    <!-- MODAL CATEGORÍAS -->
    {#if showManageCategories}
      <div
        class="fixed inset-0 bg-black/40 backdrop-blur-sm flex items-center justify-center z-50"
      >
        <div
          class="bg-[#13161c] max-w-2xl w-full border border-gray-500 rounded-xl p-6 md:p-8 shadow-none"
        >
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-xl font-bold text-slate-100">
                Administrar Categorías
              </h2>
              <p class="text-sm text-gray-400">
                Organiza tus categorías personalizadas para mejorar la gestión
                de transacciones.
              </p>
            </div>

            <button
              on:click={() => (showManageCategories = false)}
              class="text-gray-400 hover:text-slate-100"
            >
              <X size={20} />
            </button>
          </div>

          <div class="mb-4 flex items-center gap-3">
            <input
              type="text"
              placeholder="Buscar por nombre o emoji"
              class="flex-1 bg-[#13161c] border border-gray-500 text-slate-100
                     rounded-lg px-3 py-2 text-sm placeholder-gray-500"
            />

            <button
              class="bg-[#0ae98a] text-[#13161c] hover:bg-[#09d67f]
                     text-sm px-4 py-2 rounded-lg font-semibold"
            >
              + Crear Categoría
            </button>
          </div>

          <div class="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-5 gap-3">
            {#each ["🍔 Comida", "🚗 Transporte", "🎮 Entretenimiento", "🏠 Hogar", "💼 Ingreso"] as cat}
              <div
                class="border border-gray-500 rounded-lg px-3 py-2 text-center
                       text-sm text-gray-400 hover:bg-[#1a1d24] cursor-pointer"
              >
                {cat}
              </div>
            {/each}
          </div>
        </div>
      </div>
    {/if}
  </main>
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
