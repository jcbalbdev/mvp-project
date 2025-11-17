<script lang="ts">
  import {
    ChevronDown,
    HelpCircle,
    Bot,
    WalletMinimal,
    BarChart3,
    Lock,
    Settings,
  } from "lucide-svelte";

  import SideBar from "$lib/components/SideBar/SideBar.svelte";

  let openIndex: number | null = null;

  const faqs = [
    {
      icon: Bot,
      question: "¿Qué es Pablo?",
      answer:
        "Pablo es un asistente financiero con inteligencia artificial que te ayuda a registrar, analizar y optimizar tus finanzas personales directamente desde WhatsApp.",
    },
    {
      icon: WalletMinimal,
      question: "¿Cómo empiezo a usar Pablo?",
      answer:
        "Puedes registrar tus gastos escribiéndole directamente a Pablo por WhatsApp o desde la app web. También puedes adjuntar fotos o notas para que la IA las procese automáticamente.",
    },
    {
      icon: BarChart3,
      question: "¿Cuánto cuesta usar Pablo?",
      answer:
        "Pablo tiene un plan gratuito para todos y planes PRO/Premium para usuarios que desean funciones avanzadas.",
    },
    {
      icon: Lock,
      question: "¿Es seguro usar Pablo?",
      answer:
        "Sí. Pablo protege tu información con cifrado de extremo a extremo y protocolos de seguridad de nivel bancario.",
    },
    {
      icon: Settings,
      question: "¿Puedo conectar mis cuentas bancarias?",
      answer:
        "Próximamente podrás vincular tus cuentas y tarjetas para registrar transacciones automáticamente.",
    },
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
    <!-- HEADER SUPERIOR -->
    <header
      class="w-full flex items-center justify-between mb-2 md:mb-3 border-b border-gray-500 pb-3"
    >
      <h1 class="text-xl md:text-2xl font-bold text-slate-100 tracking-tight">
        Centro de ayuda
      </h1>
    </header>

    <!-- TAB CENTRADO SUPERIOR -->
    <div class="flex justify-center mt-8">
      <div
        class="px-6 py-2 w-full max-w-3xl border border-gray-600 rounded-xl bg-linear-to-r from-[#10b981] to-[#06b6d4] text-sm text-center text-[#13161c]
        font-semibold"
      >
        Preguntas frecuentes
      </div>
    </div>

    <!-- CONTENEDOR CENTRAL PRINCIPAL -->
    <section
      class="max-w-3xl mx-auto mt-10 space-y-8 border border-gray-500 p-6 rounded-xl"
    >
      <!-- TITULO FAQ + DESCRIPCIÓN -->
      <div class="text-left">
        <h2 class="text-2xl font-semibold text-slate-100">
          Preguntas frecuentes
        </h2>
        <p class="text-sm text-gray-400 mt-2">
          Encuentra respuestas a las preguntas más comunes sobre Gasti.
        </p>
      </div>

      <!-- LISTA FAQ -->
      <div
        class="bg-[#13161c] border border-gray-600 rounded-xl divide-y divide-[#1c1f26]"
      >
        {#each faqs as faq, i}
          <div class="p-4">
            <!-- BOTÓN FAQ -->
            <button
              class="w-full flex items-center justify-between text-left px-2 py-1 rounded-lg hover:bg-[#1a1d24] transition"
              on:click={() => (openIndex = openIndex === i ? null : i)}
            >
              <div class="flex items-center gap-3">
                <faq.icon size={20} class="text-[#0ae98a]" />
                <span class="font-medium text-slate-100 text-sm md:text-base">
                  {faq.question}
                </span>
              </div>

              <!-- ICON ANIMATION -->
              <ChevronDown
                size={18}
                class={`text-gray-500 transition-transform duration-300 ${
                  openIndex === i ? "rotate-180" : ""
                }`}
              />
            </button>

            <!-- RESPUESTA FAQ -->
            <div
              class={`overflow-hidden transition-all duration-300 ${
                openIndex === i
                  ? "max-h-96 opacity-100 mt-3"
                  : "max-h-0 opacity-0"
              }`}
            >
              <div
                class="text-sm text-gray-400 leading-relaxed border-l-4 border-[#0ae98a] pl-4"
              >
                {faq.answer}
              </div>
            </div>
          </div>
        {/each}
      </div>
    </section>
  </main>
</div>

<style>
  /* Cuando sidebar expandido */
  :global(.w-64) + .panel-main {
    margin-left: 18rem !important;
  }

  /* Cuando sidebar colapsado */
  :global(.w-16) + .panel-main {
    margin-left: 5rem !important;
  }
</style>
