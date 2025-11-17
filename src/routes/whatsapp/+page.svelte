<script lang="ts">
  import {
    Phone,
    Edit,
    Trash2,
    MessageCircle,
    BadgeCheck,
  } from "lucide-svelte";
  import SideBar from "$lib/components/SideBar/SideBar.svelte";
  import BottomNav from "$lib/components/SideBar/BottomNav.svelte";

  let isEditing = false;
  let phone = "";
  let usedMessages = 16;
  let totalMessages = 20;
  let percentUsed = Math.round((usedMessages / totalMessages) * 100);

  let countryCode = "+51";
  let tempPhone = "";
</script>

<!-- LAYOUT -->
<div class="bg-[#13161c] min-h-screen flex">
  <SideBar />

  <main
    class="panel-main flex-1 overflow-y-auto px-4 pt-3 md:px-10 md:pt-4 space-y-6 transition-all duration-300 pb-24 md:pb-10"
  >
    <!-- HEADER -->
    <header class="border-b border-gray-500 pb-3 w-full">
      <h1 class="text-2xl font-bold text-slate-100">Integraciones</h1>
      <p class="text-sm text-gray-400">
        Conecta tus aplicaciones para automatizar la carga de transacciones.
      </p>
    </header>

    <!-- WHATSAPP CARD -->
    <section
      class="bg-[#13161c] border border-gray-500 rounded-xl p-6 space-y-6 shadow-none max-w-2xl"
    >
      <!-- CARD HEADER -->
      <div class="flex items-center gap-3">
        <div class="bg-[#1a1d24] p-2 rounded-lg border border-gray-500">
          <MessageCircle class="text-[#0ae98a]" size={20} />
        </div>
        <h2 class="text-lg font-semibold text-slate-100">WhatsApp</h2>
        <span
          class="px-2 py-0.5 bg-[#1a1d24] text-[#0ae98a] border border-gray-500
                     text-xs font-semibold rounded-full"
        >
          IA
        </span>
      </div>

      <!-- Description -->
      <p class="text-sm text-gray-400">
        Usa Pablo directamente desde WhatsApp con IA para registrar
        transacciones.
      </p>

      <!-- Mode Selector -->
      <div class="flex gap-2">
        <button
          class="px-4 py-1.5 text-sm font-medium rounded-lg
                 bg-[#0ae98a] text-[#13161c] hover:bg-[#09d67f]"
        >
          Tu número
        </button>

        <button
          class="px-4 py-1.5 text-sm font-medium rounded-lg
                 border border-gray-500 text-gray-400 hover:bg-[#1a1d24]"
        >
          Número extra
        </button>
      </div>

      <!-- Usage Indicator -->
      <div class="flex items-center gap-4">
        <div class="relative w-16 h-16">
          <svg class="w-full h-full transform -rotate-90">
            <circle
              cx="32"
              cy="32"
              r="28"
              stroke="#2a2d33"
              stroke-width="6"
              fill="transparent"
            />
            <circle
              cx="32"
              cy="32"
              r="28"
              stroke="#0ae98a"
              stroke-width="6"
              fill="transparent"
              stroke-dasharray="175"
              stroke-dashoffset={(1 - percentUsed / 100) * 175}
              stroke-linecap="round"
            />
          </svg>

          <div
            class="absolute inset-0 flex items-center justify-center
                      text-sm font-semibold text-slate-100"
          >
            {percentUsed}%
          </div>
        </div>

        <p class="text-sm text-gray-400">
          <span class="text-[#0ae98a] font-semibold">{usedMessages}</span>
          de {totalMessages} mensajes usados
        </p>
      </div>

      <!-- PHONE BOX -->
      <div class="border border-gray-500 rounded-xl p-4 bg-[#13161c]">
        <label class="text-sm font-medium text-gray-400"
          >Tu número de WhatsApp</label
        >

        <!-- MODO NO-EDITANDO -->
        {#if !isEditing}
          <div class="flex items-center justify-between mt-2">
            <p class="text-slate-100 font-medium">
              {phone ? phone : "Sin conexión"}
            </p>

            <div class="flex items-center gap-3">
              <button
                class="text-[#0ae98a] hover:text-[#09d67f] flex items-center gap-1 text-sm"
                on:click={() => {
                  isEditing = true;
                  tempPhone = phone;
                }}
              >
                ✏️ Editar
              </button>

              {#if phone}
                <button
                  class="text-red-500 hover:text-red-400"
                  on:click={() => (phone = "")}
                >
                  <Trash2 size={16} />
                </button>
              {/if}
            </div>
          </div>
        {:else}
          <!-- MODO EDITANDO -->
          <div class="space-y-2 mt-3">
            <div class="flex items-center gap-2">
              <select
                bind:value={countryCode}
                class="border border-gray-500 bg-[#13161c] text-slate-100 rounded-lg px-2 py-2 text-sm"
              >
                <option>+51</option>
                <option>+1</option>
                <option>+54</option>
                <option>+57</option>
              </select>

              <input
                bind:value={tempPhone}
                placeholder="956773758"
                class="flex-1 bg-[#13161c] border border-gray-500 text-slate-100
                       placeholder-gray-500 rounded-lg px-3 py-2 text-sm"
              />
            </div>

            <p class="text-xs text-gray-500">Ejemplo: 956773758 (sin el +51)</p>

            <div class="flex justify-end gap-2 pt-2">
              <button
                class="px-4 py-2 text-sm rounded-lg border border-gray-500 text-gray-400 hover:bg-[#1a1d24]"
                on:click={() => (isEditing = false)}
              >
                Cancelar
              </button>

              <button
                class="px-4 py-2 text-sm bg-[#0ae98a] text-[#13161c] rounded-lg hover:bg-[#09d67f] flex items-center gap-1"
                on:click={() => {
                  phone = countryCode + tempPhone;
                  isEditing = false;
                }}
              >
                <BadgeCheck size={14} /> Guardar
              </button>
            </div>
          </div>
        {/if}
      </div>

      <!-- BOTÓN CONTACTAR -->
      <button
        class="w-full flex justify-center items-center gap-2
               bg-[#0ae98a] text-[#13161c] hover:bg-[#09d67f]
               py-2 rounded-lg text-sm font-semibold"
      >
        <MessageCircle size={16} /> Hablar con Pablo
      </button>

      <hr class="border-gray-500" />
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
