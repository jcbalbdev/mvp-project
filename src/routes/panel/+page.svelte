<script lang="ts">
  import {
    Info,
    Plus,
    BarChart3,
    TrendingUp,
    TrendingDown,
    Circle,
    BookmarkCheck,
    Bookmark,
    Goal,
    CircleCheckBig,
  } from "lucide-svelte";

  import SideBar from "$lib/components/SideBar/SideBar.svelte";
  import BottomNav from "$lib/components/SideBar/BottomNav.svelte";

  /* ===================== ONBOARDING STEPS ===================== */
  const steps = [
    {
      title: "Conecta tu WhatsApp",
      desc: "Activa tu cuenta para registrar gastos desde mensajes.",
      done: true,
    },
    {
      title: "Crea tu primera cuenta",
      desc: "Agrega tu cuenta principal (ej. BCP, Yape, efectivo).",
      done: false,
    },
    {
      title: "Registra tu primera transacción",
      desc: "Empieza a registrar tus ingresos y gastos.",
      done: false,
    },
    {
      title: "Crea un presupuesto",
      desc: "Establece límites mensuales para tus gastos.",
      done: false,
    },
    {
      title: "Crea tu primera meta",
      desc: "Ahorra con propósito y mira tu progreso.",
      done: false,
    },
  ];

  const completed = steps.filter((s) => s.done).length;

  /* ===================== ACTIVITY STREAK ===================== */
  const activity = Array(30).fill(0);

  /* ===================== CATEGORIES ===================== */
  const categories = [
    { name: "Comida", color: "bg-red-500" },
    { name: "Transporte", color: "bg-yellow-500" },
    { name: "Entretenimiento", color: "bg-blue-500" },
    { name: "Hogar", color: "bg-green-500" },
    { name: "Salud", color: "bg-pink-500" },
  ];
