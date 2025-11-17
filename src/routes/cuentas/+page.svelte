<script lang="ts">
  import {
    Plus,
    ChevronLeft,
    ChevronRight,
    X,
    MoreVertical,
    Search,
  } from "lucide-svelte";

  import SideBar from "$lib/components/SideBar/SideBar.svelte";
  import BottomNav from "$lib/components/SideBar/BottomNav.svelte";

  let showModal = false;

  let accounts = [
    { icon: "🏦", name: "BCP", balance: 1000.0, label: "Balance inicial" },
    { icon: "💰", name: "Efectivo", balance: 250.0, label: "Disponible" },
    { icon: "💳", name: "Yape", balance: 125.5, label: "Saldo actual" },
  ];

  const history = [
    {
      fecha: "11/11/2025",
      descripcion: "Depósito inicial",
      monto: "1,000.00",
      categoria: "Ingreso",
      cuenta: "BCP",
      origen: "Manual",
    },
  ];
</script>

<!-- LAYOUT -->
<div class="bg-[#13161c] min-h-screen flex">
  <SideBar />

  <main
    class="panel-main flex-1 overflow-y-auto px-4 pt-3 md:px-10 md:pt-4 space-y-6 transition-all duration-300 pb-24 md:pb-10"
  >
    <!-- HEADER -->
    <header
      class="w-full flex items-center justify-between mb-2 md:mb-3 border-b border-gray-500 pb-3"
    >
      <h1 class="text-2xl font-bold text-slate-100">Cuentas</h1>

      <button
        class="px-4 py-2 rounded-lg bg-[#0ae98a] text-[#13161c] text-sm font-semibold flex items-center gap-2 hover:bg-[#09d67f]"
        on:click={() => (showModal = true)}
      >
        <Plus size={16} /> Nueva cuenta
      </button>
    </header>

    <!-- Banner -->
    <div
      class="flex items-center justify-between rounded-xl px-4 py-3 bg-[#1a1d24] border border-gray-500 text-slate-100"
    >
      <p class="text-sm text-gray-400">
        <span class="font-semibold text-slate-100">Usa Pablo a otro nivel</span
        >, hazte Pro →
      </p>
    </div>

    <!-- Search -->
    <div class="relative max-w-md">
      <Search size={16} class="absolute left-3 top-2.5 text-gray-400" />
      <input
        placeholder="Buscar cuentas..."
        class="w-full bg-[#13161c] border border-gray-500 rounded-lg pl-9 pr-3 py-2 text-sm
               text-slate-100 placeholder-gray-500 focus:ring-[#0ae98a] focus:border-[#0ae98a] focus:outline-none"
      />
    </div>

    <!-- EMPTY STATE -->
    {#if accounts.length === 0}
      <div
        class="flex flex-col items-center justify-center text-center py-20 rounded-xl border border-dashed border-gray-500 bg-[#13161c]"
      >
        <div class="text-4xl mb-3">💳</div>
        <h3 class="text-lg font-semibold text-slate-100">
          Aún no tienes cuentas
        </h3>
        <p class="text-sm text-gray-400 max-w-xs">
          Crea tu primera cuenta para empezar a registrar tus movimientos
        </p>
        <button
          class="mt-4 px-4 py-2 rounded-lg bg-[#0ae98a] text-[#13161c] text-sm font-semibold flex items-center gap-2 hover:bg-[#09d67f]"
          on:click={() => (showModal = true)}
        >
          <Plus size={16} /> Crear cuenta
        </button>
      </div>
    {:else}
      <!-- SLIDER ACCOUNTS -->
      <section class="space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="text-lg font-semibold text-slate-100">Tus cuentas</h2>

          <div class="flex gap-2">
            <button
              class="p-2 border border-gray-500 rounded-lg text-slate-100 hover:bg-[#1a1d24]"
            >
              <ChevronLeft size={16} />
            </button>
            <button
              class="p-2 border border-gray-500 rounded-lg text-slate-100 hover:bg-[#1a1d24]"
            >
              <ChevronRight size={16} />
            </button>
          </div>
        </div>

        <div class="flex overflow-x-auto gap-4 pb-2">
          {#each accounts as acc}
            <div
              class="min-w-[220px] bg-[#13161c] border border-gray-500 rounded-xl p-5 transition shadow-none hover:bg-[#1a1d24] relative"
            >
              <button
                class="absolute top-2 right-2 text-gray-400 hover:text-slate-100"
              >
                <MoreVertical size={16} />
              </button>

              <div class="text-3xl mb-2">{acc.icon}</div>

              <h3 class="font-semibold text-slate-100">{acc.name}</h3>

              <p class="text-2xl font-bold text-[#0ae98a]">
                S/. {acc.balance.toFixed(2)}
              </p>

              <p class="text-xs text-gray-400">{acc.label}</p>
            </div>
          {/each}
        </div>
      </section>

      <!-- HISTORY TABLE -->
      <section
        class="rounded-xl border border-gray-500 bg-[#13161c] shadow-none"
      >
        <div class="px-4 py-3 border-b border-gray-500">
          <h3 class="text-slate-100 font-semibold">Historial de cuentas</h3>
        </div>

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
            {#each history as h}
              <tr
                class="border-b border-gray-500 hover:bg-[#1a1d24] transition"
              >
                <td class="px-4 py-3 text-slate-100">{h.fecha}</td>
                <td class="px-4 py-3 text-gray-400">{h.descripcion}</td>
                <td class="px-4 py-3 font-medium text-[#0ae98a]"
                  >S/. {h.monto}</td
                >
                <td class="px-4 py-3 text-gray-400">{h.categoria}</td>
                <td class="px-4 py-3 text-gray-400">{h.cuenta}</td>
                <td class="px-4 py-3 text-gray-400">{h.origen}</td>
              </tr>
            {/each}
          </tbody>
        </table>

        <div
          class="flex flex-wrap items-center justify-between px-4 py-3 text-sm text-gray-400 border-t border-gray-500"
        >
          <p>1 transacción</p>
          <span>Página 1 de 1</span>
        </div>
      </section>
    {/if}

    <!-- MODAL -->
    {#if showModal}
      <div
        class="fixed inset-0 bg-black/40 backdrop-blur-sm flex items-center justify-center z-50"
      >
        <div
          class="bg-[#13161c] w-full max-w-lg rounded-xl border border-gray-500 p-6 md:p-8 relative"
        >
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-xl font-bold text-slate-100">Nueva cuenta</h2>
              <p class="text-sm text-gray-400">
                Crea una nueva cuenta para organizar tus transacciones
              </p>
            </div>

            <button
              class="text-gray-400 hover:text-slate-100"
              on:click={() => (showModal = false)}
            >
              <X size={20} />
            </button>
          </div>

          <div class="space-y-4">
            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Ícono o emoji</label
              >
              <input
                maxlength="2"
                placeholder="💳"
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100 placeholder-gray-500 rounded-lg px-3 py-2 text-sm"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Nombre de la cuenta</label
              >
              <input
                placeholder="BCP, Efectivo, Yape..."
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100 placeholder-gray-500 rounded-lg px-3 py-2 text-sm"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Balance inicial</label
              >
              <input
                type="number"
                placeholder="0.00"
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100 placeholder-gray-500 rounded-lg px-3 py-2 text-sm"
              />
            </div>

            <div class="flex items-center gap-2">
              <input
                type="checkbox"
                class="w-4 h-4 text-[#0ae98a] bg-[#13161c] border-gray-500"
              />
              <label class="text-sm text-gray-400"
                >Crear transacción del saldo inicial</label
              >
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Moneda</label
              >
              <select
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100 placeholder-gray-500 rounded-lg px-3 py-2 text-sm"
              >
                <option>PEN</option>
                <option>USD</option>
              </select>
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Número de cuenta (opcional)</label
              >
              <input
                placeholder="XXXX-XXXX-XXXX"
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100 placeholder-gray-500 rounded-lg px-3 py-2 text-sm"
              />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-400 mb-1"
                >Tipo de cuenta (opcional)</label
              >
              <input
                placeholder="Ahorros, Corriente, etc."
                class="w-full bg-[#13161c] border border-gray-500 text-slate-100 placeholder-gray-500 rounded-lg px-3 py-2 text-sm"
              />
            </div>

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
                Crear cuenta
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
