<script>
  import SideBar from "$lib/components/SideBar/SideBar.svelte";
  import BottomNav from "$lib/components/SideBar/BottomNav.svelte";
</script>

<div class="bg-gray-50 min-h-screen">
  <SideBar />
  <main
    class="flex-1 overflow-y-auto p-6 md:p-10 space-y-10 ml-20 md:ml-72 transition-all duration-300"
  >
    <h1>hola</h1>
  </main>
  <BottomNav />
</div>
