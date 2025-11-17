<script lang="ts">
  import SideBar from "$lib/components/SideBar/SideBar.svelte";
  import { Check, DollarSign, CreditCard } from "lucide-svelte";

  let billing = "monthly";
  let currency = "USD";

  const prices = {
    USD: {
      pro: { monthly: 10, yearly: 100 },
      premium: { monthly: 20, yearly: 200 },
    },
    PEN: {
      pro: { monthly: 38, yearly: 380 },
      premium: { monthly: 76, yearly: 760 },
    },
  };

  function formatPrice(plan) {
    const val = prices[currency][plan][billing];
    return billing === "yearly"
      ? `${currency === "USD" ? "$" : "S/."}${val}`
      : `${currency === "USD" ? "$" : "S/."}${val}/mes`;
  }

  const featuresFree = [
    "Hasta 20 transacciones mensuales",
    "Soporte por correo",
    "Acceso a IA básica",
    "1 cuenta conectada",
    "Visualización de gráficos básicos",
    "Historial limitado a 30 días",
    "Hasta 3 transacciones recurrentes",
    "Presupuestos fijos básicos",
    "1 meta activa",
    "Reportes mensuales PDF",
    "Educación financiera básica",
    "Seguridad en la nube",
    "Acceso web y WhatsApp",
    "Actualizaciones automáticas",
    "Sin costo para siempre",
  ];

  const featuresPro = [
    "Transacciones ilimitadas",
    "Soporte prioritario",
    "IA avanzada para análisis de gastos",
    "Hasta 5 cuentas conectadas",
    "Gráficos interactivos",
    "Historial ilimitado",
    "Transacciones recurrentes avanzadas",
    "Presupuestos variables y fijos",
    "Hasta 5 metas activas",
    "Reportes avanzados (PDF/Excel)",
    "Educación financiera PRO",
    "Seguridad premium en la nube",
    "Acceso completo por WhatsApp",
    "Integraciones externas (Bancos/API)",
    "Control multiusuario",
  ];

  const featuresPremium = [
    "Todo lo del plan PRO",
    "Acceso ilimitado a IA personalizada",
    "Gestión de equipos y roles",
    "Integración con contabilidad (QuickBooks, Xero)",
    "Soporte 24/7 humano + IA",
    "Metas y presupuestos ilimitados",
    "Transacciones internacionales",
    "Historial financiero sin límites",
    "Automatización total con API",
    "Control empresarial de gastos",
    "Exportación avanzada a Excel y PowerBI",
    "Integraciones exclusivas",
    "Alertas inteligentes por WhatsApp",
    "Acceso anticipado a nuevas funciones",
    "Sesiones mensuales de mentoría financiera",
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
    <!-- HEADER -->
    <header
      class="w-full flex items-center justify-between mb-2 md:mb-3 border-b border-gray-500 pb-3"
    >
      <h1 class="text-2xl font-bold text-slate-100">Facturación</h1>
    </header>

    <!-- INTRO -->
    <section class="text-center space-y-3">
      <h2 class="text-2xl font-semibold text-slate-100">
        Planes de suscripción
      </h2>
      <p class="text-sm text-gray-400">
        Elige el plan que mejor se adapte a tus necesidades
      </p>

      <!-- TOGGLES -->
      <div class="flex flex-wrap justify-center items-center gap-6 mt-6">
        <!-- Billing -->
        <div
          class="flex gap-2 bg-[#1a1d24] border border-gray-500 rounded-lg p-1"
        >
          <button
            class={`cursor-pointer px-4 py-1.5 text-sm font-medium rounded-md ${
              billing === "monthly"
                ? "bg-[#0ae98a] text-[#13161c]"
                : "text-gray-400 hover:bg-[#1f222a]"
            }`}
            on:click={() => (billing = "monthly")}
          >
            Mensual
          </button>

          <button
            class={`cursor-pointer px-4 py-1.5 text-sm font-medium rounded-md ${
              billing === "yearly"
                ? "bg-[#0ae98a] text-[#13161c]"
                : "text-gray-400 hover:bg-[#1f222a]"
            }`}
            on:click={() => (billing = "yearly")}
          >
            Anual
          </button>
        </div>

        <!-- Currency -->
        <div class="flex items-center gap-2">
          <span class="text-sm text-gray-400">Moneda:</span>

          <div
            class="flex items-center gap-2 bg-[#0ae98a] border border-[#0ae98a] rounded-lg px-3 py-1 cursor-pointer text-[#13161c] font-semibold hover:bg-[#09d67f]"
            on:click={() => (currency = currency === "USD" ? "PEN" : "USD")}
          >
            <DollarSign size={14} class="text-[#13161c]" />
            <span class="text-sm">{currency}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- PLANES -->
    <section class="grid lg:grid-cols-3 gap-6">
      <!-- FREE PLAN -->
      <div
        class="bg-[#13161c] border border-gray-500 rounded-xl p-6 shadow-none space-y-3"
      >
        <h3 class="text-lg font-semibold text-slate-100">Plan gratuito</h3>
        <p class="text-sm text-gray-400">Empieza de a poco...</p>

        <div>
          <h4 class="text-3xl font-bold text-[#0ae98a]">Gratis</h4>
          <p class="text-xs text-gray-500">para siempre</p>
        </div>

        <ul class="mt-6 space-y-2 text-sm text-gray-400">
          {#each featuresFree as f}
            <li class="flex items-start gap-2">
              <Check size={14} class="text-[#0ae98a] mt-0.5" />
              {f}
            </li>
          {/each}
        </ul>
      </div>

      <!-- PRO PLAN -->
      <div
        class="bg-[#13161c] border border-gray-500 rounded-xl p-6 shadow-none relative space-y-3"
      >
        {#if billing === "yearly"}
          <span
            class="absolute -top-3 right-3 bg-[#0ae98a] text-[#13161c] text-xs px-2 py-0.5 rounded-full border border-gray-500"
          >
            2 meses gratis
          </span>
        {/if}

        <h3 class="text-lg font-semibold text-slate-100">Plan PRO</h3>
        <p class="text-sm text-gray-400">Más poder para tus finanzas</p>

        <div>
          <h4 class="text-3xl font-bold text-[#0ae98a]">
            {formatPrice("pro")}
          </h4>

          {#if billing === "yearly"}
            <p class="text-xs text-gray-500">
              Equivale a {currency === "USD" ? "$" : "S/."}{prices[currency].pro
                .monthly}/mes
            </p>
          {/if}
        </div>

        <ul class="mt-6 space-y-2 text-sm text-gray-400">
          {#each featuresPro as f}
            <li class="flex items-start gap-2">
              <Check size={14} class="text-[#0ae98a] mt-0.5" />
              {f}
            </li>
          {/each}
        </ul>

        <button
          class="w-full mt-6 flex items-center justify-center gap-2 bg-[#0ae98a] text-[#13161c] rounded-lg py-2 text-sm font-semibold hover:bg-[#09d67f]"
        >
          <CreditCard size={14} /> Suscribirme con Stripe
        </button>
      </div>

      <!-- PREMIUM PLAN -->
      <div
        class="bg-[#13161c] border border-gray-500 rounded-xl p-6 shadow-none space-y-3 relative"
      >
        {#if billing === "yearly"}
          <span
            class="absolute -top-3 right-3 bg-[#0ae98a] text-[#13161c] text-xs px-2 py-0.5 rounded-full border border-gray-500"
          >
            2 meses gratis
          </span>
        {/if}

        <h3 class="text-lg font-semibold text-slate-100">Plan Premium</h3>
        <p class="text-sm text-gray-400">Todo el control que necesitas</p>

        <h4 class="text-3xl font-bold text-[#0ae98a]">
          {formatPrice("premium")}
        </h4>

        {#if billing === "yearly"}
          <p class="text-xs text-gray-500">
            Equivale a {currency === "USD" ? "$" : "S/."}{prices[currency]
              .premium.monthly}/mes
          </p>
        {/if}

        <ul class="mt-6 space-y-2 text-sm text-gray-400">
          {#each featuresPremium as f}
            <li class="flex items-start gap-2">
              <Check size={14} class="text-yellow-300 mt-0.5" />
              {f}
            </li>
          {/each}
        </ul>

        <button
          class="w-full mt-6 flex items-center justify-center gap-2 bg-[#0ae98a] text-[#13161c] rounded-lg py-2 text-sm font-semibold hover:bg-[#09d67f]"
        >
          <CreditCard size={14} /> Suscribirme con Stripe
        </button>
      </div>
    </section>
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
