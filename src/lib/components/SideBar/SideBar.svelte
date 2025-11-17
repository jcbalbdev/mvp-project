<script lang="ts">
  import {
    ChevronDown,
    ChevronUp,
    PanelsTopLeft,
    LayoutDashboard,
    WalletMinimal,
    PiggyBank,
    Goal,
    Users,
    SendHorizontal,
    ArrowRightLeft,
    Coins,
    Repeat2,
    HelpCircle,
    Sparkles,
    Rocket,
    EllipsisVertical,
    MessageCircleQuestionMark,
  } from "lucide-svelte";
  import { goto } from "$app/navigation";
  import { page } from "$app/stores";
  import { get } from "svelte/store";

  let isCollapsed = false;
  let showSubmenu = false;

  // Detecta ruta activa
  const isActive = (path: string) => get(page).url.pathname === path;

  // Grupo transacciones
  const isInsideTransacciones = () => {
    const p = get(page).url.pathname;
    return p.startsWith("/ingresos-gastos") || p.startsWith("/transacciones");
  };

  // Clases para modo expandido/colapsado
  const expandedItem =
    "flex items-center gap-3 px-3 py-2.5 rounded-xl transition-colors";
  const collapsedItem =
    "w-12 h-12 flex items-center justify-center mx-auto rounded-xl transition-colors";

  // Tooltip state
  let tooltip = {
    visible: false,
    text: "",
    y: 0,
  };

  function showTooltip(label: string, event: MouseEvent) {
    if (!isCollapsed) return;
    tooltip = {
      visible: true,
      text: label,
      y: event.clientY,
    };
  }

  function hideTooltip() {
    tooltip.visible = false;
  }
</script>

<aside
  class={`fixed inset-y-0 left-0 flex flex-col bg-[#13161c] border-r border-gray-500 shadow-sm transition-all duration-300 ease-in-out z-30
    ${
      isCollapsed
        ? "w-16 md:w-20 -translate-x-full md:translate-x-0"
        : "w-64 md:w-72 translate-x-0"
    }
    ${isCollapsed ? "sidebar-collapsed" : "sidebar-expanded"}
    `}
