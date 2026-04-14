<script lang="ts">
  import Register from './lib/Register.svelte';
  import Login from './lib/Login.svelte';

  let currentView = $state('register');

  const initialPath = window.location.pathname.replace('/', '');
  if (initialPath === 'login' || initialPath === 'register') {
    currentView = initialPath;
  }

  $effect(() => {
    const path = `/${currentView}`;
    if (window.location.pathname !== path) {
      window.history.pushState({}, '', path);
    }
  });

  // Handle the browser "Back" and "Forward" buttons
  window.onpopstate = () => {
    const path = window.location.pathname.replace('/', '');
    if (path === 'login' || path === 'register') {
      currentView = path;
    }
  };
</script>

<main>
  <nav class="flex gap-4 p-4 bg-white shadow-sm justify-center">
    <button
      onclick={() => (currentView = 'login')}
      class="px-4 py-2 rounded-md {currentView === 'login'
        ? 'bg-indigo-600 text-white'
        : 'text-slate-600 hover:bg-slate-100'} transition-all"
    >
      Login
    </button>
    <button
      onclick={() => (currentView = 'register')}
      class="px-4 py-2 rounded-md {currentView === 'register'
        ? 'bg-indigo-600 text-white'
        : 'text-slate-600 hover:bg-slate-100'} transition-all"
    >
      Register
    </button>
  </nav>

  {#if currentView === 'register'}
    <Register bind:currentView />
  {:else}
    <Login bind:currentView />
  {/if}
</main>
