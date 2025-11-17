<script lang="ts">
  import {
    LayoutDashboard,
    Coins,
    Repeat2,
    WalletMinimal,
    PiggyBank,
    Goal,
  } from "lucide-svelte";

  import { page } from "$app/stores";
  import { get } from "svelte/store";

  // Ruta activa
  const isActive = (path: string) => get(page).url.pathname === path;

  // Estilos coherentes
  const baseBtn =
    "flex flex-col items-center justify-center min-w-[90px] py-2 text-xs";
  const active = "bg-[#13161c] text-slate-300 font-semibold";
  const inactive = "text-slate-500 hover:bg-[#13161c] hover:text-slate-100";
</script>

<!-- BOTTOM NAV — visible solo en mobile -->
<nav
  class="fixed bottom-0 left-0 right-0 md:hidden bg-[#13161c] border-t border-gray-500 shadow-lg z-40 overflow-x-auto whitespace-nowrap flex"
>
  <!-- PANEL -->
  <a
    href="/panel"
    class={`${baseBtn} ${isActive("/panel") ? active : inactive}`}
  >
    <LayoutDashboard
      size={20}
      class={`${isActive("/panel") ? "text-[#0ae98a]" : "text-slate-100"}`}
    />
    <span>Panel</span>
  </a>

  <!-- INGRESOS / GASTOS -->
  <a
    href="/ingresos-gastos"
    class={`${baseBtn} ${isActive("/ingresos-gastos") ? active : inactive}`}
  >
    <Coins
      size={20}
      class={`${isActive("/ingresos-gastos") ? "text-[#0ae98a]" : "text-slate-100"}`}
    />
    <span>Ingresos</span>
  </a>

  <!-- RECURRENTES -->
  <a
    href="/transacciones/recurrentes"
    class={`${baseBtn} ${isActive("/transacciones/recurrentes") ? active : inactive}`}
  >
    <Repeat2
      size={20}
      class={`${isActive("/transacciones/recurrentes") ? "text-[#0ae98a]" : "text-slate-100"}`}
    />
    <span>Recurrentes</span>
  </a>

  <!-- CUENTAS -->
  <a
    href="/cuentas"
    class={`${baseBtn} ${isActive("/cuentas") ? active : inactive}`}
  >
    <WalletMinimal
      size={20}
      class={`${isActive("/cuentas") ? "text-[#0ae98a]" : "text-slate-100"}`}
    />
    <span>Cuentas</span>
  </a>

  <!-- PRESUPUESTO -->
  <a
    href="/presupuestos"
    class={`${baseBtn} ${isActive("/presupuestos") ? active : inactive}`}
  >
    <PiggyBank
      size={20}
      class={`${isActive("/presupuestos") ? "text-[#0ae98a]" : "text-slate-100"}`}
    />
    <span>Presupuesto</span>
  </a>

  <!-- METAS -->
  <a
    href="/metas"
    class={`${baseBtn} ${isActive("/metas") ? active : inactive}`}
  >
    <Goal
      size={20}
      class={`${isActive("/metas") ? "text-[#0ae98a]" : "text-slate-100"}`}
    />
    <span>Metas</span>
  </a>
</nav>