>
  <!-- HEADER -->
  <div
    class="flex items-center justify-between px-4 py-3 border-b border-gray-500 bg-[#13161c] backdrop-blur-sm"
  >
    <div class="flex items-center gap-2">
      {#if !isCollapsed}
        <img
          src="/logo.svg"
          alt="Logo"
          class="w-10 h-10 rounded-xl shadow-sm object-contain"
        />
        <h1 class="text-base font-semibold tracking-tight text-[#0ae98a]">
          Pablo
        </h1>
      {/if}
    </div>

    <button
      class="inline-flex items-center justify-center rounded-xl p-2 hover:text-[#0ae98a]active:bg-slate-200 transition-colors"
      on:click={() => (isCollapsed = !isCollapsed)}
    >
      <PanelsTopLeft size={20} class="text-slate-100" />
    </button>
  </div>

  <!-- SCROLL AREA -->
  <div class="flex-1 overflow-y-auto px-1 py-4">
    <nav class="space-y-1 text-sm text-slate-300">
      <!-- PANEL -->
      <a
        href="/panel"
        on:mouseenter={(e) => showTooltip("Panel", e)}
        on:mouseleave={hideTooltip}
        class={`${isCollapsed ? collapsedItem : expandedItem}
          ${
            isActive("/panel")
              ? "bg-[#13161c] font-semibold text-slate-100"
              : "hover:bg-[#13161c] hover:text-slate-100"
          }
        `}
      >
        <LayoutDashboard
          size={20}
          class={`${isActive("/panel") ? "text-[#0ae98a]" : "text-slate-100"}`}
        />
        {#if !isCollapsed}<span>Panel</span>{/if}
      </a>

      <!-- TRANSACCIONES -->
      <div class="mt-2">
        <button
          on:mouseenter={(e) => showTooltip("Transacciones", e)}
          on:mouseleave={hideTooltip}
          class={`${isCollapsed ? collapsedItem : expandedItem}
            ${
              isInsideTransacciones()
                ? "bg-[#13161c] font-semibold text-slate-100"
                : "hover:bg-[#13161c] hover:text-slate-100"
            }
          `}
          on:click={() => (showSubmenu = !showSubmenu)}
        >
          <ArrowRightLeft
            size={20}
            class={`${isInsideTransacciones() ? "text-[#0ae98a]" : "text-slate-100"}`}
          />
          {#if !isCollapsed}<span>Transacciones</span>{/if}

          {#if !isCollapsed}
            {#if showSubmenu}
              <ChevronUp size={16} class="ml-24 text-slate-100" />
            {:else}
              <ChevronDown size={16} class="ml-24 text-slate-100" />
            {/if}
          {/if}
        </button>

        {#if showSubmenu}
          <div class="ml-2 mt-1 space-y-1">
            <!-- Subitem: Ingresos y Gastos -->
            <a
              href="/ingresos-gastos"
              on:mouseenter={(e) => showTooltip("Ingresos y Gastos", e)}
              on:mouseleave={hideTooltip}
              class={`${isCollapsed ? collapsedItem : expandedItem}
                ${
                  isActive("/ingresos-gastos")
                    ? "bg-[#13161c] font-semibold text-slate-100"
                    : "hover:bg-[#13161c] hover:text-slate-100"
                }
              `}
            >
              <Coins
                size={18}
                class={`${
                  isActive("/ingresos-gastos")
                    ? "text-[#0ae98a]"
                    : "text-slate-100"
                }`}
              />
              {#if !isCollapsed}<span>Ingresos y Gastos</span>{/if}
            </a>

            <!-- Subitem: Recurrentes -->
            <a
              href="/transacciones/recurrentes"
              on:mouseenter={(e) => showTooltip("Recurrentes", e)}
              on:mouseleave={hideTooltip}
              class={`${isCollapsed ? collapsedItem : expandedItem}
                ${
                  isActive("/transacciones/recurrentes")
                    ? "bg-[#13161c] font-semibold text-slate-100"
                    : "hover:bg-[#13161c] hover:text-slate-100"
                }
              `}
            >
              <Repeat2
                size={18}
                class={`${
                  isActive("/transacciones/recurrentes")
                    ? "text-[#0ae98a]"
                    : "text-slate-100"
                }`}
              />
              {#if !isCollapsed}<span>Recurrentes</span>{/if}
            </a>
          </div>
        {/if}
      </div>

      <!-- CUENTAS -->
      <a
        href="/cuentas"
        on:mouseenter={(e) => showTooltip("Cuentas", e)}
        on:mouseleave={hideTooltip}
        class={`${isCollapsed ? collapsedItem : expandedItem}
          ${
            isActive("/cuentas")
              ? "bg-[#13161c] font-semibold text-slate-100"
              : "hover:bg-[#13161c] hover:text-slate-100"
          }
        `}
      >
        <WalletMinimal
          size={20}
          class={`${isActive("/cuentas") ? "text-[#0ae98a]" : "text-slate-100"}`}
        />
        {#if !isCollapsed}<span>Cuentas</span>{/if}
      </a>

      <!-- PRESUPUESTOS -->
      <a
        href="/presupuestos"
        on:mouseenter={(e) => showTooltip("Presupuestos", e)}
        on:mouseleave={hideTooltip}
        class={`${isCollapsed ? collapsedItem : expandedItem}
          ${
            isActive("/presupuestos")
              ? "bg-[#13161c] font-semibold text-slate-100"
              : "hover:bg-[#13161c] hover:text-slate-100"
          }
        `}
      >
        <PiggyBank
          size={20}
          class={`${isActive("/presupuestos") ? "text-[#0ae98a]" : "text-slate-100"}`}
        />
        {#if !isCollapsed}<span>Presupuestos</span>{/if}
      </a>

      <!-- METAS -->
      <a
        href="/metas"
        on:mouseenter={(e) => showTooltip("Metas", e)}
        on:mouseleave={hideTooltip}
        class={`${isCollapsed ? collapsedItem : expandedItem}
          ${
            isActive("/metas")
              ? "bg-[#13161c] font-semibold text-slate-100"
              : "hover:bg-[#13161c] hover:text-slate-100"
          }
        `}
      >
        <Goal
          size={20}
          class={`${isActive("/metas") ? "text-[#0ae98a]" : "text-slate-100"}`}
        />
        {#if !isCollapsed}<span>Metas</span>{/if}
      </a>

      <!-- GRUPOS -->
      <a
        href="/grupos"
        on:mouseenter={(e) => showTooltip("Grupos", e)}
        on:mouseleave={hideTooltip}
        class={`${isCollapsed ? collapsedItem : expandedItem}
          ${
            isActive("/grupos")
              ? "bg-[#13161c] font-semibold text-slate-100"
              : "hover:bg-[#13161c] hover:text-slate-100"
          }
        `}
      >
        <Users
          size={20}
          class={`${isActive("/grupos") ? "text-[#0ae98a]" : "text-slate-100"}`}
        />
        {#if !isCollapsed}<span>Grupos</span>{/if}
      </a>

      <!-- WHATSAPP -->
      <a
        href="/whatsapp"
        on:mouseenter={(e) => showTooltip("Whatsapp", e)}
        on:mouseleave={hideTooltip}
        class={`${isCollapsed ? collapsedItem : expandedItem}
          ${
            isActive("/whatsapp")
              ? "bg-[#13161c] font-semibold text-slate-100"
              : "hover:bg-[#13161c] hover:text-slate-100"
          }
        `}
      >
        <SendHorizontal
          size={20}
          class={`${isActive("/whatsapp") ? "text-[#0ae98a]" : "text-slate-100"}`}
        />
        {#if !isCollapsed}<span>Whatsapp</span>{/if}
      </a>
    </nav>
  </div>

  <!-- FOOTER -->
  <div
    class="border-t border-gray-500 px-3 py-4 space-y-4 bg-[#13161c] backdrop-blur-sm"
  >
    <!-- Upgrade -->
    <div
      class="bg-linear-to-r from-[#10b981] to-[#06b6d4] text-white rounded-2xl p-4 shadow-md cursor-pointer"
      on:mouseenter={(e) => showTooltip("Mejora tu Plan", e)}
      on:mouseleave={hideTooltip}
    >
      <div
        class="flex items-center gap-3 mb-2"
        on:click={() => goto("/precios")}
      >
        <!-- Ícono (Clickeable si está colapsado) -->
        <Rocket size={20} class="text-[#13161c] cursor-pointer" />

        <!-- Texto solo si NO está colapsado -->
        {#if !isCollapsed}
          <span class="text-[#13161c] text-sm font-semibold cursor-pointer">
            Mejora tu Plan
          </span>
        {/if}
      </div>

      <!-- Descripción + Botón solo si NO está colapsado -->
      {#if !isCollapsed}
        <p class="text-xs text-[#13161c] leading-snug">
          Desbloquea funciones premium para llevar tus finanzas al siguiente
          nivel.
        </p>

        <button
          class="cursor-pointer mt-3 w-full bg-[#13161c] text-slate-100 text-xs font-semibold py-2 rounded-xl
             hover:bg-[#10b981] hover:text-[#13161c] transition-colors"
          on:click={() => goto("/precios")}
        >
          Actualizar
        </button>
      {/if}
    </div>

    <!-- Utility -->
    <div class="space-y-1 text-sm text-slate-300">
      <a
        href="/ayuda"
        on:mouseenter={(e) => showTooltip("Ayuda", e)}
        on:mouseleave={hideTooltip}
        class={`${isCollapsed ? collapsedItem : expandedItem}
          ${
            isActive("/ayuda")
              ? "bg-[#13161c] font-semibold text-slate-100"
              : "hover:bg-[#13161c] hover:text-slate-100"
          }
        `}
      >
        <MessageCircleQuestionMark
          size={20}
          class={`${isActive("/ayuda") ? "text-[#0ae98a]" : "text-slate-100"}`}
        />
        {#if !isCollapsed}<span>Ayuda</span>{/if}
      </a>

      <a
        href="#"
        on:mouseenter={(e) => showTooltip("Novedades", e)}
        on:mouseleave={hideTooltip}
        class={`${isCollapsed ? collapsedItem : expandedItem}
          ${
            isActive("/ayuda")
              ? "bg-[#13161c] font-semibold text-slate-100"
              : "hover:bg-[#13161c] hover:text-slate-100"
          }
        `}
      >
        <Sparkles
          size={20}
          class={`${isActive("/novedades") ? "text-[#0ae98a]" : "text-slate-100"}`}
        />
        {#if !isCollapsed}<span>Novedades</span>{/if}
      </a>
    </div>

    <!-- User -->
    <div
      on:mouseenter={(e) => showTooltip("Perfil", e)}
      on:mouseleave={hideTooltip}
      class={`${
        isCollapsed
          ? collapsedItem
          : "flex items-center justify-between p-3 rounded-2xl bg-[#13161c] hover:bg-[#13161c] border border-gray-500 cursor-pointer"
      }`}
    >
      <img
        src="https://i.pravatar.cc/40"
        alt="Avatar"
        class="w-8 h-8 rounded-full object-cover mx-auto"
      />

      {#if !isCollapsed}
        <div class="ml-3">
          <p class="text-xs font-semibold text-slate-100">Rodrigo Solís</p>
          <p class="text-[11px] text-slate-100">rodrigo@komu.ai</p>
        </div>

        <EllipsisVertical size={18} class="text-slate-100" />
      {/if}
    </div>
  </div>

  <!-- TOOLTIP -->
  {#if tooltip.visible && isCollapsed}
    <div
      class="fixed left-20 z-[9999] px-3 py-1.5 bg-slate-900 text-white text-xs rounded-lg shadow-lg transition-all duration-150"
      style={`top:${tooltip.y - 12}px`}
    >
      {tooltip.text}
    </div>
  {/if}
</aside>
