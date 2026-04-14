<script lang="ts">
  import Register from './lib/Register.svelte';
//   import Login from './lib/Login.svelte';

  // Logic to toggle between pages
  let currentView = $state('register'); 
</script>

<main>
  <nav class="flex gap-4 p-4 bg-white shadow-sm justify-center">
    <button 
      onclick={() => currentView = 'login'}
      class="px-4 py-2 rounded-md {currentView === 'login' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'} transition-all"
    >
      Login
    </button>
    <button 
      onclick={() => currentView = 'register'}
      class="px-4 py-2 rounded-md {currentView === 'register' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'} transition-all"
    >
      Register
    </button>
  </nav>

  {#if currentView === 'register'}
    <Register />
  {:else}
    <!-- <Login /> -->
  {/if}
</main>