</script>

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
      <h1 class="text-xl md:text-2xl font-bold text-slate-100 tracking-tight">
        Panel
      </h1>
    </header>

    <!-- ===================================================== -->
    <!-- ONBOARDING — estilo claro                             -->
    <!-- ===================================================== -->
    <!-- ===================================================== -->
    <!-- ONBOARDING — estilo oscuro premium sin artefactos      -->
    <!-- ===================================================== -->
    <section class="bg-[#13161c] rounded-2xl p-6 md:p-8 border border-gray-500">
      <div class="mb-6">
        <h2 class="text-xl font-semibold text-slate-100 tracking-tight">
          Usa Pablo a otro nivel
        </h2>
        <p class="text-sm text-gray-400 mt-1">
          Completa estos pasos para aprovechar al máximo tu experiencia.
        </p>
      </div>

      <!-- Progress bar -->
      <div
        class="w-full h-[3px] bg-slate-100/20 rounded-full overflow-hidden mb-6"
      >
        <div
          class="h-full bg-[#0ae98a] transition-all duration-500"
          style={`width: ${(completed / steps.length) * 100}%`}
        ></div>
      </div>

      <!-- Lista sin rayas diagonales -->
      <div class="divide-y divide-[#1c1f26]">
        {#each steps as step}
          <div class="group flex items-start gap-4 py-5">
            <!-- Icono -->
            <div class="mt-1 shrink-0">
              {#if step.done}
                <BookmarkCheck
                  size={24}
                  class="text-[#0ae98a] transition group-hover:scale-[1.10]"
                />
              {:else}
                <Bookmark
                  size={24}
                  class="text-slate-100 transition group-hover:scale-[1.10]"
                />
              {/if}
            </div>

            <!-- Contenido -->
            <div class="flex-1">
              <h3 class="font-medium text-slate-100 text-[15px]">
                {step.title}
              </h3>

              <p class="text-sm text-gray-400 mt-1 leading-snug">
                {step.desc}
              </p>

              <button
                class={`mt-3 inline-flex items-center gap-1.5 text-xs font-medium px-3 py-1.5 rounded-full transition
              ${
                step.done
                  ? "text-[#0ae98a]"
                  : "bg-[#0ae98a] text-black hover:bg-[#0be27f]"
              }`}
              >
                <Plus
                  size={13}
                  class={step.done ? "text-[#0ae98a]" : "text-black"}
                />
                {step.done ? "Completado" : "Empezar"}
              </button>
            </div>
          </div>
        {/each}
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- RACHA + METAS (modo claro)                           -->
    <!-- ===================================================== -->
    <section class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- Racha -->
      <div
        class="bg-[#13161c] rounded-2xl border border-gray-500 p-6 space-y-4"
      >
        <div class="flex items-center justify-between">
          <h3 class="text-slate-100 font-semibold">Racha</h3>
          <Info size={16} class="text-slate-100" />
        </div>

        <p class="text-sm text-gray-400 leading-snug">
          En los últimos 30 días tienes <span
            class="text-[#0ae98a] font-semibold">0</span
          >
          transacciones y una racha máxima de
          <span class="text-[#0ae98a] font-semibold">0 días.</span>
        </p>

        <div class="flex gap-1 mt-2 overflow-hidden">
          {#each activity as _}
            <div class="w-4 h-4 rounded-md bg-gray-300"></div>
          {/each}
        </div>

        <div class="flex justify-between text-xs text-gray-400 mt-1">
          <span>Hace 30 días</span>
          <span>Hoy</span>
        </div>
      </div>

      <!-- Metas -->
      <div
        class="bg-[#13161c] rounded-2xl border border-gray-500 p-6 space-y-6"
      >
        <div class="flex items-center justify-between">
          <h3 class="text-slate-100 font-semibold flex items-center gap-2">
            <div class="w-6 h-6 rounded-full flex items-center justify-center">
              <Goal
                size={24}
                class="text-[#0ae98a] transition group-hover:scale-[1.10]"
              />
            </div>
            Metas
          </h3>

          <Info size={16} class="text-gray-100" />
        </div>

        <div class="flex justify-center mt-4">
          <div
            class="w-12 h-12 rounded-full bg-[#0ae98a] flex items-center justify-center"
          >
            <Goal
              size={24}
              class="text-black transition group-hover:scale-[1.10]"
            />
          </div>
        </div>

        <p
          class="text-center text-gray-400 text-sm leading-snug max-w-sm mx-auto"
        >
          Crea metas para seguir tu progreso y alcanzar lo que te propones.
        </p>

        <div class="flex justify-center">
          <button
            class="px-4 py-2 rounded-md bg-[#0ae98a] text-black font-medium text-sm hover:bg-[#0be27f] transition"
          >
            + Crear meta
          </button>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- EVOLUCIÓN + CATEGORÍAS — FULL WIDTH                   -->
    <!-- ===================================================== -->
    <section class="space-y-6">
      <!-- Evolución -->
      <div
        class="bg-[#13161c] rounded-2xl border border-gray-500 p-6 space-y-6 w-full"
      >
        <div class="flex items-center justify-between flex-wrap gap-4">
          <div>
            <h3 class="text-slate-100 font-semibold text-lg">
              Evolución de tus finanzas
            </h3>
            <p class="text-sm text-gray-400 mt-1">
              Resumen unificado en Dólares (USD)
            </p>
          </div>

          <div class="flex items-center gap-2">
            <select
              class="px-3 py-1.5 border border-gray-500 rounded-md text-slate-100 text-sm bg-[#13161c]"
            >
              <option>USD</option>
              <option>PEN</option>
            </select>

            <button
              class="px-3 py-1.5 rounded-md bg-[#13161c] text-slate-100 text-xs border border-gray-500"
              >3 meses</button
            >
            <button
              class="px-3 py-1.5 rounded-md bg-[#13161c] text-slate-100 text-xs border border-gray-500"
              >6 meses</button
            >
            <button
              class="px-3 py-1.5 rounded-md bg-[#0ae98a] text-[#13161c] text-xs border border-[#0ae98a]"
              >12 meses</button
            >
          </div>
        </div>

        <div class="text-right text-gray-400 text-xs">Jun 25 – Nov 25</div>

        <div class="grid md:grid-cols-3 gap-6">
          <div
            class="bg-[#13161c] border border-gray-500 rounded-xl p-5 flex flex-col gap-4"
          >
            <div>
              <h4 class="text-sm text-slate-100">Ingresos</h4>
              <p class="text-2xl font-semibold text-[#0ae98a] mt-1">US$ 0,00</p>
            </div>
            <div class="h-0.5 bg-[#0ae98a] rounded-full"></div>
            <div class="text-xs text-gray-400 text-center">Jun 25 – Nov 25</div>
          </div>

          <div
            class="bg-[#13161c] border border-gray-500 rounded-xl p-5 flex flex-col gap-4"
          >
            <div>
              <h4 class="text-sm text-slate-100">Gastos</h4>
              <p class="text-2xl font-semibold text-[#0ae98a] mt-1">US$ 0,00</p>
            </div>
            <div class="h-0.5 bg-[#0ae98a] rounded-full"></div>
            <div class="text-xs text-gray-400 text-center">Jun 25 – Nov 25</div>
          </div>

          <div
            class="bg-[#13161c] border border-gray-500 rounded-xl p-5 flex flex-col gap-4"
          >
            <div>
              <h4 class="text-sm text-slate-100">Balance</h4>
              <p class="text-2xl font-semibold text-[#0ae98a] mt-1">US$ 0,00</p>
            </div>
            <div class="h-0.5 bg-[#0ae98a] rounded-full"></div>
            <div class="text-xs text-gray-400 text-center">Jun 25 – Nov 25</div>
          </div>
        </div>
      </div>

      <!-- Categorías -->
      <!-- <div
        class="bg-white rounded-2xl border border-gray-200 p-6 space-y-6 w-full"
      >
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h3 class="font-semibold text-gray-900 text-lg">Categorías</h3>
            <p class="text-sm text-gray-500">Gastos por categoría</p>
          </div>

          <div class="flex items-center gap-2 text-sm text-gray-600">
            <select
              class="border border-gray-300 rounded-lg px-2 py-1 bg-white text-gray-700"
            >
              <option>PEN</option>
              <option>USD</option>
            </select>

            <input
              type="date"
              class="border border-gray-300 rounded-lg px-2 py-1 text-gray-700"
            />
            <input
              type="date"
              class="border border-gray-300 rounded-lg px-2 py-1 text-gray-700"
            />
          </div>
        </div>

        <div class="grid md:grid-cols-2 gap-6">
          <ul class="space-y-3">
            {#each categories as cat}
              <li class="flex items-center gap-3">
                <div class={`w-3.5 h-3.5 rounded-full ${cat.color}`}></div>
                <span class="text-sm text-gray-700">{cat.name}</span>
              </li>
            {/each}
          </ul>

          <div class="flex items-center justify-center">
            <div class="relative w-32 h-32">
              <div
                class="absolute inset-0 rounded-full border-10 border-gray-200"
              ></div>
              <div
                class="absolute inset-0 rounded-full border-10 border-blue-500 border-t-transparent"
              ></div>
            </div>
          </div>
        </div>

        <div class="flex justify-between text-xs md:text-sm text-gray-500">
          <span>Total: S/. 1,700</span>
          <span>10 transacciones</span>
        </div>
      </div> -->
    </section>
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
