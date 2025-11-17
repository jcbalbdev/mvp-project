<script lang="ts">
  import {
    Info,
    CheckCircle,
    Plus,
    BarChart3,
    TrendingUp,
    TrendingDown,
  } from "lucide-svelte";
  import SideBar from "$lib/components/SideBar/SideBar.svelte";

  // Panel data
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

  const categories = [
    { name: "Comida", color: "bg-red-500" },
    { name: "Transporte", color: "bg-yellow-500" },
    { name: "Entretenimiento", color: "bg-blue-500" },
    { name: "Hogar", color: "bg-green-500" },
    { name: "Salud", color: "bg-pink-500" },
  ];
</script>

<!-- ============ LAYOUT GENERAL ============ -->
<div class="flex min-h-screen bg-[#13161c]">
  <!-- ================= SIDEBAR ================= -->
  <SideBar />

  <!-- ================= PANEL CONTENT ================= -->
  <main
    class="panel-main flex-1 overflow-y-auto px-4 pt-3 md:px-10 md:pt-4 space-y-6 transition-all duration-300 pb-24 md:pb-10"
  >
    <!-- HEADER -->
    <header class="flex items-center justify-between mb-6">
      <h1 class="text-2xl font-bold text-gray-800 tracking-tight">Panel</h1>
    </header>

    <!-- ONBOARDING SECTION -->
    <section
      class="bg-white rounded-2xl shadow-sm p-6 md:p-8 space-y-6 border border-gray-100"
    >
      <div>
        <h2 class="text-xl font-semibold text-gray-800">
          Usa Gasti a otro nivel
        </h2>
        <p class="text-sm text-gray-500">
          Completa estos pasos para aprovechar todas las funciones.
        </p>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-5">
        {#each steps as step, i}
          <div
            class="flex flex-col justify-between border border-gray-200 rounded-xl p-5 hover:shadow-md hover:border-gray-300 transition"
          >
            <div class="flex items-start gap-3">
              {#if step.done}
                <CheckCircle class="text-green-500 mt-1 shrink-0" size={20} />
              {:else}
                <div
                  class="w-6 h-6 flex items-center justify-center bg-gray-100 rounded-full text-xs text-gray-500 font-medium"
                >
                  {i + 1}
                </div>
              {/if}
              <div>
                <h3 class="font-medium text-gray-800">{step.title}</h3>
                <p class="text-sm text-gray-500 mt-1 leading-snug">
                  {step.desc}
                </p>
              </div>
            </div>
            <button
              class="mt-4 inline-flex items-center justify-center gap-2 text-sm font-medium text-blue-600 hover:text-blue-700"
            >
              <Plus size={14} />
              {step.done ? "Completado" : "Empezar"}
            </button>
          </div>
        {/each}
      </div>
    </section>

    <!-- ANALYTICS SECTION -->
    <section class="grid lg:grid-cols-2 xl:grid-cols-3 gap-6">
      <!-- Activity Streak -->
      <div
        class="bg-white rounded-2xl shadow-sm p-6 border border-gray-100 space-y-3"
      >
        <div class="flex items-center justify-between">
          <h3 class="font-semibold text-gray-800">Racha</h3>
          <Info size={16} class="text-gray-400" />
        </div>
        <p class="text-sm text-gray-500">En los últimos 30 días...</p>
        <div class="grid grid-cols-10 gap-1 mt-3">
          {#each Array(30) as _, i}
            <div
              class={`w-4 h-4 rounded-sm ${
                i % 4 === 0 ? "bg-blue-500" : "bg-gray-200"
              }`}
            ></div>
          {/each}
        </div>
      </div>

      <!-- Goals -->
      <div
        class="bg-white rounded-2xl shadow-sm p-6 border border-gray-100 space-y-3"
      >
        <div class="flex items-center justify-between">
          <h3 class="font-semibold text-gray-800">Metas</h3>
          <Info size={16} class="text-gray-400" />
        </div>
        <div class="text-sm text-red-500 bg-red-50 px-3 py-2 rounded-lg">
          Todas tus metas están vencidas
        </div>
        <div class="h-3 bg-gray-200 rounded-full overflow-hidden">
          <div class="h-full bg-blue-500 w-[40%]"></div>
        </div>
        <div class="flex justify-between text-sm text-gray-500">
          <span>Ahorrado: S/.400</span>
          <span>Objetivo: S/.1,000</span>
        </div>
      </div>

      <!-- Finance Evolution -->
      <div
        class="bg-white rounded-2xl shadow-sm border border-gray-100 p-6 col-span-full xl:col-span-2 space-y-6"
      >
        <div class="flex flex-wrap items-center justify-between gap-3">
          <h3 class="font-semibold text-gray-800">Evolución de tus finanzas</h3>
          <div class="flex items-center gap-2 text-sm text-gray-600">
            <select class="border rounded-lg px-2 py-1">
              <option>PEN</option>
              <option>USD</option>
            </select>
            <select class="border rounded-lg px-2 py-1">
              <option>3m</option>
              <option>6m</option>
              <option>12m</option>
            </select>
          </div>
        </div>

        <div class="grid sm:grid-cols-3 gap-4">
          <div class="p-4 border rounded-xl hover:shadow-sm">
            <div class="flex items-center gap-2">
              <BarChart3 class="text-green-500" size={18} />
              <h4 class="font-medium text-gray-700">Ingresos</h4>
            </div>
            <p class="text-2xl font-semibold mt-1 text-gray-800">S/. 2,500</p>
            <div class="h-16 bg-green-100 rounded-lg mt-2"></div>
          </div>

          <div class="p-4 border rounded-xl hover:shadow-sm">
            <div class="flex items-center gap-2">
              <TrendingDown class="text-red-500" size={18} />
              <h4 class="font-medium text-gray-700">Gastos</h4>
            </div>
            <p class="text-2xl font-semibold mt-1 text-gray-800">S/. 1,700</p>
            <div class="h-16 bg-red-100 rounded-lg mt-2"></div>
          </div>

          <div class="p-4 border rounded-xl hover:shadow-sm">
            <div class="flex items-center gap-2">
              <TrendingUp class="text-blue-500" size={18} />
              <h4 class="font-medium text-gray-700">Balance</h4>
            </div>
            <p class="text-2xl font-semibold mt-1 text-gray-800">S/. 800</p>
            <div class="h-16 bg-blue-100 rounded-lg mt-2"></div>
          </div>
        </div>
      </div>

      <!-- Categories -->
      <div
        class="bg-white rounded-2xl shadow-sm border border-gray-100 p-6 col-span-full space-y-6"
      >
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h3 class="font-semibold text-gray-800">Categorías</h3>
            <p class="text-sm text-gray-500">Gastos por categoría</p>
          </div>
          <div class="flex items-center gap-2 text-sm text-gray-600">
            <select class="border rounded-lg px-2 py-1">
              <option>PEN</option>
              <option>USD</option>
            </select>
            <input
              type="date"
              class="border rounded-lg px-2 py-1 text-gray-600"
            />
            <input
              type="date"
              class="border rounded-lg px-2 py-1 text-gray-600"
            />
          </div>
        </div>

        <div class="grid md:grid-cols-2 gap-4">
          <ul class="space-y-2">
            {#each categories as cat}
              <li class="flex items-center gap-3">
                <div class={`w-3 h-3 rounded-full ${cat.color}`}></div>
                <span class="text-sm text-gray-700">{cat.name}</span>
              </li>
            {/each}
          </ul>

          <div class="flex items-center justify-center">
            <div
              class="w-32 h-32 rounded-full border-[10px] border-blue-500 border-t-transparent animate-spin-slow"
            ></div>
          </div>
        </div>

        <div class="flex justify-between text-sm text-gray-600">
          <span>Total: S/. 1,700</span>
          <span>10 transacciones</span>
        </div>
      </div>
    </section>
  </main>
</div>

<style>
  @keyframes spin-slow {
    from {
      transform: rotate(0deg);
    }
    to {
      transform: rotate(360deg);
    }
  }
  .animate-spin-slow {
    animation: spin-slow 8s linear infinite;
  }
</style>
